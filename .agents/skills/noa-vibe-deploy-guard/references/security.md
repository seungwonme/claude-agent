# Security Development Guide

최종 업데이트: 2026-05-20

## 문서 목적

이 문서는 법인 내 AI 서비스, 웹 서비스, 내부 운영 도구, 외부 공개 서비스 개발 시 공통으로 적용해야 하는 보안 개발 기준을 정의한다.

본 문서는 특정 사고 1건에 대한 사후 조치 문서가 아니라, API Key 노출, 인증 우회, 권한 오남용, 개인정보 유출, 비정상 비용 발생, 외부 공격 자동화 등 반복적으로 발생할 수 있는 보안 리스크를 코딩 단계에서 줄이기 위한 기준 문서다.

개발자, 리뷰어, AI 코딩 에이전트는 기능 구현, 코드 리뷰, 배포 전 점검 시 이 문서를 기준으로 판단한다.

## 적용 대상

아래 유형의 프로젝트는 본 문서를 적용한다.

- AI API를 사용하는 서비스
- 외부 SaaS API를 호출하는 서비스
- 고객, 임직원, 협력사, 브랜드 데이터를 다루는 서비스
- 로그인, 권한, 세션, 결제, 파일 업로드 기능이 있는 서비스
- Cloudflare, Vercel, Netlify, Firebase, Supabase, AWS, GCP, Azure 등을 사용하는 웹 서비스
- 사내 운영 도구, 관리자 페이지, 자동화 스크립트, 배치 작업

## 에이전트 사용 기준

AI 코딩 에이전트는 코드 작성 또는 코드 리뷰 시 이 문서를 보안 기준으로 사용해야 한다.

### 코드 작성 시

에이전트는 다음 조건을 만족하는 코드를 작성해야 한다.

- 클라이언트 코드에 Secret, API Key, Token, Credential을 포함하지 않는다.
- 외부 API 호출 중 민감한 Key가 필요한 호출은 서버사이드에서만 수행한다.
- 인증, 권한, 요청 검증, rate limit, quota, 로깅을 Provider 또는 DB 호출 전에 수행한다.
- 사용자 입력은 신뢰하지 않고 schema validation, escaping, allowlist를 적용한다.
- 비용이 발생하는 기능은 사용자별, 조직별, 브랜드별 한도와 기록 체계를 포함한다.
- 보안상 위험한 구현을 요구받으면 안전한 대안을 제안하고 구현한다.

### 코드 리뷰 시

에이전트는 다음 관점으로 리뷰해야 한다.

- Secret이 브라우저 번들, 저장소, 로그, 에러 메시지에 노출되는지
- 인증된 사용자와 권한 있는 사용자를 구분하고 있는지
- 다른 사용자 또는 다른 조직의 데이터에 접근할 수 있는 IDOR 취약점이 있는지
- 서버에서 요청 크기, 파일 타입, 모델, 비용, 호출량을 제한하는지
- 외부 입력이 SQL, HTML, shell command, URL, prompt 등에 안전하게 전달되는지
- 실패 케이스에서 과도한 정보가 반환되지 않는지
- 배포 산출물과 CI에서 Secret Scan이 수행되는지

리뷰 결과는 가능하면 다음 형식으로 작성한다.

```md
보안 리뷰 결과:
- [필수 수정] ...
- [권장 수정] ...
- [확인 필요] ...
- [양호] ...
```

## 핵심 원칙

### 1. Secret은 클라이언트에 존재하지 않는다

API Key, Secret, Token, Private Key, Service Role Key는 브라우저, 모바일 앱 번들, 정적 파일, 공개 저장소, 로그, 에러 메시지에 포함되어서는 안 된다.

### 2. 클라이언트는 신뢰하지 않는다

브라우저, 모바일 앱, 외부 사용자가 보낸 요청은 모두 변조 가능하다고 가정한다. 권한, 가격, 모델명, 사용자 id, 조직 id, 사용량, role 값은 클라이언트 값을 신뢰하지 않고 서버에서 검증 또는 재계산해야 한다.

