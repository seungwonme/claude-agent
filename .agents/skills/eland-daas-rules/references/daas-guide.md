# DaaS 스키마 & 코드 생성 규칙 (LLM 컨텍스트용)

> **용도:** 쿼리·배치 코드 생성 시 반드시 따라야 할 규칙과 자가검토 기준.  
> 코드 생성 후 반드시 아래 체크리스트 항목을 하나씩 확인하고 결과를 보고할 것.  
> **DB:** PostgreSQL / **스키마:** `FPW` (마트/집계), `ODS` (원천 마스터), `VIBE` (팀별 커스텀)  
> **VIBE 적재 방식:** 단순 집계 → Materialized View / 증분·외부연동 → Python 배치 (섹션 4 참고)
> **실제 DB 확인 결과 우선:** `data-inventory.md`의 확인값을 우선한다.

---

## 0. DB 연결 — SQLAlchemy
 
Python 코드에서 DB에 접속할 때는 반드시 아래 방식을 사용한다.
접속 정보는 `.env` 파일에서 읽고, 코드에 직접 쓰지 않는다.
 
### 기본 연결 설정
 
```python
import io
import os
import sys
from sqlalchemy import create_engine, text
from dotenv import load_dotenv

sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')  # 인코딩 필수 (Windows 콘솔 대비)

load_dotenv()
 
DB_URL = (
    f"postgresql+psycopg2://{os.getenv('DB_USER')}:{os.getenv('DB_PASSWORD')}"
    f"@{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}"
)
 
engine = create_engine(DB_URL, echo=False)
```
 
### 조회 (SELECT)
 
```python
# 파라미터 바인딩 (SQL injection 방지 — 반드시 이 방식 사용)
with engine.connect() as conn:
    rows = conn.execute(text(
        "SELECT plant, SUM(saleamt) AS saleamt "
        "FROM fpw.total_mart "
        "WHERE calday BETWEEN :start AND :end "
        "GROUP BY plant"
    ), {"start": "20240315", "end": "20250331"}).fetchall()
    df = pd.DataFrame(rows, columns=rows[0]._fields)
 
# pandas로 바로 읽기
import pandas as pd
 
with engine.connect() as conn:
    df = pd.read_sql(text("SELECT * FROM fpw.total_mart LIMIT 100"), conn)
```
 
### 쓰기 (INSERT / DELETE)
 
트랜잭션이 필요한 쓰기 작업은 반드시 `engine.begin()` 사용.
`engine.connect()`는 읽기 전용으로만 사용한다.
 
```python
# ✅ 쓰기: engine.begin() — 트랜잭션 자동 commit/rollback
with engine.begin() as conn:
    conn.execute(text("DELETE FROM vibe.my_table WHERE calweek = :w"), {"w": calweek})
    conn.execute(text("INSERT INTO vibe.my_table (...) VALUES (...)"), mappings)
 
# ❌ 쓰기에 engine.connect() 사용 금지 — autocommit 안 됨
with engine.connect() as conn:
    conn.execute(text("INSERT ..."))  # 커밋되지 않음
```
 
### `/bic/` 컬럼 쿼리
 
특수문자가 포함된 `/bic/` 컬럼은 `text()` 안에서 쌍따옴표로 감싼다.
ORM 모델 자동생성(`automap`)은 `/bic/` 컬럼에서 오동작할 수 있으므로 `text()` 사용을 권장.
 
```python
with engine.connect() as conn:
    rows = conn.execute(text(
        'SELECT "/bic/zbrand", "/bic/zsaiso", SUM(ordqty) AS ordqty '
        'FROM fpw.odib_aggr '
        'WHERE calmonth = :month '
        'GROUP BY "/bic/zbrand", "/bic/zsaiso"'
    ), {"month": "202501"}).fetchall()
    df = pd.DataFrame(rows, columns=rows[0]._fields)
```
 
### 연결 확인
 
```python
try:
    with engine.connect() as conn:
        conn.execute(text("SELECT 1"))
    print("DB 연결 성공")
except Exception as e:
    print(f"DB 연결 실패: {e}")
```

---

## 1. 코드 생성 후 자가검토 체크리스트

