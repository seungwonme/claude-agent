---
name: eland-daas-rules
description: 이랜드 패션 DW(PostgreSQL — FPW/ODS/VIBE 스키마) 데이터 조회·집계 코드를 생성·수정할 때 강제로 적용해야 하는 DaaS 가드레일. SQL 작성, FPW/ODS 테이블 조회, VIBE/vibe 집계 테이블, Materialized View, SQL Procedure, Python 배치, CSV Export/csv export 스크립트, 데이터 기반 API/대시보드 개발 시 사용한다. 키워드 "매출", "재고", "발주", "입고", "판매", "생산", "오더", "브랜드", "매장", "단품", "상품", "TOTAL_MART", "ODIB_AGGR", "FPW", "ODS", "VIBE", "vibe", "DaaS", "calday", "calweek", "calmonth", "/bic/", "fpw_tmaterial", "fpw_tplant", "fpw_tvendor", "CSV", "csv", "집계 테이블", "배치"가 등장하면 이 스킬을 호출한다. calday 더티값, 재고 델타값, /bic/ 컬럼 인용, 활성 매장 필터, 마스터 조인 중복 등 이랜드 DW의 데이터 함정을 다룬다.
---

# 이랜드 DaaS 데이터 작업 규칙

이 스킬은 이랜드 패션 데이터웨어하우스(PostgreSQL `FPW` / `ODS` / `VIBE` 스키마)에서 SQL·Materialized View·SQL Procedure·Python 배치를 만들 때 **반드시** 따라야 할 규칙을 정의합니다. 데이터 함정이 다수 존재하므로, 규칙 없이 작성한 쿼리는 거의 항상 행이 뻥튀기되거나 인덱스를 우회해 풀스캔이 되거나, 재고/날짜 값이 잘못 나옵니다.

## 1. 우선 결정: 어떤 적재 방식인가

요청을 받으면 **먼저** 아래 기준으로 방식을 결정하고 사용자에게 이유를 한 줄로 설명한 뒤 코드를 씁니다.

| 조건 | 방식 | 스케줄 |
|---|---|---|
| SQL `GROUP BY` / `SUM` 만으로 완결, 전체 재계산 OK | **Materialized View** | pg_cron `REFRESH` |
| 주차·월 등 특정 기간만 증분 적재, SQL로 표현 가능 | **SQL Procedure** | pg_cron `CALL` |
| 외부 API·파일 결합, Python 계산 필수 | **Python 배치** | 수동 실행 권장 |
| 일회성 조회 (CSV export 등) | **SELECT 한 방** | — |

> 단순 집계를 Python 배치로 만들지 말 것. SQL로 표현 가능하면 Materialized View 또는 SQL Procedure가 우선입니다. 상세 템플릿(MV·Procedure·Python 배치 풀 코드)은 `references/daas-guide.md` 섹션 4 참고.

## 2. 절대 규칙 (모든 SQL에 적용)

### 2-1. `/bic/` 컬럼은 소문자 + 쌍따옴표

```sql
-- 잘못
SELECT /bic/zbrand FROM fpw.odib_aggr;
SELECT "/BIC/ZBRAND" FROM fpw.odib_aggr;

-- 올바름 (DDL 소문자 그대로)
SELECT "/bic/zbrand" FROM fpw.odib_aggr;
```

Python에서는 `text()` 안에서 반드시 쌍따옴표로 감쌉니다. ORM 자동매핑(`automap`)은 `/bic/` 컬럼에서 오동작하므로 `text()` 사용을 권장합니다.

### 2-2. `calday` 필터는 문자열 BETWEEN

`calday`는 `VARCHAR(8)` (YYYYMMDD). 문자열 정렬 = 날짜 정렬이라 BETWEEN이 인덱스를 탑니다. `TO_DATE()`나 `TO_CHAR()`를 calday에 **직접** 씌우면 인덱스를 우회해 풀스캔이 됩니다.

```sql
-- 잘못 (인덱스 우회 → 풀스캔)
WHERE TO_CHAR(TO_DATE(t.calday, 'YYYYMMDD'), 'IYYYIW') = :calweek
WHERE TO_DATE(calday, 'YYYYMMDD') BETWEEN '2025-01-01' AND '2025-03-31'

-- 올바름 (문자열 BETWEEN)
WHERE calday BETWEEN '20240315' AND '20260519'
```