### 3. 권한 검사는 서버에서 수행한다

UI에서 버튼을 숨기는 것은 보안 조치가 아니다. 데이터 조회, 수정, 삭제, 비용 발생, 관리자 기능은 서버에서 인증과 권한 검사를 통과해야 한다.

### 4. 비용이 발생하는 기능은 한도를 가진다

AI API, 문자 발송, 이메일 발송, 이미지 생성, 파일 변환, 크롤링, 결제 API 등 비용이 발생하는 기능은 사용자별, 조직별, 브랜드별 한도를 가져야 한다.

### 5. 보안 검사는 자동화한다

문서와 리뷰만으로는 누락을 막기 어렵다. 린트, 타입 체크, 테스트, Secret Scan, dependency scan, 빌드 산출물 검사를 CI에 포함해야 한다.

## 보안 불변조건

아래 조건은 프로젝트 유형과 무관하게 우선 적용한다.

1. 브라우저 코드에서 민감한 API Key를 읽거나 포함하지 않는다.
2. `VITE_*`, `PUBLIC_*`, `NEXT_PUBLIC_*`, `REACT_APP_*` 환경 변수에는 Secret을 넣지 않는다.
3. AI Provider, 결제 Provider, 문자/메일 Provider, 관리자 API 호출은 서버에서 수행한다.
4. 서버는 외부 API 호출 전에 인증, 권한, 입력 검증, rate limit, quota를 검증한다.
5. 사용자 또는 조직 식별자는 클라이언트 요청값만으로 신뢰하지 않는다.
6. 로그에는 Secret, Token, 인증 쿠키, 개인정보 원문, 민감한 입력 전문을 저장하지 않는다.
7. 파일 업로드는 확장자, MIME type, 크기, 개수, 저장 경로를 제한한다.
8. DB 접근은 최소 권한 원칙을 적용하고, service role key는 서버에서만 사용한다.
9. 관리자 기능은 별도 권한과 감사 로그를 가진다.
10. 배포 전 저장소와 빌드 산출물에 Secret Scan을 수행한다.

## Secret 및 API Key 관리

### 금지 항목

아래 값은 클라이언트 코드, 정적 파일, 공개 저장소, 문서, 이슈, 채팅, 로그에 포함하지 않는다.

- AI Provider API Key
- Cloud Provider Access Key
- Supabase Service Role Key
- Database URL
- OAuth Client Secret
- JWT Signing Secret
- Webhook Signing Secret
- Payment Secret Key
- SMTP Password
- Private Key 또는 인증서
- 관리자용 Token
- 장기 유효 Personal Access Token

### 금지 예시

```env
VITE_GEMINI_API_KEY=...
NEXT_PUBLIC_OPENAI_API_KEY=...
PUBLIC_SUPABASE_SERVICE_ROLE_KEY=...
REACT_APP_PAYMENT_SECRET_KEY=...
```

```ts
const apiKey = import.meta.env.VITE_GEMINI_API_KEY;
const serviceRoleKey = process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY;
```

### 허용 예시

서버 런타임에서만 Secret을 읽는다.

```ts
const apiKey = env.GEMINI_API_KEY;
```

클라이언트에는 공개되어도 되는 값만 전달한다.

```env
VITE_APP_ENV=production
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SENTRY_DSN=...
```

공개 클라이언트 키로 설계된 값이라도 반드시 권한 정책을 함께 적용한다. 예를 들어 Supabase anon key는 공개 가능하지만, Row Level Security가 없으면 보안상 안전하지 않다.

### 운영 기준