코드 작성이 끝나면 아래 항목을 순서대로 확인하고, 각 항목의 결과(✅/❌)를 응답에 명시할 것.

### SQL 체크리스트 — 항상 확인

- [ ] `/bic/` 컬럼 사용 시 쌍따옴표로 감쌌는가 — `"/bic/zbrand"` (대소문자 DDL과 일치)
- [ ] `calday` WHERE 필터에 `TO_DATE()` / `TO_CHAR()` 를 직접 씌우지 않았는가 — BETWEEN 사용
- [ ] 날짜 범위가 `>= '20240315'` 이후인가 (실제 데이터 시작일)
- [ ] `GROUP BY`에 SELECT의 비집계 컬럼이 전부 포함되어 있는가
- [ ] 나눗셈이 있으면 `NULLIF(분모, 0)` 으로 0 나눗셈 방어했는가
- [ ] 정확하지 않은 임의의 지표를 만들어내지 않았는가
- [ ] SQL 쿼리가 에러 없이 동작하는가
- [ ] 사용자 요청과 데이터 집계 결과가 일치하는가

### SQL 체크리스트 — 해당 시에만 확인

- [ ] `/bic/` 컬럼 미사용 시 → 해당 없음 (skip)
- [ ] `FPW_TMATERIAL` 조인 시 → `SELECT DISTINCT` 서브쿼리로 감쌌는가
- [ ] `FPW_TVENDOR` 조인 시 → `AND v.langu = '3'` 조건이 있는가
- [ ] `FPW_TPLANT` 조인/필터 시 → 활성 매장만 필요하면 `plant<>''`, `brand_nm<>'지정되지 않음'` 조건을 적용했는가
- [ ] `ods.fpw_tplant_test` 테스트 테이블을 사용하지 않았는가
- [ ] `SELECT DISTINCT` 사용 시 → `ORDER BY` 컬럼이 SELECT 목록에 있는가
- [ ] `TO_DATE(calday, ...)` 사용 시 → `LENGTH(calday) = 8 AND calday ~ '^\d{8}$'` 선행 조건 있는가
- [ ] `HSTOC_QTY` / `SSTOC_TMP_QTY` 조회 시 → **전 기간 SUM** 을 사용했는가 (`calday BETWEEN '20240315' AND :end_date`) — 단일 calday 값은 일별 순변동(델타)이므로 현재 재고가 아님

### Materialized View 체크리스트

_전체 재계산이 OK인 단순 집계일 때 적용_

- [ ] `CREATE MATERIALIZED VIEW IF NOT EXISTS vibe.{DB_USER}_{뷰명}` 으로 생성했는가
- [ ] 갱신은 `REFRESH MATERIALIZED VIEW vibe.{DB_USER}_{뷰명}` 한 줄인가
- [ ] pg_cron 스케줄 등록 SQL이 함께 제공되었는가 — 없으면 수동 실행만 가능

### SQL 프로시저 체크리스트

_증분 적재가 필요하고 로직이 SQL로 표현 가능할 때 적용_

- [ ] `CREATE OR REPLACE PROCEDURE vibe.proc_{DB_USER}_{배치명}()` 으로 생성했는가
- [ ] 프로시저 안에서 DELETE → INSERT SELECT 순서로 되어 있는가
- [ ] calday 필터가 `BETWEEN v_date_from AND v_date_to` 형태인가 (함수 직접 적용 금지)
- [ ] `FPW_TMATERIAL` 조인 시 DISTINCT 서브쿼리로 감쌌는가
- [ ] pg_cron 스케줄 등록 SQL이 함께 제공되었는가

### Python 배치 체크리스트

_증분 적재·외부 연동·복잡한 비즈니스 로직일 때 적용_