WHERE 절이 아닌 **SELECT 절**의 `TO_DATE()`는 인덱스와 무관하므로 사용해도 됩니다 (예: Materialized View에서 calweek 계산).

`calweek` 기준 필터가 필요하면 Python에서 먼저 날짜 범위로 변환 후 넘깁니다 — 자세한 변환 함수는 `references/daas-guide.md` 참고.

### 2-3. 데이터 시작일 = `'20240315'`

실제 DB 확인 기준 `fpw.total_mart`, `fpw.odib_aggr` 모두 **2024-03-15부터** 데이터가 존재합니다. 이전 일자로 필터를 걸면 빈 결과만 나옵니다. 문서에 "2025-01-01부터"로 쓰여 있는 경우가 있는데 그건 오류입니다.

### 2-4. `calday` 더티값 방어

`calday`에 `'\N'`, 빈 문자열, 8자리 미만 값이 존재합니다. `TO_DATE()`를 쓸 때는 항상 길이·패턴 검증 선행:

```sql
WHERE LENGTH(calday) = 8
  AND calday ~ '^\d{8}$'
```

### 2-5. 재고 컬럼은 **전 기간 SUM** (현재 재고 구할 때)

`HSTOC_QTY`(본사 재고량), `SSTOC_TMP_QTY`(매장 재고량)는 **일별 순변동(델타)** 값입니다. 양수는 재고 증가, 음수는 소진. 특정일 단일 행은 그날 변동분이지 현재 재고가 아닙니다.

```sql
-- 잘못 (특정일 델타값만 — 재고 아님)
WHERE calday = '20260519'
SELECT SUM(hstoc_qty) ...

-- 올바름 (시작일~기준일 누적)
WHERE calday BETWEEN '20240315' AND '20260519'
SELECT SUM(hstoc_qty) AS current_stock ...
```

### 2-6. `FPW_TMATERIAL` 조인은 `SELECT DISTINCT` 서브쿼리

PK가 `(MATERIAL, /bic/aprl_type)` 복합키 + 컬러 grain까지 합쳐져 material당 평균 ~2행이 존재합니다. MATERIAL 단독 조인 시 행이 뻥튀기됩니다.

```sql
-- 잘못 (행 뻥튀기)
LEFT JOIN ods.fpw_tmaterial m ON t.material = m.material

-- 올바름
LEFT JOIN (
    SELECT DISTINCT material, material_nm, brand_nm, zzitem_h2_nm
    FROM ods.fpw_tmaterial
) m ON t.material = m.material
```

### 2-7. `FPW_TVENDOR` 조인은 한국어 조건 `langu = '3'`

다국어 행이 있어 조건 없으면 중복됩니다. **`'K'`가 아닙니다** (구 문서 오류). 실제 한국어 코드는 **`'3'`**.

```sql
LEFT JOIN ods.fpw_tvendor v
       ON o.vendor = v.vendor
      AND v.langu = '3'
```

### 2-8. `FPW_TPLANT`는 활성 매장 필터

5만 행 중 대부분이 더미(`plant=''`, `brand_nm='지정되지 않음'`). 실제 활성 매장은 약 1,111개. 활성 매장 기준 분석에서는 반드시:

```sql
LEFT JOIN ods.fpw_tplant p
       ON t.plant = p.plant
      AND p.plant <> ''
      AND p.brand_nm <> '지정되지 않음'
```

### 2-9. `ods.fpw_tplant_test` 사용 금지

테스트 테이블입니다. 조회·조인·대시보드 소스로 절대 사용하지 않습니다.

### 2-10. 일반 SQL 함정

- **NULL 비교**: `IS NULL` / `IS NOT NULL`. `= NULL` 금지.
- **나눗셈**: `CAST(분자 AS NUMERIC) / NULLIF(분모, 0)` — 0 나눗셈 방어.
- **GROUP BY**: SELECT의 비집계 컬럼 **전부** 포함 (MySQL과 다름).
- **SELECT DISTINCT + ORDER BY**: ORDER BY 컬럼이 SELECT 목록에 있어야 함.

