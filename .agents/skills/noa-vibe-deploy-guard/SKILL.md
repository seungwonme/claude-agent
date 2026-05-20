---
name: noa-vibe-deploy-guard
description: 이랜드 패션 사내 "NoA Vibe" 원클릭 배포 플랫폼에 올릴 Next.js 앱의 배포·보안 가드레일. NoA Vibe 가이드 번들 또는 루트 AGENTS.md가 이 스킬을 지정한 프로젝트에서는 배포 가능한 앱·대시보드 코드 생성/수정/배포 준비 시 사용자가 배포를 명시하지 않아도 적용한다. ZIP 패키징(node_modules·.next 제외, 루트 package.json), 배포 전 검증 게이트(npm ci/npm install, lint·typecheck·build·env·migration, import/API route 오류), 보안 hard rules(Secret 서버사이드 격리, 인증·세션, IDOR, injection·SSRF, AI API 비용·model allowlist, webhook signature), 미지원 스택 차단(Streamlit·Flask·모노레포)을 정리한다. NoA Vibe 플랫폼 한정 규칙이며, 외부 배포나 범용 Next.js 작업에는 그대로 일반화하지 않는다.
---

# NoA Vibe 원클릭 배포 가드레일

이랜드 패션 사내 NoA Vibe 플랫폼에 배포할 코드를 생성·수정·검토할 때 적용하는 강제 규약. AI는 배포 자체는 수행하지 않으며, 코드 생성·구조·검증만 책임진다.

본 스킬은 다음 reference 문서들의 핵심 규칙을 통합한다.

- `references/one-click-deploy-guardrails.md` — 배포 규약
- `references/security.md` — 보안 개발 기준
- `references/guidelines-summary.md` — 전체 요약 (사람용)

## 적용 범위

본 가이드는 다음 컨텍스트에 적용한다.

- 사용자가 `NoA Vibe`, `노아 바이브`, `원클릭 배포`, `사내 ZIP 배포`, `이랜드 패션 배포` 같은 컨텍스트를 명시
- 프로젝트 루트의 `AGENTS.md` / `CLAUDE.md`가 본 스킬을 스킬 매핑 또는 단일 소스로 지정 (이랜드 NoA Vibe 강의 템플릿 등)
- 본 NoA Vibe 가이드 번들 안에서 배포 가능한 앱·대시보드 코드를 생성/수정하거나 ZIP·빌드·배포 준비를 수행

일반 Next.js 작업·외부(Vercel·AWS) 배포·범용 보안 리뷰에는 이 가이드를 그대로 일반화하지 않는다. 그 경우는 글로벌 SOP를 따른다.

## 우선순위 (충돌 시)

1. **보안** (`security.md`) — 다른 모든 규약을 압도
2. **배포 성공 가능성** (`one-click-deploy-guardrails.md`) — 배포 주제 내부에서 1순위
3. **운영 안정성**
4. **개발 편의성**

규칙 적용 순서: "보안 vs 배포 충돌 시 보안 우선, 배포 주제 내부 충돌은 03 원본 우선." 확신이 없으면 추정하지 말고 안전 기본값으로 고정한다.

## 스택 (Hard Fix)

- **프레임워크**: Next.js (App Router, `src/app`)
- **언어**: TypeScript
- **런타임**: Node.js LTS (`package.json`의 `engines.node`에 명시)
- **패키지 매니저**: `npm` 고정. `pnpm`/`yarn`/`bun` 제안 금지. 락파일은 `package-lock.json` 1개만
- **구조**: 단일 패키지. 모노레포·workspaces·multi-package 금지

> 본 스킬은 NoA Vibe 플랫폼 한정. 글로벌 SOP(`pnpm`/`uv`/`bunx` 기본값)와 충돌하면 NoA Vibe 컨텍스트에서는 본 스킬이 우선.

사용자가 다른 스택을 요구해도 미지원 사실을 먼저 고지하고 Next.js 대안 제시. 자세한 처리 방식은 `references/one-click-deploy-guardrails.md` 섹션 2 N-005, 섹션 6 D-002, 부록 A 참조.

## 필수 `package.json` 스크립트

```json
{
  "scripts": {
    "build": "...",
    "start": "...",
    "zip": "...",
    "lint": "...",
    "typecheck": "..."
  }
}
```

`lint`와 `typecheck`는 가능하면 둘 다 유지한다. 존재할 경우 검증 게이트에서 **통과 필수**.

상세 셋업은 `references/project-setup.md` 참조.

## ZIP 패키징 (배포 오류 1순위 원인)

**포함**: `src/`, `public/`, `package.json`, `package-lock.json`, `next.config.*`, `tsconfig.json`, 빌드에 필요한 정적 자산

**반드시 제외**: `node_modules/`, `.next/`, `.turbo/`, `.cache/`, `.git/`, `.github/`, `coverage/`, `dist/`, 1MB 초과 임시 파일