- [ ] 접속 정보를 `.env` + `os.getenv()`로 읽는가 — 하드코딩 금지
- [ ] SQL은 `sql/` 폴더의 `.sql` 파일로 분리되어 있는가 — Python 파일 안에 SQL 문자열 하드코딩 금지
- [ ] `load_sql()` 로 SQL 파일을 읽어 사용하는가
- [ ] `sql/` 폴더 경로가 배치 파일 기준 상대경로로 올바른가
- [ ] `CREATE TABLE IF NOT EXISTS` 로 테이블 생성 SQL이 있는가
- [ ] 테이블명이 `vibe.{DB_USER}_{테이블명}` 규칙을 따르는가
- [ ] `ON CONFLICT` UPSERT를 사용하지 않았는가 — `DELETE → INSERT` 구조만 허용
- [ ] DELETE와 INSERT가 같은 `engine.begin()` 트랜잭션 안에 있는가
- [ ] INSERT가 리스트를 한 번에 넘기는가 — 루프 반복 금지
- [ ] calweek 필터는 Python에서 날짜 범위로 변환 후 `BETWEEN`으로 넘기는가
- [ ] EXTRACT / INSERT 각 구간에 `time.time()` 타이머 로그가 있는가

---

## 2. 테이블 구조

| 스키마 | 테이블 | PK | 설명 |
|--------|--------|----|------|
| FPW | TOTAL_MART | CALMONTH, CALDAY, PLANT, MATERIAL | 발주·입고·판매·재고·출고 통합 마트 (핵심) |
| FPW | ODIB_AGGR | CALDAY, MATERIAL, PLANT, /bic/zseqnr, OI_EBELN | 생산 오더 & 구매 발주 집계 |
| ODS | FPW_PMATERIAL | MATERIAL | 상품 상세 마스터 |
| ODS | FPW_TMATERIAL | MATERIAL, /bic/aprl_type | 상품 요약 마스터 ⚠️ 복합키 |
| ODS | FPW_TPLANT | PLANT | 매장 & 지역 계층 마스터 (대부분 더미, 활성 매장 필터 필요) |
| ODS | FPW_TVENDOR | VENDOR+LANGU | 공급업체 마스터 (한국어 `langu='3'`) |
| ODS | FPW_TEMPLOYEE | EMPLOYEE | 임직원 마스터 |
| ODS | FPW_PZMATNR01 | /bic/zmatnr01 | 잡화단품 마스터 |
| VIBE | 개인별 자유 생성 | 개인 자율 정의 | 원천 마트 기반 가공 테이블 |

**데이터 시작일:** 실제 DB 확인 기준 `FPW.TOTAL_MART`, `FPW.ODIB_AGGR` 는 `'20240315'` 부터 존재.

**TOTAL_MART grain:** `CALDAY + PLANT + MATERIAL` 단위. 상위 집계 시 반드시 SUM + GROUP BY.

---

## 3. 필수 규칙

### 3-1. `/bic/` 컬럼 — 쌍따옴표 필수

```sql
-- ❌
SELECT /bic/zbrand FROM fpw.odib_aggr;
SELECT "/BIC/ZBRAND" FROM fpw.odib_aggr;

-- ✅ DDL 소문자 그대로
SELECT "/bic/zbrand" FROM fpw.odib_aggr;
```

### 3-2. FPW_TMATERIAL 조인 — DISTINCT 서브쿼리 필수

PK가 `(MATERIAL, /bic/aprl_type)` 복합키. MATERIAL 단독 조인 시 복종 수만큼 행 중복 발생.

```sql
-- ❌ MATERIAL 단독 조인 → 행 뻥튀기
LEFT JOIN ods.fpw_tmaterial m ON t.material = m.material

-- ✅ 항상 DISTINCT 서브쿼리
LEFT JOIN (
    SELECT DISTINCT material, material_nm, brand_nm, zzitem_h2_nm
    FROM ods.fpw_tmaterial
) m ON t.material = m.material
```

### 3-3. FPW_TVENDOR 조인 — 언어 조건 필수

```sql
LEFT JOIN ods.fpw_tvendor v
       ON o.vendor = v.vendor
      AND v.langu = '3'   -- 한국어. 없으면 다국어 행만큼 중복
```

### 3-4. calday 필터 — BETWEEN, 함수 적용 금지

`calday`는 VARCHAR(YYYYMMDD). 문자열 정렬 = 날짜 정렬이므로 BETWEEN이 인덱스를 탐.
`TO_DATE()` / `TO_CHAR()` 를 calday에 직접 씌우면 인덱스 우회 → 전체 스캔.