- Secret은 Secret Manager, Cloudflare Worker Secret, GitHub Actions Secret, Vercel Environment Variables 등 관리형 저장소에 등록한다.
- 개발, 스테이징, 운영 Secret은 분리한다.
- 퇴사, 외주 종료, 사고 의심, 저장소 노출 시 즉시 rotate한다.
- Secret은 최소 권한으로 발급한다.
- 가능하면 도메인, IP, referrer, API scope, 월간 사용량 제한을 설정한다.
- `.env`, `.env.local`, credential 파일은 `.gitignore`에 포함한다.

## AI API 보안 기준

AI API는 비용과 데이터 유출 리스크가 크므로 별도 기준을 적용한다.

### 클라이언트 직접 호출 금지

브라우저에서 Gemini, OpenAI, Anthropic 등 Provider SDK를 직접 호출하지 않는다.

금지:

```ts
import { GoogleGenerativeAI } from "@google/generative-ai";
import { GoogleGenAI } from "@google/genai";
import OpenAI from "openai";
import Anthropic from "@anthropic-ai/sdk";
```

권장:

```ts
await fetch("/api/ai/generate", {
  method: "POST",
  credentials: "include",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    prompt,
    brandId,
  }),
});
```

### 서버 처리 기준

AI 요청 서버는 Provider 호출 전에 다음을 수행한다.

- 로그인 또는 세션 검증
- 사용자 상태 확인
- 조직, 브랜드, 프로젝트 접근 권한 확인
- 요청 schema validation
- prompt 길이 제한
- 첨부 파일 크기와 타입 제한
- 허용 모델 allowlist 확인
- 요청당 최대 output token 제한
- 사용자별 rate limit 확인
- 조직 또는 브랜드별 quota 확인
- 비용 추정 및 한도 확인
- 호출 이력 저장

### 비용 방어 기준

- 사용자별 일일 호출 한도
- 조직 또는 브랜드별 일일 호출 한도
- 사용자별 일일 비용 한도
- 조직 또는 브랜드별 일일 비용 한도
- 모델별 사용 가능 권한 분리
- 고비용 모델 관리자 승인
- 비정상 사용량 알림
- 한도 초과 시 Provider 호출 전 차단
- 결제 카드 또는 Provider 계정의 월간 지출 한도 설정

## 인증 및 세션 보안

### 필수 기준

- 인증은 서버에서 검증한다.
- 세션 쿠키는 `HttpOnly`, `Secure`, `SameSite`를 적용한다.
- JWT는 만료 시간을 짧게 유지하고 서명 검증을 서버에서 수행한다.
- refresh token은 클라이언트 JavaScript에서 접근할 수 없게 관리한다.
- 로그아웃 시 세션 또는 refresh token을 무효화한다.
- 비밀번호를 저장해야 하는 경우 강한 단방향 해시를 사용한다.
- OAuth 로그인은 redirect URI, state, nonce 검증을 적용한다.

### 금지 항목

- localStorage에 장기 유효 access token 저장
- 클라이언트 role 값만 믿고 관리자 기능 허용
- 만료 없는 JWT 사용
- 디버그용 우회 로그인 계정 운영 배포
- 사용자 id를 요청 body에서 받아 그대로 권한 판단

## 권한 및 데이터 접근 제어

### IDOR 방지

다음과 같은 구현은 위험하다.

```ts
const order = await db.order.findUnique({
  where: { id: request.params.orderId },
});
```

권한 범위를 함께 검증해야 한다.

```ts
const order = await db.order.findFirst({
  where: {
    id: request.params.orderId,
    organizationId: user.organizationId,
  },
});
```

### 필수 기준

- 데이터 조회, 수정, 삭제 시 소유자 또는 조직 범위를 조건에 포함한다.
- 관리자 API는 별도 role 또는 permission을 확인한다.
- 대량 다운로드, export, 삭제 기능은 추가 권한과 감사 로그를 적용한다.
- Supabase 사용 시 RLS를 활성화하고 정책을 테스트한다.
- service role key는 서버에서만 사용한다.

## 입력값 검증

모든 외부 입력은 신뢰하지 않는다.

검증 대상:

- request body
- query string
- path parameter
- header
- cookie
- file metadata
- webhook payload
- AI prompt
- redirect URL
- sort, filter, page, limit 값

권장 기준:

- schema validation 사용
- enum 또는 allowlist 사용
- 길이, 범위, 개수 제한
- 서버에서 기본값 적용
- 예상하지 않은 필드는 거부 또는 제거
- 에러 메시지에 내부 구조 노출 금지

## Injection 방어

### SQL Injection

- ORM 또는 parameterized query를 사용한다.
- 문자열 연결로 SQL을 만들지 않는다.
- 동적 정렬 컬럼은 allowlist를 적용한다.

### XSS

- 사용자 입력을 HTML로 렌더링하지 않는다.
- 필요한 경우 sanitize library를 사용한다.
- Markdown 렌더링 시 HTML 허용 여부를 명시적으로 제한한다.
- CSP 적용을 검토한다.

### Command Injection

- 사용자 입력을 shell command에 직접 연결하지 않는다.
- shell 실행이 필요하면 인자 배열 기반 API를 사용한다.
- 파일 경로는 허용된 디렉터리 안으로 제한한다.

### SSRF

- 사용자가 입력한 URL을 서버에서 직접 fetch하지 않는다.
- 외부 URL 호출이 필요하면 도메인 allowlist를 적용한다.
- 내부 IP, localhost, metadata endpoint 접근을 차단한다.

## 파일 업로드 보안

파일 업로드 기능은 다음 기준을 적용한다.

- 파일 크기 제한
- 파일 개수 제한
- 허용 확장자 allowlist
- MIME type 확인
- 서버에서 파일명 재생성
- 업로드 경로 고정
- 실행 가능한 확장자 차단
- 이미지 또는 문서 처리 시 악성 파일 검사 검토
- 공개 파일과 비공개 파일 저장소 분리
- 다운로드 시 권한 확인
- Presigned URL은 짧은 만료 시간 적용

## Webhook 및 외부 연동 보안

외부 서비스에서 들어오는 webhook은 다음 기준을 적용한다.

- webhook signature 검증
- timestamp 검증으로 replay attack 방지
- idempotency key 또는 event id 저장
- 처리 실패 시 재시도 정책 정의
- webhook payload 전체를 신뢰하지 않고 schema validation 적용
- 내부 관리자 작업으로 연결될 경우 별도 권한 검증

## 관리자 페이지 보안

관리자 기능은 일반 사용자 기능보다 엄격하게 관리한다.

- 관리자 role 또는 permission 검증
- 관리자 작업 감사 로그 저장
- 대량 수정, 삭제, 다운로드는 재확인 절차 적용
- 관리자 API endpoint는 일반 사용자 API와 권한 정책 분리
- 운영 데이터 조회 시 개인정보 최소 표시
- 관리자 검색, export 기능에 rate limit 적용

## 로깅 및 개인정보 보호

로그에 남기지 말아야 할 값:

- API Key
- Authorization header
- Cookie
- Access token
- Refresh token
- Password
- 주민등록번호, 여권번호 등 고유식별정보
- 결제 카드 전체 번호
- 민감한 사용자 입력 전문
- Provider raw response 중 민감 정보

기록 권장 항목:

- request id
- user id
- organization id 또는 brand id
- endpoint
- method
- status code
- 처리 시간
- 비용 추정치
- 실패 유형
- client ip
- user agent

개인정보는 목적에 필요한 범위로만 저장하고, 가능하면 마스킹 또는 해시 처리한다.

## Rate Limit 및 Abuse 방어

다음 기능에는 rate limit을 적용한다.

- 로그인
- 회원가입
- 비밀번호 재설정
- 인증번호 발송
- AI 호출
- 파일 업로드
- 검색
- export
- webhook 수신
- 관리자 작업

기준은 IP, 사용자, 조직, 브랜드, API token 단위로 조합해서 적용한다.