## 3. VIBE 테이블 네이밍

테이블명은 `.env`의 `DB_USER` 값을 prefix로 강제 사용합니다.

```
vibe.{DB_USER}_{테이블명}

예) DB_USER=hong_gildong
    vibe.hong_gildong_weekly_store_sku
    vibe.hong_gildong_brand_monthly_summary
```

## 4. DB 연결 (Python)

`.env`에서 접속정보를 읽고 코드에 직접 쓰지 않습니다. 읽기는 `engine.connect()`, 쓰기는 반드시 `engine.begin()` (트랜잭션 자동 커밋).

```python
import os
from sqlalchemy import create_engine, text
from dotenv import load_dotenv

load_dotenv()
DB_URL = (
    f"postgresql+psycopg2://{os.getenv('DB_USER')}:{os.getenv('DB_PASSWORD')}"
    f"@{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}"
)
engine = create_engine(DB_URL, echo=False)
```

쓰기 작업 시 `engine.connect()`를 쓰면 autocommit이 안 되어 커밋되지 않습니다. 반드시 `engine.begin()` 사용. Python 배치 전체 템플릿은 `references/daas-guide.md` 참고.

## 5. 핵심 테이블 요약

| 테이블 | grain | 행 수 | 메모 |
|---|---|---|---|
| `fpw.total_mart` | CALDAY+PLANT+MATERIAL | ~70M | 핵심 마트. ordqty/ipgo_qty/sale/saleamt/hstoc_qty(델타)/sstoc_tmp_qty(델타) 등 40개 컬럼 |
| `fpw.odib_aggr` | 생산오더+구매문서+CALDAY+MATERIAL+PLANT | ~337K | 생산/발주 집계. `/bic/zbrand`, `/bic/zsaiso` 등 다수 |
| `ods.fpw_pmaterial` | MATERIAL | ~378K | 상품 상세 마스터 (원가·판매가·담당자) |
| `ods.fpw_tmaterial` | MATERIAL+RT_COLOR | ~756K | 상품 요약(조인용). distinct material ~378K → DISTINCT 서브쿼리 필수 |
| `ods.fpw_tplant` | PLANT | ~51K | 활성 ~1,111개. 나머지 더미 → 활성 필터 필수 |
| `ods.fpw_tvendor` | VENDOR+LANGU | ~258K | 한국어 langu='3' |
| `ods.fpw_temployee` | EMPLOYEE+DATETO | ~443K | 유효 레코드는 dateto='99991231' |

전체 컬럼 스키마와 타입은 `references/daas-tables-schema.yaml`, 조인 레퍼런스와 더티값 메모는 `references/data-inventory.md` 참고.

**브랜드 코드**: `NB` 뉴발란스 · `SP` SPAO · `MI` MIXXO · `NK` 뉴발란스 키즈 · `WH` 후아유 · `RM` 로엠 · `CL` 클루(SKU 2개 — 가벼운 테스트셋용).

## 6. 코드 생성 후 자가검토 체크리스트 (필수 출력)

코드를 생성한 뒤 응답 끝에 반드시 아래 체크리스트를 ✅/❌/➖(해당 없음) 형식으로 출력합니다. 모든 항목에 사고를 강제하기 위함입니다.