```sql
-- ❌ 인덱스 우회
WHERE TO_CHAR(TO_DATE(t.calday, 'YYYYMMDD'), 'IYYYIW') = :calweek
WHERE TO_DATE(calday, 'YYYYMMDD') BETWEEN '2025-01-01' AND '2025-03-31'

-- ✅ 문자열 BETWEEN
WHERE calday BETWEEN '20240315' AND '20250331'
```

calweek 기준 필터가 필요하면 Python에서 먼저 날짜 범위로 변환:

```python
from datetime import datetime, timedelta

def calweek_to_date_range(calweek: str) -> tuple:
    # '202510' -> ('20250303', '20250309')
    year, week = int(calweek[:4]), int(calweek[4:])
    monday = datetime.strptime(f"{year}-W{week:02d}-1", "%G-W%V-%u")
    sunday = monday + timedelta(days=6)
    return monday.strftime("%Y%m%d"), sunday.strftime("%Y%m%d")
```

### 3-5. TO_DATE() 사용 시 — 길이 검증 필수

`calday`에 빈 문자열이나 8자리 미만 값 존재 가능. 미검증 시 런타임 에러.

```sql
-- TO_DATE 쓸 때 항상 아래 조건 선행
WHERE LENGTH(calday) = 8
  AND calday ~ '^\d{8}$'
```

### 3-6. 재고 컬럼 — 전 기간 SUM 필수

`HSTOC_QTY`(본사 재고량), `SSTOC_TMP_QTY`(매장 재고량)는 **일별 순변동(델타)** 값으로 저장됨.
단일 `calday` 값은 현재 재고가 아니라 그날 변동분임. 현재 재고를 구하려면 반드시 전 기간 누적 SUM 사용.

```sql
-- ❌ 잘못됨: 특정일 하루치 델타값만 조회
WHERE calday = '20250131'
SELECT SUM(hstoc_qty) ...   -- 이 값은 재고가 아님

-- ✅ 올바름: 시작일부터 기준일까지 전 기간 누적
WHERE calday BETWEEN '20240315' AND '20250131'
SELECT SUM(hstoc_qty) AS current_stock ...
```

### 3-7. NULL 비교

```sql
-- ❌
WHERE vendor = NULL

-- ✅
WHERE vendor IS NULL
```

### 3-8. 나눗셈 — NULLIF 필수

```sql
-- ❌ division by zero 가능
SELECT saleamt / ipgo_qty FROM fpw.total_mart;

-- ✅
SELECT CAST(saleamt AS NUMERIC) / NULLIF(ipgo_qty, 0)
```

### 3-9. GROUP BY 엄격 적용

SELECT의 비집계 컬럼 전부 GROUP BY에 포함 (MySQL과 다름).

```sql
-- ❌
SELECT t.material, m.material_nm, SUM(t.saleamt)
FROM fpw.total_mart t
LEFT JOIN ods.fpw_tmaterial m ON t.material = m.material
GROUP BY t.material;

-- ✅
GROUP BY t.material, m.material_nm;
```

### 3-10. SELECT DISTINCT + ORDER BY

ORDER BY 컬럼이 SELECT 목록에 없으면 에러.

```sql
-- ❌
SELECT DISTINCT plant, plant_nm FROM ods.fpw_tplant ORDER BY brand_nm;

-- ✅
SELECT DISTINCT plant, plant_nm, brand_nm FROM ods.fpw_tplant ORDER BY brand_nm;
```

### 3-11. FPW_TPLANT 활성 매장 필터

`ods.fpw_tplant`는 대부분 더미 행이다. 활성 매장 기준 분석이나 대시보드 필터를 만들 때는
`plant<>''` 및 `brand_nm<>'지정되지 않음'` 조건을 적용한다.

```sql
LEFT JOIN ods.fpw_tplant p
       ON t.plant = p.plant
      AND p.plant <> ''
      AND p.brand_nm <> '지정되지 않음'
```

### 3-12. 테스트 테이블 사용 금지

`ods.fpw_tplant_test`는 실제 운영 문서에 없는 테스트 테이블이므로 조회·조인·대시보드 소스로 사용하지 않는다.

---

## 4. VIBE 적재 방식 선택 및 규칙

### 4-0. 방식 선택 기준

요청을 받으면 먼저 아래 기준으로 방식을 결정하고 사용자에게 이유를 설명할 것.