봇 공격 가능성이 높은 공개 endpoint에는 CAPTCHA, Turnstile, email verification, throttling을 검토한다.

## Dependency 및 Supply Chain 보안

외부 패키지 사용 시 다음 기준을 적용한다.

- 필요 없는 dependency를 추가하지 않는다.
- 패키지 설치 전 유지보수 상태와 다운로드 수, repository, license를 확인한다.
- lockfile을 커밋한다.
- CI에서 dependency audit을 수행한다.
- postinstall script가 있는 패키지는 주의한다.
- 내부 유틸로 충분한 기능에 과도한 패키지를 추가하지 않는다.

권장 명령:

```bash
npm audit
pnpm audit
```

## CI/CD 보안 검사

### Secret Scan

저장소 전체에 Secret Scan을 수행한다.

```bash
gitleaks detect --source .
```

또는:

```bash
trufflehog filesystem .
```

### 빌드 산출물 검사

정적 배포물에도 Secret Scan을 수행한다.

```bash
npm run build
gitleaks detect --source dist
```

프로젝트에 따라 `.next`, `build`, `out`, `public`, `coverage`, `storybook-static`도 검사한다.

### 검사 대상 패턴 예시

- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `DATABASE_URL`
- `JWT_SECRET`
- `WEBHOOK_SECRET`
- `STRIPE_SECRET_KEY`
- `AIza`
- `sk-`
- `ghp_`
- `xoxb-`
- `VITE_*_KEY`
- `PUBLIC_*_SECRET`
- `NEXT_PUBLIC_*_TOKEN`

### ESLint 제한 규칙 예시

클라이언트 코드에서 민감 SDK import를 제한한다.

```js
export default [
  {
    files: ["src/**/*.{ts,tsx,js,jsx}"],
    ignores: [
      "src/server/**",
      "src/api/**",
      "app/api/**",
      "worker/**",
      "functions/**"
    ],
    rules: {
      "no-restricted-imports": [
        "error",
        {
          paths: [
            "@google/generative-ai",
            "@google/genai",
            "openai",
            "@anthropic-ai/sdk",
            "stripe"
          ]
        }
      ]
    }
  }
];
```

## 개발 체크리스트

기능 구현자는 배포 전 아래 항목을 확인한다.

- [ ] 클라이언트 코드에 Secret이 없다.
- [ ] 공개 환경 변수에 Secret을 넣지 않았다.
- [ ] 비용이 발생하는 외부 API 호출은 서버에서 수행한다.
- [ ] 인증과 권한 검사를 서버에서 수행한다.
- [ ] 사용자 id, 조직 id, role을 클라이언트 값만으로 신뢰하지 않는다.
- [ ] 요청 입력값에 schema validation을 적용했다.
- [ ] 파일 업로드 크기, 타입, 개수를 제한했다.
- [ ] 사용자별 또는 조직별 rate limit을 적용했다.
- [ ] 비용 발생 기능에 quota와 비용 기록을 적용했다.
- [ ] 로그에 Secret이나 민감정보가 남지 않는다.
- [ ] 관리자 기능에 별도 권한과 감사 로그가 있다.
- [ ] 저장소 Secret Scan을 통과했다.
- [ ] 빌드 산출물 Secret Scan을 통과했다.

## 코드 리뷰 체크리스트

리뷰어와 AI 에이전트는 아래 항목을 우선 확인한다.

- [ ] 이 코드가 새로운 외부 API 호출을 추가하는가?
- [ ] 해당 API 호출에 Secret이 필요한가?
- [ ] Secret이 서버 런타임에만 존재하는가?
- [ ] 클라이언트 번들에 SDK 또는 Key가 포함될 가능성이 있는가?
- [ ] 인증과 권한 검사가 DB 조회 또는 외부 API 호출 전에 수행되는가?
- [ ] 다른 사용자 또는 조직의 리소스에 접근할 수 있는 경로가 있는가?
- [ ] 입력값 길이, 타입, 범위 제한이 있는가?
- [ ] rate limit 또는 quota 없이 비용이 발생할 수 있는가?
- [ ] 에러 응답이나 로그에 내부 정보가 노출되는가?
- [ ] 테스트 또는 CI로 보안 규칙이 검증되는가?