**구조 규칙**:
- ZIP 루트에 `package.json` 1단 깊이 (래핑 폴더 추가 금지)
- 심볼릭 링크·하드링크 포함 금지
- 파일명에 OS 의존 특수문자(`?`, `*`, `:`) 금지
- ZIP 내부 경로 구분자는 `/` 고정 (Windows 백슬래시 금지)

**`.env` 포함 정책 (중요한 경계)**:
- **NoA Vibe 내부망 업로드에 한해서만** `.env`·`.env.local` ZIP 포함 허용 (S3 내부망 통제)
- 저장소 커밋·외부 플랫폼(Vercel/Netlify 등) 배포·공개 공유에는 **절대 포함 금지**
- Secret은 여전히 Secret Manager 또는 NoA Vibe Env UI에서 관리하는 것을 권장

상세 규칙·검증 스크립트는 `references/zip-packaging.md` 참조.

## 배포 전 검증 게이트

| 항목 | FAIL 시 처리 |
| --- | --- |
| 단일 lockfile 정합성 | **차단** |
| 의존성 설치 검증 (`npm ci` 우선, 필요 시 `npm install`) | **차단** |
| `lint` (있을 때) | **통과 필수** (FAIL 시 사용자에게 사유 보고, 진행 여부 결정) |
| `typecheck` (있을 때) | **통과 필수** (동일) |
| 프로덕션 `build` 및 import/API route 컴파일 오류 | **배포 권고 금지** |
| 필수 환경변수 스키마 검증 | **배포 권고 금지** |
| DB 마이그레이션 사전 검증 | **변경 포함 시 통과 필수** |
| 파괴적 DB 변경 (`DROP`·`RENAME`·NOT NULL 추가) | **호환 레이어 없이 즉시 반영 금지** (단계별 마이그레이션·롤백 전략 필수) |
| dependency audit (`npm audit`) | **HIGH/CRITICAL은 사용자 결정**, 보안 권고 누락 금지 |
| Secret Scan (저장소 + 빌드 산출물) | **HIGH는 차단** |

`build` 또는 `env-validate`가 FAIL이면 "배포 가능" 표현 금지. "배포 가능성"과 "실제 배포 성공"을 혼동 표현 금지.

상세 절차·보고 포맷은 `references/one-click-deploy-guardrails.md` 섹션 4(검증 게이트), 섹션 7(보고 규칙) 참조.

## 보안 Hard Rules

### A. Secret 격리 (불변조건)

1. 브라우저 코드에 민감 API Key·Token·Credential 포함 금지
2. `VITE_*`, `PUBLIC_*`, `NEXT_PUBLIC_*`, `REACT_APP_*` 환경변수에 Secret 금지
3. AI Provider / 결제 / 문자·메일 / 관리자 API 호출은 **서버 라우트**(`src/app/api/**`)에서만
4. 로그·에러 응답에 Secret·Token·인증 쿠키·개인정보 원문 금지
5. 배포 산출물에 Secret Scan 통과 필수

### B. 인증·세션 (반드시 적용)

- 세션 쿠키: `HttpOnly` + `Secure` + `SameSite` 적용
- JWT: 짧은 만료, 서명 서버 검증, refresh token은 JS에서 접근 불가
- OAuth: redirect URI·state·nonce 검증
- 로그아웃 시 세션/refresh token 무효화
- localStorage에 장기 access token 저장 금지
- 사용자 id·조직 id·role을 클라이언트 값만으로 신뢰 금지 (서버 재계산)

### C. 권한 (IDOR 방지)

- 데이터 조회·수정·삭제 시 소유자/조직 범위를 쿼리 조건에 포함
- 관리자 API는 별도 role/permission 검증 + 감사 로그
- Supabase 사용 시 RLS 활성화·정책 테스트 필수
- service role key는 서버에서만

### D. 입력 검증·Injection 방어

- 모든 외부 입력(body, query, header, cookie, file metadata, webhook payload, AI prompt, redirect URL)에 schema validation
- SQL: ORM 또는 parameterized query. 문자열 연결 금지. 동적 정렬 컬럼 allowlist
- HTML: 사용자 입력 렌더링 시 sanitize, Markdown은 HTML 허용 명시적 제한, CSP 검토
- Shell: 사용자 입력을 shell command 직접 연결 금지, 인자 배열 API 사용
- SSRF: 사용자 입력 URL을 서버에서 직접 fetch 금지, 도메인 allowlist, 내부 IP·localhost·metadata endpoint 차단

### E. AI API 비용·남용 방어

AI Provider(Gemini/OpenAI/Anthropic) SDK는 브라우저에서 직접 호출 금지. **서버 라우트**(`src/app/api/ai/**`)를 통해서만 호출하며, Provider 호출 전 다음을 모두 검증:

- 로그인·세션·조직/브랜드 권한 확인
- prompt 길이·첨부 파일 크기·타입 제한
- **모델 allowlist** (고비용 모델은 관리자 권한)
- **요청당 max output token 제한**
- 사용자별·조직별·브랜드별 일일 호출·비용 한도
- 호출 이력 저장 (user_id, model, tokens, cost, ts)
- Provider 콘솔에서 월간 지출 한도 설정