```
자가검토 결과

[모든 SQL 공통]
- /bic/ 컬럼 소문자 쌍따옴표 사용: ✅/❌/➖
- calday 필터 문자열 BETWEEN 사용 (TO_DATE/TO_CHAR 직접 적용 없음): ✅/❌
- 날짜 범위가 '20240315' 이후: ✅/❌
- GROUP BY에 비집계 컬럼 전부 포함: ✅/❌/➖
- 나눗셈에 NULLIF(분모, 0): ✅/❌/➖
- NULL 비교는 IS NULL / IS NOT NULL: ✅/❌/➖

[조인 시]
- FPW_TMATERIAL 조인: SELECT DISTINCT 서브쿼리로 감쌈: ✅/❌/➖
- FPW_TVENDOR 조인: AND v.langu = '3' 조건: ✅/❌/➖
- FPW_TPLANT 활성 필터(plant<>'', brand_nm<>'지정되지 않음'): ✅/❌/➖
- fpw_tplant_test 미사용: ✅

[재고/날짜 함수 사용 시]
- 재고(hstoc_qty/sstoc_tmp_qty) 현재값 조회: 시작일부터 전 기간 SUM: ✅/❌/➖
- TO_DATE(calday) 사용 시 LENGTH=8 + 정규식 선행: ✅/❌/➖

[VIBE 적재 시]
- 적재 방식 선택 근거 명시 (MV / Procedure / Python): ✅/❌/➖
- 테이블명 vibe.{DB_USER}_{이름} 규칙: ✅/❌/➖
- Python 배치: DELETE→INSERT 구조 (ON CONFLICT 금지): ✅/❌/➖
- Python 배치: SQL을 sql/ 폴더로 분리: ✅/❌/➖
- Python 배치: 같은 engine.begin() 트랜잭션 안에 DELETE+INSERT: ✅/❌/➖
- pg_cron 스케줄 SQL 같이 제공 (MV/Procedure): ✅/❌/➖
```

해당 없는 항목은 ➖로 표시하고 사유를 한 줄로 적습니다. 모든 항목을 ✅로 답하기 위해 형식적으로 통과시키지 말 것 — 실제로 코드에서 그 규칙이 지켜졌는지 다시 보고 답합니다.

## 7. 참조 파일 가이드

스킬 디렉토리의 `references/`에는 원본 DaaS 가이드를 Skill 구조에 맞게 옮기고, 실제 DB 확인값(`data-inventory.md`)을 반영해 보정한 참조 문서를 두었습니다. 필요할 때만 해당 파일을 읽고, 모두 미리 로드하지 않습니다.

- **`references/daas-guide.md`** — SQL 작성·자가검토 체크리스트·VIBE 적재 3방식(Materialized View / SQL Procedure / Python 배치) 전체 코드 템플릿·pg_cron 스케줄 등록·calweek 변환 함수. 코드를 생성할 때 가장 자주 참조합니다.
- **`references/daas-tables-schema.yaml`** — 전체 테이블 스키마(컬럼명·타입·코멘트·조인 힌트). SQL 작성 전 컬럼명·타입·`/bic/` 컬럼 목록을 확인할 때 읽습니다. 이 파일에 없는 컬럼은 절대 만들어내지 않습니다.
- **`references/data-inventory.md`** — 실제 DB 확인 결과(행 수·예시 데이터·브랜드별 SKU 분포·최근 1주 실측 규모)와 데이터 품질 메모(더티값·더미 행·langu='3' 정정 등). 사용자에게 데이터 규모나 함정을 설명할 때 읽습니다.
- **`references/daas-user-guide.md`** — 사용자(비개발자)가 AI에게 어떻게 요청하는지 예시. 사용자 요청 의도가 모호할 때 어떤 형태의 산출물(단순 조회 / VIBE 집계 테이블 / 대시보드)을 기대하는지 추정하는 데 사용합니다.

## 8. 행동 원칙

- **추측 금지** — `references/daas-tables-schema.yaml`에 없는 테이블·컬럼은 만들어내지 않습니다. 모호하면 사용자에게 확인합니다.
- **함수 적용 우선순위** — WHERE 절의 `calday`에는 함수를 씌우지 않습니다. SELECT 절에서만 변환합니다.
- **대용량 테이블** — `fpw.total_mart`는 7천만 행입니다. `calday` 범위를 좁히고, 집계 후 조인(`WITH agg AS ...` 패턴)으로 팩트를 먼저 줄입니다.
- **단위 확인** — `/bic/znopric_a`(결정판매가), `std_cost` 등 가격·원가 컬럼은 단위 스케일(원/천원/단가) 확인이 필요한 경우가 있습니다. 처음 다루는 컬럼이면 샘플 행을 한 번 확인하고 사용자에게 단위를 확인합니다.
- **배포 가능성 ≠ 배포 성공** — build 실패 상태에서 배포 권고를 하지 않습니다.