## 배포 전 체크리스트

- [ ] 운영 Secret은 개발 Secret과 분리되어 있다.
- [ ] 운영 Secret은 Secret Manager 또는 배포 플랫폼 Secret으로 관리된다.
- [ ] 오래된 Key, 테스트 Key, 임시 Token이 제거되어 있다.
- [ ] Provider 콘솔에서 사용량 한도와 결제 한도를 설정했다.
- [ ] 관리자 계정과 서비스 계정 권한이 최소화되어 있다.
- [ ] 배포 산출물에서 Secret 문자열이 검색되지 않는다.
- [ ] 비정상 사용량 모니터링과 알림이 설정되어 있다.
- [ ] 장애 또는 보안 사고 발생 시 Key 폐기와 재발급 절차가 정리되어 있다.

## 사고 대응 절차

Secret 노출, 무단 호출, 개인정보 유출, 비정상 비용 발생이 의심되면 다음 순서로 대응한다.

1. 의심되는 Key, Token, Credential을 즉시 정지 또는 폐기한다.
2. 관련 외부 Provider 콘솔에서 최근 호출량, 비용, 접근 로그를 확인한다.
3. 서버 로그에서 user id, organization id, brand id, ip, user agent, endpoint를 기준으로 이상 사용을 식별한다.
4. 의심 계정, 조직, 브랜드, API token의 접근을 일시 차단한다.
5. 새 Secret을 발급하고 서버 런타임 Secret으로만 등록한다.
6. 저장소와 빌드 산출물 전체에 Secret Scan을 수행한다.
7. 인증, 권한, rate limit, quota, 로깅 정책을 재점검한다.
8. 사고 원인, 영향 범위, 조치 내역, 재발 방지 항목을 기록한다.
9. 본 문서에 필요한 업데이트 사항을 반영한다.

## 에이전트 작업 지시문

AI 코딩 에이전트에게 작업을 요청할 때는 다음 문구를 함께 제공한다.

```md
보안 기준:
- SECURITY.md를 기준으로 코드를 작성하고 리뷰한다.
- 브라우저 코드에 API Key, Secret, Token을 포함하지 않는다.
- VITE_*, PUBLIC_*, NEXT_PUBLIC_*, REACT_APP_* 환경 변수에는 Secret을 넣지 않는다.
- Secret이 필요한 외부 API 호출은 서버사이드에서만 수행한다.
- 서버는 외부 API 또는 DB 호출 전에 인증, 권한, 입력 검증, rate limit, quota를 검증한다.
- 사용자 id, 조직 id, role, 가격, 모델명, 사용량은 클라이언트 값을 신뢰하지 않는다.
- 비용 발생 기능은 사용자별, 조직별, 브랜드별 사용량과 비용을 기록하고 한도를 적용한다.
- 로그와 에러 응답에 Secret 또는 민감정보를 노출하지 않는다.
- 빌드 산출물에 Secret 패턴이 포함되면 실패하도록 구성한다.
```

## 문서 업데이트 기준

본 문서는 다음 상황에서 업데이트한다.

- 신규 보안 사고 또는 사고 징후가 확인된 경우
- 새로운 외부 API, AI Provider, 결제 Provider, 인증 방식이 도입된 경우
- 법인 공통 개발 템플릿 또는 CI 정책이 변경된 경우
- 개인정보, 보안, 컴플라이언스 기준이 변경된 경우
- 코드 리뷰 중 반복적으로 발견되는 보안 문제가 있는 경우

업데이트 시 문서 상단의 `최종 업데이트` 날짜를 변경하고, 변경된 기준이 기존 프로젝트에 미치는 영향을 함께 검토한다.