| 조건 | 방식 | DB 스케줄링 |
|------|------|------------|
| SQL GROUP BY / SUM / COUNT 만으로 완결, 전체 재계산 OK | **Materialized View** | ✅ pg_cron `REFRESH` |
| 주차·월 등 특정 기간만 증분 적재, SQL로 표현 가능 | **SQL 프로시저** | ✅ pg_cron `CALL` |
| 외부 API·파일 등 DB 외부 데이터 결합 | Python 배치 | ❌ 수동 실행 권장 |
| Python에서 별도 계산 후 결과를 INSERT | Python 배치 | ❌ 수동 실행 권장 |
| 비즈니스 규칙이 SQL로 표현 불가 | Python 배치 | ❌ 수동 실행 권장 |

> 단순 집계를 Python 배치로 만들지 말 것.  
> SQL로 표현 가능하면 Materialized View 또는 SQL 프로시저를 우선 사용한다.  
> Python 배치는 DB 외부 연동이나 Python 계산이 반드시 필요한 경우에만 선택한다.

---

### 4-1. Materialized View 규칙

**생성**

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS vibe.{DB_USER}_{뷰명} AS
SELECT
    -- calday에 TO_DATE 씌워도 됨 (WHERE 필터가 아니라 SELECT이므로 인덱스 무관)
    TO_CHAR(TO_DATE(t.calday, 'YYYYMMDD'), 'IYYYIW') AS calweek,
    t.plant,
    p.plant_nm,
    t.material,
    m.material_nm,
    m.brand_nm,
    SUM(t.ipgo_qty) AS ipgo_qty,
    SUM(t.sale)     AS sale_qty,
    SUM(t.saleamt)  AS sale_amt,
    SUM(t.ordqty)   AS ord_qty
FROM fpw.total_mart t
LEFT JOIN ods.fpw_tplant p ON t.plant = p.plant
LEFT JOIN (
    SELECT DISTINCT material, material_nm, brand_nm
    FROM ods.fpw_tmaterial
) m ON t.material = m.material
WHERE t.calday >= '20240315'
  AND LENGTH(t.calday) = 8
  AND t.calday ~ '^[0-9]{8}$'
GROUP BY 1, 2, 3, 4, 5, 6;
```

**갱신 (데이터 땡길 때)**

```sql
-- 이 한 줄로 전체 재계산
REFRESH MATERIALIZED VIEW vibe.{DB_USER}_{뷰명};
```

**pg_cron 스케줄링**

```sql
-- pg_cron 설치 여부 확인 (DBA 문의)
SELECT * FROM pg_extension WHERE extname = 'pg_cron';

-- 매주 월요일 오전 9시 자동 갱신 등록
SELECT cron.schedule(
    'refresh_vibe_{DB_USER}_{뷰명}',
    '0 9 * * 1',
    'REFRESH MATERIALIZED VIEW vibe.{DB_USER}_{뷰명}'
);

-- 등록 확인
SELECT * FROM cron.job;

-- 실행 이력 확인
SELECT * FROM cron.job_run_details ORDER BY start_time DESC LIMIT 10;

-- 잡 삭제
SELECT cron.unschedule('refresh_vibe_{DB_USER}_{뷰명}');
```

**주의사항**

- WHERE 필터가 아닌 SELECT 절에서의 `TO_DATE()` 는 인덱스와 무관하므로 사용해도 됨
- `REFRESH` 는 전체 재계산이므로 데이터가 수억 건 이상이면 느려질 수 있음 — 그 시점에 SQL 프로시저로 전환 검토
- Python 파일 불필요 — SQL만으로 완결
- pg_cron 미설치 시 DaaS 운영팀에 설치 요청

---

### 4-2. SQL 프로시저 규칙

증분 적재가 필요하지만 로직이 SQL로 표현 가능한 경우. Python 없이 DB 단에서 완결되고 pg_cron으로 스케줄 등록 가능.

**프로시저 생성**

```sql
CREATE OR REPLACE PROCEDURE vibe.proc_{DB_USER}_{배치명}()
LANGUAGE plpgsql AS $$
DECLARE
    v_calweek   VARCHAR(6);
    v_date_from VARCHAR(8);
    v_date_to   VARCHAR(8);
