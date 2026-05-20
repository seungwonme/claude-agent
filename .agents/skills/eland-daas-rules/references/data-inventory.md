# 접근 가능 데이터 인벤토리 (FPW / ODS)

> 실제 DB 접속 후 확인한 테이블 목록 · 예시 데이터 · 데이터 품질 메모.
> 접속 계정: `.env`의 `DB_USER` 값을 사용한다 (수강생 본인 read-only · FPW/ODS) · 데이터 최신일: **`20260519`** · 확인일: 2026-05-20
> 행 수는 `pg_class` 기반 **추정치**.

---

## 1. 접근 가능 테이블 목록

| 스키마.테이블 | 추정 행 수 | grain (집계 단위) | 설명 |
|---|---:|---|---|
| `fpw.total_mart` | ~70,095,400 | CALDAY+PLANT+MATERIAL | 발주·입고·판매·재고·출고 통합 마트 (핵심, 컬럼 40개) |
| `fpw.odib_aggr` | ~336,933 | 생산오더+구매문서+CALDAY+MATERIAL+PLANT | 생산/발주 집계 |
| `ods.fpw_pmaterial` | ~377,800 | MATERIAL | 상품 상세 마스터 (원가·판매가·담당자·스타일) |
| `ods.fpw_tmaterial` | ~755,564 | MATERIAL+RT_COLOR | 상품 요약(조인용). distinct material = 377,800 |
| `ods.fpw_tplant` | ~50,745 | PLANT | 매장·지역계층 마스터 (※ 대부분 더미, 활성 ~1,111) |
| `ods.fpw_tvendor` | ~257,860 | VENDOR+LANGU | 공급업체 마스터 |
| `ods.fpw_temployee` | ~443,010 | EMPLOYEE+DATETO | 임직원 마스터 (담당자명 변환) |
| `ods.fpw_pzmatnr01` | ~365,516 | /bic/zmatnr01 | 잡화단품 마스터 |
| `ods.fpw_tplant_test` | ~50,713 | — | ⚠️ **테스트 테이블 (문서에 없음, 사용 금지)** |

---

## 2. 테이블별 예시 데이터

### fpw.total_mart (통합 마트)
> 활동 없는 날도 행이 존재하는 **희소 마트**. 재고 컬럼은 일별 순변동(델타).
```
calday=20260519  plant=AC3E  material=NBNEG2141352105
  ordqty=0  ipgo_qty=0  sale=0  saleamt=0  hstoc_qty=0  sstoc_tmp_qty=-1
```

### fpw.odib_aggr (생산/발주 집계)
```
calday=20260126  brand=SP  material=SPMWG4TKU185140  plant=1035  season=4   ordqty=276   ordamt=0
calday=20260423  brand=NK  material=NK9VG2402U19120  plant=1034  season=2   ordqty=0     ordstat=10
calday=20260515  brand=NB  material=NBPFGF730L16300  plant=1031  season=F   ordqty=18    ordamt=3,402,000  vendor=0000501382
```

### ods.fpw_pmaterial (상품 상세 마스터)
> 가격/원가 단위 주의 (sale_price·std_cost는 천원 또는 단가 스케일 — 확인 필요).
```
material=NBPFGF736G15225  brand=NB  season=F  matl_type=HAWA(상품)  sale_price=990   std_cost=275.73
material=NBPFGC156K       brand=NB  season=C  matl_type=HAWA        sale_price=990   std_cost=211.93  vendor=0000501382
```

### ods.fpw_tmaterial (상품 요약 / 조인용)
> material당 ~2행(컬러 grain) → **조인 시 `SELECT DISTINCT` 서브쿼리 필수**.
```
material=SPRLG49U0186105  material_nm=[가나디] 오하아사 별자리 반팔 티, XL, (86)Light Brown
  brand_nm=SPAO  rt_season_nm=겨울  zzitem_h2_nm=패션잡화
material=SPRLG49U0191100  material_nm=[가나디] 오하아사 별자리 반팔 티셔츠, L, (91)Silver
  brand_nm=SPAO  rt_season_nm=겨울  zzitem_h2_nm=패션잡화
```

### ods.fpw_tplant (매장 마스터)
> ⚠️ 5만 행 중 대부분이 더미(`plant=''`, `brand_nm='지정되지 않음'`). 실제 활성 매장은 ~1,111개.
```
plant=''     plant_nm=''  brand=''  brand_nm=지정되지 않음
plant=0000   plant_nm=''  brand=''  brand_nm=지정되지 않음
plant=000N   plant_nm=''  brand=''  brand_nm=지정되지 않음
```

### ods.fpw_tvendor (공급업체 마스터)
> ⚠️ 한국어 코드는 **`langu='3'`** (기존 초안의 `K` 조건은 매칭 0건).
```
vendor=0000016914  langu=3  txtsh=클라비스  txtmd=클라비스
vendor=0000020493  langu=3  txtsh=클라비스  txtmd=클라비스
```

### ods.fpw_temployee (임직원 마스터)
> 유효 레코드는 `dateto='99991231'`.
```
employee=10356363  txtmd=이유진  datefrom=20190701  dateto=99991231
employee=10356420  txtmd=김도희  datefrom=20190701  dateto=99991231
employee=10356707  txtmd=김현수  datefrom=20190701  dateto=99991231
```

### ods.fpw_pzmatnr01 (잡화단품 마스터)
```
matnr01=NBN0FCO11300000  brand=NB  selltype=''  sellgr=''
matnr01=NBN0FCO11316085  brand=NB  selltype=''  sellgr=''
```

---

## 3. 브랜드 분포 (tmaterial 기준, distinct material 수)

| 코드 | 브랜드명 | SKU 수 |
|---|---|---:|
| NB | 뉴발란스 | 181,167 |
| SP | SPAO | 79,476 |
| MI | MIXXO | 43,498 |
| NK | 뉴발란스 키즈 | 34,818 |
| WH | 후아유 | 22,437 |
| RM | 로엠 | 16,402 |
| CL | 클루 | 2 |

> 이랜드 계열 브랜드. `CL 클루`는 SKU 2개라 가벼운 검증용 테스트셋으로 적합.

---

## 4. 데이터 품질 메모 (문서 vs 실제) — ⚠️ 주의

1. **`calday`에 더티값 `'\N'` 존재** — MIN/MAX·정렬 시 `BETWEEN '유효범위'`로 차단 필요 (문서 섹션 3-5 경고와 일치).
2. **데이터 실제 시작일 = `20240315`** — 현재 규칙 문서와 스키마는 이 값으로 정정됨. → **재고 누적 SUM의 시작일에 영향** (현재고 계산 시작일 검증 필요).
3. **`fpw_tvendor.langu = '3'`** (한국어) — 기존 초안의 `K` 조건은 오류. 조인 조건은 `langu='3'` 사용.
4. **`fpw_tplant` 대부분 더미** — 조인/필터 시 `plant<>''` 및 `brand_nm<>'지정되지 않음'` 등으로 활성 매장만 사용.
5. **`MATERIAL` = SKU(컬러·사이즈) 단위** — distinct 377,800개, 주간 활성 ~69,608개. 발주 단위로 더 묶으려면 스타일코드 집계 고려.
6. **`ods.fpw_tplant_test`** — 테스트 테이블, 사용 금지.

---

## 5. 핵심 규모 (최근 1주 `20260513~20260519` 실측)
- 활성 매장 1,111개 · 활성 단품 69,608개
- 발주량 748,971 / 입고량 700,618 / 판매량 745,436
- 매출액 ₩34.9B / 본사재고 델타 +10,878 / 매장재고 델타 −67,170
