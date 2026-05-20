# kpi-definitions.md — 분석에 자주 쓰는 KPI 산식

> Karpathy LLM Wiki "domain" 카테고리. DW 컬럼은 있으나 "어떻게 합치는지"가 코드에는 없는 산식을 모은다.
> 운영팀별로 정의가 다른 경우 한 가지로 박지 않고 변형을 함께 적었다. 보고 전에는 사용자에게 어떤 정의를 쓸지 한 번 확인한다.

---

## 1. 매출 / 판매

| 지표 | 산식 | 비고 |
| --- | --- | --- |
| 매출액 | `SUM(saleamt)` | 단위(원) 확인 |
| 판매수량 | `SUM(sale)` | — |
| 평균 단가 | `SUM(saleamt) / NULLIF(SUM(sale), 0)` | 0 나눗셈 방어 필수 |
| 객단가 (Average Sales per Store) | `SUM(saleamt) / NULLIF(COUNT(DISTINCT plant), 0)` | 활성 매장 필터(`plant<>''`) 선행 |

## 2. 재고

| 지표 | 산식 | 비고 |
| --- | --- | --- |
| 현재 본사 재고 | `SUM(hstoc_qty) WHERE calday BETWEEN '20240315' AND :asof` | 델타 누적 |
| 현재 매장 재고 | `SUM(sstoc_tmp_qty) WHERE calday BETWEEN '20240315' AND :asof` | 델타 누적 |
| 총 재고 | 본사 재고 + 매장 재고 | 채널·매장별로 분해해 보고하는 게 유용 |

> 단일 calday로 재고를 구하면 그날의 **변동분**이 나온다. 현재고가 아니다. 이 함정은 `eland-daas-rules/SKILL.md` 섹션 2-5에 명시되어 있다.

## 3. 발주 / 입고

| 지표 | 산식 | 비고 |
| --- | --- | --- |
| 발주량 | `SUM(ordqty)` | `fpw.odib_aggr` 또는 `fpw.total_mart` |
| 입고량 | `SUM(ipgo_qty)` | — |
| 입고 충족률 | `SUM(ipgo_qty) / NULLIF(SUM(ordqty), 0)` | 100% 초과 가능 (이월 입고) |
| 발주-입고 격차 | `SUM(ordqty) - SUM(ipgo_qty)` | 기간/벤더/브랜드 단위로 분해 |

## 4. 판매율 / 소진율 (운영별 정의 다름)

> ⚠️ 보고 전에 사용자에게 정의를 확인한다. 같은 단어를 팀마다 다르게 쓴다.

| 변형 | 산식 |
| --- | --- |
| 입고 대비 판매율 | `SUM(sale) / NULLIF(SUM(ipgo_qty), 0)` |
| 총공급 대비 소진율 | `SUM(sale) / NULLIF(SUM(ipgo_qty) + 시작재고, 0)` |
| 매장 진열 대비 판매율 | `SUM(sale) / NULLIF(SUM(매장 누적 재고 변동량 + 시작재고), 0)` |

## 5. 활성 지표 (data-inventory.md 실측 기준 1주)

| 지표 | 산식 | 최근 1주 실측 (20260513~20260519) |
| --- | --- | --- |
| 활성 매장 수 | `COUNT(DISTINCT plant)` (`plant<>''`) | 1,111개 |
| 활성 단품 수 | `COUNT(DISTINCT material)` | 69,608개 |
| 주간 매출액 | `SUM(saleamt)` | ₩34.9B |

> 활성 매장 필터는 `plant<>''` + `brand_nm<>'지정되지 않음'`. `ods.fpw_tplant`는 5만 행 중 대부분이 더미.

## 6. 시즌 / 기간 단위

| 단위 | 표현 | 비고 |
| --- | --- | --- |
| 일 | `calday` BETWEEN 사용 | — |
| 주 (ISO) | Python에서 calday→ISO week 변환 후 BETWEEN | SELECT 절의 `TO_CHAR(TO_DATE(...), 'IYYYIW')`는 OK |
| 월 | `LEFT(calday, 6)` 또는 `calmonth` | — |
| 시즌 | 브랜드별 매핑 다름 ([brands.md](./brands.md) 섹션 2) | 단일 쿼리에서 두 체계 합치지 말 것 |
