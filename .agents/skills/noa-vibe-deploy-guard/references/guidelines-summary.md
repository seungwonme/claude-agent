# 프로젝트 지침 요약 (NoA Vibe + DaaS)

> 본 문서는 프로젝트 내 규약 문서들을 한눈에 보기 위한 **요약본**입니다.
> 실제 강제 규약의 원문은 아래 출처 문서를 따릅니다.
> 규약 충돌 시 보안 규칙을 최우선으로 적용하고, 배포 주제 내부에서는 `one-click-deploy-guardrails.md`를 우선합니다.

**출처 문서**
- `AGENTS.md` — AI 에이전트 단일 진입점 (`CLAUDE.md`는 `@AGENTS.md` 한 줄)
- `security.md` — 보안 개발 기준
- `one-click-deploy-guardrails.md` — 배포 규약
- `.agents/skills/eland-daas-rules/references/daas-guide.md` — 데이터 접근/SQL 규칙
- `.agents/skills/eland-daas-rules/references/daas-tables-schema.yaml` — 테이블 스키마 정의
- `.agents/skills/eland-daas-rules/references/data-inventory.md` — 실제 DB 확인 결과와 데이터 품질 메모
- `.agents/skills/eland-daas-rules/references/daas-user-guide.md` — 사용자(수강생) 가이드

**우선순위:** `보안 > 배포 성공률 > 운영 안정성 > 개발 편의성`

---

## 1. 보안 규약 (최우선)

> 출처: `security.md`

### 적용 대상
- AI/외부 SaaS API 호출 서비스
- 인증·권한·세션·로그인·결제·파일 업로드 기능
- 고객·임직원·협력사·브랜드 데이터를 다루는 코드
- Cloudflare/Vercel/Netlify/Firebase/Supabase/AWS/GCP/Azure 연동
- 사내 운영 도구·자동화 스크립트·배치

### 코드 작성 시 필수
- 클라이언트 코드에 **Secret, API Key, Token, Credential 포함 금지** — 민감 키 호출은 서버사이드에서만
- 인증·권한·요청 검증·rate limit·quota·로깅을 **Provider/DB 호출 전에** 수행
- 사용자 입력은 신뢰하지 않고 schema validation·escaping·allowlist 적용
- 비용 발생 기능은 사용자/조직/브랜드별 한도와 기록 체계 포함
- 위험한 구현 요구 시 안전한 대안을 제안하고 구현

### 리뷰 관점
- Secret이 브라우저 번들·저장소·로그·에러 메시지에 노출되는지
- 인증된 사용자 vs 권한 있는 사용자 구분 (IDOR 포함)
- 서버에서 요청 크기·파일 타입·모델·비용·호출량 제한 여부
- 외부 입력이 SQL·HTML·shell·URL·prompt에 안전하게 전달되는지
- 실패 케이스에서 과도한 정보가 노출되지 않는지
- 배포 산출물·CI에서 Secret Scan 수행 여부

---

## 2. 데이터(DaaS) 규약

> 출처: `.agents/skills/eland-daas-rules/references/daas-guide.md`, `.agents/skills/eland-daas-rules/references/daas-tables-schema.yaml`, `.agents/skills/eland-daas-rules/references/data-inventory.md`

### 스키마 구조
| 스키마 | 역할 | 권한 |
|--------|------|------|
| `FPW` | 마트/집계 (TOTAL_MART, ODIB_AGGR) | **읽기 전용** |
| `ODS` | 원천 마스터 (상품·매장·벤더·임직원) | **읽기 전용** |
| `VIBE` | 팀별 가공 테이블 | 생성 가능 (`vibe.{DB_USER}_{테이블명}`) |

### SQL 필수 규칙
- `/bic/` 컬럼은 소문자 그대로 **쌍따옴표**: `"/bic/zbrand"`
- `calday`(VARCHAR)는 **`BETWEEN` 사용**, `TO_DATE()`/`TO_CHAR()` 직접 적용 금지 (인덱스 우회 → 풀스캔)
- 실제 데이터 시작일은 **`20240315`**. 현재고 계산은 *`20240315`~기준일 전 기간 SUM*
- **재고 컬럼(`HSTOC_QTY`, `SSTOC_TMP_QTY`)은 일별 순변동(델타)** → 특정일 단일값을 현재고로 사용 금지
- `FPW_TMATERIAL` 조인 시 **`SELECT DISTINCT` 서브쿼리**로 감싸기 (복합키, 행 중복 방지)
- `FPW_TVENDOR` 조인 시 한국어 조건은 **`langu='3'`** 필수
- `FPW_TPLANT`는 더미 행이 많으므로 활성 매장 분석 시 **`plant<>''`**, **`brand_nm<>'지정되지 않음'`** 조건 적용
- 나눗셈은 **`NULLIF(분모, 0)`**, `GROUP BY`에 비집계 컬럼 전부 포함

### VIBE 적재 방식 선택
| 조건 | 방식 | 스케줄 |
|------|------|--------|
| 단순 집계, 전체 재계산 OK | **Materialized View** | pg_cron `REFRESH` |
| 증분 적재, SQL로 표현 가능 | **SQL 프로시저** | pg_cron `CALL` |
| 외부 연동·Python 계산 필요 | **Python 배치** | 수동 실행 |

- Python 배치는 `DELETE → INSERT`만 허용 (UPSERT 금지), SQL은 `sql/` 폴더로 분리, 접속정보는 `.env`
- 코드 생성 후 **자가검토 체크리스트** 결과 보고 필수

### AI 행동 규칙
- 추측으로 테이블/컬럼명 생성 금지, 스키마 yaml에 없는 컬럼 사용 금지
- 대용량 테이블 조회 시 성능 고려 필수

---

## 3. 배포 규약

> 출처: `one-click-deploy-guardrails.md`

### 역할
- **AI는 배포를 수행하지 않는다.** 코드 생성·구조·검증만 책임지고, 배포(ZIP 업로드)는 **사람**이 NoA Vibe 원클릭 플랫폼에서 진행

### 기술 스택 (고정)
- **Next.js (App Router) + TypeScript + Node.js LTS + npm**
- 패키지 매니저 `npm` 고정 (`package-lock.json` 1개), yarn/pnpm/bun 금지
- 필수 스크립트: `build`, `start`, `zip`

### 배포 전 검증 게이트
- lockfile → lint → typecheck → **build(FAIL 시 차단)** → **env 검증(누락 시 차단)** → migration
- **build 또는 env가 FAIL이면 배포 권고 금지** — "배포 가능성 ≠ 실제 배포 성공" 혼동 표현 금지

### ZIP 패키징
- ZIP 루트에 `package.json` 위치 (래핑 폴더 금지)
- **제외:** `node_modules/`, `.next/`, `.turbo/`, `.cache/`, `.git/`
- **포함 허용:** `.env` (내부망 정책)

### 미지원 스택 (기본 경로 사용 금지)
- Python 웹앱(Streamlit/Gradio/Flask/FastAPI/Django), 모노레포/멀티패키지, 네이티브(Electron/RN/Flutter), 비-Node 서버(Rails/Spring 등)
- 요청 시 → 미지원 고지 후 **Next.js 대안 우선 제안**

---

## 한 줄 요약
> **"Secret은 서버사이드에만, FPW/ODS는 읽기만, 가공은 VIBE에, SQL은 정해진 규칙대로 — 앱은 Next.js로만 만들어 검증 통과 후 ZIP 배포."**