BEGIN
    -- 집계 대상 주차: 오늘 기준 직전 완료 주
    SELECT TO_CHAR(TO_DATE(MAX(calday), 'YYYYMMDD'), 'IYYYIW')
      INTO v_calweek
      FROM fpw.total_mart
     WHERE calday >= '20240315'
       AND calday <  TO_CHAR(CURRENT_DATE, 'YYYYMMDD')
       AND LENGTH(calday) = 8
       AND calday ~ '^[0-9]{8}$';

    IF v_calweek IS NULL THEN
        RAISE EXCEPTION '집계 가능한 주차 없음';
    END IF;

    -- 주차 → 날짜 범위 (월~일)
    v_date_from := TO_CHAR(
        DATE_TRUNC('week', TO_DATE(v_calweek || '1', 'IYYYIWD')),
        'YYYYMMDD'
    );
    v_date_to := TO_CHAR(
        DATE_TRUNC('week', TO_DATE(v_calweek || '1', 'IYYYIWD')) + INTERVAL '6 days',
        'YYYYMMDD'
    );

    -- DELETE
    DELETE FROM vibe.{DB_USER}_{테이블명}
     WHERE calweek = v_calweek;

    -- INSERT SELECT
    INSERT INTO vibe.{DB_USER}_{테이블명}
        (calweek, plant, plant_nm, material, material_nm, brand_nm,
         ipgo_qty, sale_qty, sale_amt, ord_qty, created_at)
    SELECT
        v_calweek,
        t.plant,
        p.plant_nm,
        t.material,
        m.material_nm,
        m.brand_nm,
        SUM(t.ipgo_qty),
        SUM(t.sale),
        SUM(t.saleamt),
        SUM(t.ordqty),
        NOW()
    FROM fpw.total_mart t
    LEFT JOIN ods.fpw_tplant p ON t.plant = p.plant
    LEFT JOIN (
        SELECT DISTINCT material, material_nm, brand_nm
        FROM ods.fpw_tmaterial
    ) m ON t.material = m.material
    WHERE t.calday BETWEEN v_date_from AND v_date_to  -- BETWEEN으로 인덱스 사용
      AND LENGTH(t.calday) = 8
      AND t.calday ~ '^[0-9]{8}$'
    GROUP BY t.plant, p.plant_nm, t.material, m.material_nm, m.brand_nm;

    RAISE NOTICE '완료: 주차 %, % ~ %', v_calweek, v_date_from, v_date_to;
END;
$$;
```

**수동 실행**

```sql
CALL vibe.proc_{DB_USER}_{배치명}();
```

**pg_cron 스케줄링**

```sql
-- 매주 월요일 오전 9시 자동 실행
SELECT cron.schedule(
    'proc_vibe_{DB_USER}_{배치명}',
    '0 9 * * 1',
    'CALL vibe.proc_{DB_USER}_{배치명}()'
);
```

**주의사항**

- DELETE와 INSERT가 같은 프로시저 안에서 실행되므로 트랜잭션 보장됨
- calday 필터는 반드시 `BETWEEN` 사용 — 프로시저 안에서도 동일 규칙 적용
- `FPW_TMATERIAL` 조인 시 DISTINCT 서브쿼리 필수 — 동일 규칙 적용

---

### 4-3. Python 배치 규칙

> ⚠️ **Python 배치는 수동 실행 권장.** DB 외부 데이터 연동이나 Python 계산이 반드시 필요한 경우에만 선택한다. SQL로 표현 가능하면 Materialized View 또는 SQL 프로시저를 사용할 것.

**SQL 파일 분리 — sql/ 폴더 필수**

SQL은 `.sql` 파일로 분리해서 `sql/` 폴더에 모아둔다. Python 파일 안에 SQL 문자열을 직접 쓰지 않는다.
SQL만 수정할 때 Python 파일을 건드릴 필요가 없고, `.sql` 파일을 에디터에서 직접 실행해 테스트할 수 있다.

```
프로젝트 폴더/
├── .env
├── sql/
│   ├── create_{DB_USER}_{테이블명}.sql    ← CREATE TABLE
│   ├── extract_{DB_USER}_{테이블명}.sql   ← SELECT (집계 쿼리)
│   ├── delete_{DB_USER}_{테이블명}.sql    ← DELETE
│   └── insert_{DB_USER}_{테이블명}.sql    ← INSERT
└── batch_{DB_USER}_{테이블명}.py
```

```python
import os