### F. 파일 업로드·Webhook·관리자

- 업로드: 확장자·MIME·크기·개수·저장 경로 제한, 실행 가능 확장자 차단, 파일명 서버 재생성
- Webhook: signature 검증, timestamp replay 방지, idempotency key 저장, schema validation
- 관리자 페이지: 별도 role/permission + 감사 로그 + 대량 작업 재확인

상세 기준·금지·허용 예시는 `references/security-rules.md` 참조 (Codex 리뷰로 보강된 카테고리별 hard rule).

## 작업 유형별 진입 순서

코드 생성·리뷰를 시작하기 전에 어떤 reference를 먼저 읽을지 결정한다.

| 사용자 의도 | 먼저 읽을 파일 |
| --- | --- |
| 새 Next.js 프로젝트 셋업 | `references/project-setup.md` |
| ZIP 만드는 스크립트 작성 | `references/zip-packaging.md` |
| 배포 직전 점검·보고 | `references/one-click-deploy-guardrails.md` 섹션 4, 섹션 7 |
| 인증·세션·로그인 | `references/security-rules.md` "B. 인증·세션" |
| 권한·관리자·결제 | `references/security-rules.md` "C·F" + `references/security.md` 권한 섹션 |
| AI API 호출 코드 | `references/security-rules.md` "E. AI API" + `references/security.md` AI API 섹션 |
| Injection·SSRF·파일 업로드 | `references/security-rules.md` "D·F" |
| Webhook 수신 | `references/security-rules.md` "F. Webhook" |
| DB 마이그레이션 | `references/one-click-deploy-guardrails.md` N-004 |
| 미지원 스택 요청 받음 | `references/one-click-deploy-guardrails.md` 부록 A |
| 전체 요약 / 비개발자 설명 | `references/guidelines-summary.md` |
| 데이터 조회·집계 코드 | 본 스킬 범위 밖. `eland-daas-rules` 가이드 확인 |

## 코드 생성 후 자가검토 (필수)

코드를 생성·수정한 뒤 다음 형식으로 보고한다. **각 항목에 실행 증거(명령·출력 요약·도구명)를 함께 기록**한다.

```text
[ONE_CLICK_DEPLOY_CHECK]
checks:
- install: PASS|FAIL|SKIP (실행: npm ci 또는 npm install, 사유: <FAIL/SKIP 이유>)
- lint: PASS|FAIL|SKIP (실행: <명령>, 사유: <FAIL/SKIP 이유>)
- typecheck: PASS|FAIL|SKIP (실행: <명령>)
- build: PASS|FAIL (실행: npm run build, import/API route 오류 포함, 시간: ...)
- env-validate: PASS|FAIL (누락 변수: <목록 또는 없음>)
- migration-validate: PASS|FAIL|N/A (변경: <DROP/RENAME 여부>, 호환 레이어: <있음/없음/N/A>)
- dependency-audit: PASS|FAIL|SKIP (도구: npm audit, HIGH/CRIT: <건수>)
- secret-scan: PASS|FAIL|SKIP (도구: gitleaks/trufflehog, 범위: 저장소+dist)
- zip-package-rule: PASS|FAIL (검사: ZIP 루트 package.json, 제외 대상, 크기)

자가검토 결과:
- Secret/API Key 노출: ✅/❌ (근거: <파일·라인 또는 "검사 통과">)
- 인증·세션 적용: ✅/❌/N/A (근거: HttpOnly/Secure/SameSite 적용 위치)
- IDOR 방어: ✅/❌/N/A (근거: 권한 조건 포함된 쿼리 위치)
- 외부 입력 검증: ✅/❌/N/A (도구: zod/yup 등, 위치)
- AI API 가드: ✅/❌/N/A (rate limit·model allowlist·output token 적용 위치)
- ZIP 제외 대상: ✅/❌ (검증 명령: unzip -l ... | grep ...)
- 환경변수 누락: ✅/❌ (누락 변수: <목록>)
```

`✅` 표시만 두고 근거를 비우는 보고는 **허위 PASS로 간주**한다.

플랫폼·런타임을 새로 결정했거나 처음 보고할 때는 `references/one-click-deploy-guardrails.md` 섹션 7-1의 상세 보고 포맷(`[ONE_CLICK_DEPLOY_REPORT]`)을 사용한다.

## AI 행동 규칙

- 추측으로 테이블·컬럼·라이브러리·환경변수 만들지 않는다
- 사용자의 명시 요구 없이 과도한 의존성 추가 금지
- 배포 가능성과 실제 배포 성공을 혼동 표현 금지
- `build` 실패 상태에서는 배포 권고 금지
- 위험한 구현 요구를 받으면 안전한 대안을 먼저 제시
- 본 스킬은 NoA Vibe 한정 — 일반 Next.js 작업에 강제 적용하지 않는다

## 관련 가이드

- 데이터 조회·VIBE 적재·SQL 작성: `eland-daas-rules`
- 본 가이드는 배포·보안 가드레일만 다룬다. SQL 규칙은 본 가이드 범위 밖