def load_sql(filename: str) -> str:
    base = os.path.dirname(os.path.abspath(__file__))
    with open(os.path.join(base, "sql", filename), "r") as f:
        return f.read()

CREATE_SQL  = load_sql("create_{DB_USER}_{테이블명}.sql")
EXTRACT_SQL = load_sql("extract_{DB_USER}_{테이블명}.sql")
DELETE_SQL  = load_sql("delete_{DB_USER}_{테이블명}.sql")
INSERT_SQL  = load_sql("insert_{DB_USER}_{테이블명}.sql")
```

**DELETE → INSERT (UPSERT 금지)**

`ON CONFLICT ... DO UPDATE` 는 사용하지 않음. 반드시 같은 트랜잭션 안에서 DELETE 후 INSERT.

```python
with engine.begin() as conn:
    conn.execute(text(DELETE_SQL), {"calweek": calweek})
    conn.execute(text(INSERT_SQL), mappings)   # 리스트 통째로
```

**INSERT 루프 금지**

SQLAlchemy는 리스트를 한 번에 넘기면 내부 배치 처리. 루프는 왕복 횟수를 늘려 느려짐.

```python
# ❌
for i in range(0, len(mappings), 5000):
    conn.execute(text(INSERT_SQL), mappings[i:i+5000])

# ✅
conn.execute(text(INSERT_SQL), mappings)
```

**구간 타이머 필수**

병목 파악을 위해 EXTRACT / INSERT 각 구간에 타이머 로그를 넣을 것.
수십만 건 기준 EXTRACT 10~30초, INSERT 5~15초 내외가 정상.

```python
import time

t = time.time()
rows = conn.execute(text(EXTRACT_SQL), params).fetchall()
log.info(f"  EXTRACT: {time.time()-t:.1f}초, {len(rows)}건")

t = time.time()
conn.execute(text(INSERT_SQL), mappings)
log.info(f"  INSERT:  {time.time()-t:.1f}초")
```

### 4-4. Python 배치 파일 기본 구조

```python
"""
배치명: {batch_name}
설명:  {source} → {target}
      {집계 기준 및 지표}
주기:  수동 실행
작성:  {DB_USER} / {작성일}
"""

import os, logging, time
from datetime import datetime, timedelta
from sqlalchemy import create_engine, text
from dotenv import load_dotenv

load_dotenv()
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger(__name__)

DB_URL = (
    f"postgresql+psycopg2://{os.getenv('DB_USER')}:{os.getenv('DB_PASSWORD')}"
    f"@{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}"
)

TARGET_WEEK = os.getenv("TARGET_WEEK")


def load_sql(filename: str) -> str:
    base = os.path.dirname(os.path.abspath(__file__))
    with open(os.path.join(base, "sql", filename), "r") as f:
        return f.read()


CREATE_SQL  = load_sql("create_{DB_USER}_{테이블명}.sql")
EXTRACT_SQL = load_sql("extract_{DB_USER}_{테이블명}.sql")
DELETE_SQL  = load_sql("delete_{DB_USER}_{테이블명}.sql")
INSERT_SQL  = load_sql("insert_{DB_USER}_{테이블명}.sql")


def calweek_to_date_range(calweek: str) -> tuple:
    year, week = int(calweek[:4]), int(calweek[4:])
    monday = datetime.strptime(f"{year}-W{week:02d}-1", "%G-W%V-%u")
    sunday = monday + timedelta(days=6)
    return monday.strftime("%Y%m%d"), sunday.strftime("%Y%m%d")


def get_target_week(engine) -> str:
    if TARGET_WEEK:
        return TARGET_WEEK
    with engine.connect() as conn:
        row = conn.execute(text(
            "SELECT TO_CHAR(TO_DATE(MAX(calday), 'YYYYMMDD'), 'IYYYIW') "
            "FROM fpw.total_mart "
            "WHERE calday >= '20240315' "
            "  AND calday <  TO_CHAR(CURRENT_DATE, 'YYYYMMDD') "
            "  AND LENGTH(calday) = 8 AND calday ~ '^[0-9]{8}$'"
        )).fetchone()
    if not row or not row[0]:
        raise ValueError("집계 가능한 주차를 찾을 수 없습니다.")
    return row[0]


def run():
    engine = create_engine(DB_URL, echo=False)

    with engine.begin() as conn:
        conn.execute(text(CREATE_SQL))

    calweek = get_target_week(engine)
    week_start, week_end = calweek_to_date_range(calweek)
    log.info(f"▶ 집계 대상 주차: {calweek} ({week_start}~{week_end})")

    t = time.time()
    with engine.connect() as conn:
        rows = conn.execute(text(EXTRACT_SQL), {
            "calweek": calweek, "week_start": week_start, "week_end": week_end
        }).fetchall()
    log.info(f"  EXTRACT: {time.time()-t:.1f}초, {len(rows)}건")

    if not rows:
        log.warning("집계 결과 없음 — 종료")
        return

    t = time.time()
    mappings = [row._mapping for row in rows]
    with engine.begin() as conn:
        conn.execute(text(DELETE_SQL), {"calweek": calweek})
        conn.execute(text(INSERT_SQL), mappings)
    log.info(f"  INSERT:  {time.time()-t:.1f}초")

    log.info(f"✅ 완료: {len(rows)}건 (주차: {calweek})")


if __name__ == "__main__":
    run()
```

---

## 5. 조인 레퍼런스

### 매출 분석 (TOTAL_MART + TPLANT + TMATERIAL)

```sql
SELECT
    t.calday, t.plant, p.plant_nm,
    t.material, m.material_nm, m.brand_nm, m.zzitem_h2_nm,
    t.sale AS sale_qty, t.saleamt AS sale_amt
FROM fpw.total_mart t
LEFT JOIN ods.fpw_tplant p ON t.plant = p.plant
LEFT JOIN (
    SELECT DISTINCT material, material_nm, brand_nm, zzitem_h2_nm
    FROM ods.fpw_tmaterial
) m ON t.material = m.material
WHERE t.calday BETWEEN '20240315' AND '20251231';
```

### 성능: 집계 후 조인 (팩트 먼저 좁히기)

```sql
WITH agg AS (
    SELECT plant, material,
           SUM(ipgo_qty) AS ipgo_qty,
           SUM(sale)     AS sale_qty,
           SUM(saleamt)  AS sale_amt
    FROM fpw.total_mart
    WHERE calday BETWEEN :week_start AND :week_end   -- 날짜 먼저
    GROUP BY plant, material
)
SELECT a.*, p.plant_nm, m.material_nm
FROM agg a
LEFT JOIN ods.fpw_tplant p ON a.plant = p.plant
LEFT JOIN (
    SELECT DISTINCT material, material_nm FROM ods.fpw_tmaterial
) m ON a.material = m.material;
```

### /bic/ 컬럼 포함 쿼리 (Python)

```python
with engine.connect() as conn:
    result = conn.execute(text(
        'SELECT "/bic/zbrand", "/bic/zsaiso", SUM(ordqty) AS ordqty '
        'FROM fpw.odib_aggr '
        'WHERE calmonth = :month '
        'GROUP BY "/bic/zbrand", "/bic/zsaiso"'
    ), {"month": "202501"})
    df = pd.DataFrame(result.fetchall(), columns=result.keys())
```

---

## 6. VIBE 테이블 네이밍 규칙

테이블명은 `.env`의 `DB_USER` 값을 prefix로 사용한다.

```
vibe.{DB_USER}_{테이블명}

예) DB_USER=hong_gildong 이면:
    vibe.hong_gildong_weekly_store_sku
    vibe.hong_gildong_brand_monthly_summary
    vibe.hong_gildong_stock_alert
```

---

## 7. 컬럼 코드 참고

| 컬럼 | 코드 | 의미 |
|------|------|------|
| MATL_TYPE | FERT | 제품 |
| MATL_TYPE | HAWA | 상품 |
| CHANGED | I | 삽입 |
| CHANGED | D | 삭제 |
| FPW_TVENDOR.LANGU | 3 | 한국어 |
