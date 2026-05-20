# 보안 Hard Rules — 카테고리별 상세

본 문서는 `SKILL.md`의 "보안 Hard Rules" 섹션을 카테고리별로 상세화한 reference다. 코드 생성·리뷰 시 해당 카테고리만 발췌해 적용한다.

원본 보안 기준은 `security.md`. 본 문서는 NoA Vibe 컨텍스트에 맞춰 핵심 규칙을 추려 정리한 것이며, 충돌 시 원본이 우선한다.

---

## A. Secret 격리

### 금지

- 클라이언트 코드(브라우저, 모바일 앱 번들, 정적 파일)에 다음을 포함하지 않는다.
  - AI Provider API Key (Gemini/OpenAI/Anthropic 등)
  - Cloud Provider Access Key
  - Supabase Service Role Key, Database URL
  - OAuth Client Secret, JWT Signing Secret, Webhook Signing Secret
  - Payment Secret Key, SMTP Password
  - Private Key, 관리자 Token, 장기 유효 PAT
- `VITE_*`, `PUBLIC_*`, `NEXT_PUBLIC_*`, `REACT_APP_*` 환경변수에 Secret 금지

### 금지 예시

```env
VITE_GEMINI_API_KEY=...                       # ❌
NEXT_PUBLIC_OPENAI_API_KEY=...                # ❌
PUBLIC_SUPABASE_SERVICE_ROLE_KEY=...          # ❌
```

```ts
const apiKey = import.meta.env.VITE_GEMINI_API_KEY;                    // ❌
const role = process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY;        // ❌
```

### 허용 예시 (서버 라우트)

```ts
// src/app/api/ai/generate/route.ts
const apiKey = process.env.GEMINI_API_KEY;  // ✅ 서버 런타임만
```

```env
# 공개 가능 (Secret 아님)
NEXT_PUBLIC_APP_ENV=production                # ✅
NEXT_PUBLIC_SUPABASE_URL=https://...          # ✅ (단, RLS 정책 필수)
NEXT_PUBLIC_SENTRY_DSN=...                    # ✅
```

### 운영 기준

- Secret은 NoA Vibe Env UI 또는 Secret Manager에 등록. `.env` ZIP 포함은 **NoA Vibe 내부망 한정**
- 개발·스테이징·운영 Secret 분리
- 퇴사·외주 종료·사고 의심 시 즉시 rotate
- 빌드 산출물에 Secret Scan 통과 필수 (`gitleaks detect --source dist`)

---

## B. 인증·세션

### 필수 적용

- **세션 쿠키**: `HttpOnly` + `Secure` + `SameSite=Lax|Strict`
- **JWT**: 짧은 만료(예: 15분), 서명 서버 검증, `iss`/`aud` 검증
- **Refresh token**: HttpOnly 쿠키 또는 서버 측 저장. JS에서 접근 불가
- **OAuth**: `redirect_uri` 화이트리스트, `state`, `nonce` 검증 필수
- **로그아웃**: 세션·refresh token 무효화 (서버 측 폐기 목록 또는 만료)
- **비밀번호**: 저장 필요 시 강한 단방향 해시 (argon2id 권장, bcrypt 차선)

### 금지 패턴

- localStorage / sessionStorage에 장기 유효 access token 저장
- 클라이언트 `role`·`is_admin` 값을 신뢰해서 관리자 기능 허용
- 만료 없는 JWT
- 디버그용 우회 로그인 계정을 운영에 배포
- 사용자 id를 요청 body에서 받아 그대로 권한 판단

### Next.js App Router 예시

```ts
// src/app/api/login/route.ts
import { cookies } from "next/headers";

const sessionCookie = await encryptSession(userId, orgId);
cookies().set("session", sessionCookie, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  maxAge: 60 * 15,  // 15분
  path: "/",
});
```

```ts
// src/middleware.ts 또는 layout에서 세션 검증
import { cookies } from "next/headers";

const session = cookies().get("session")?.value;
if (!session) return NextResponse.redirect("/login");
const decoded = await verifySession(session);  // 서버 검증
```

---

## C. 권한 (IDOR 방어)

### 필수 적용

- 데이터 조회·수정·삭제 시 **소유자/조직 범위**를 쿼리 조건에 포함
- 관리자 API는 별도 role/permission 검증 + 감사 로그
- 대량 다운로드·export·삭제는 추가 권한 + rate limit
- Supabase 사용 시 **RLS 활성화** + 정책 테스트
- service role key는 서버에서만

### 위험 예시

```ts
// ❌ 누구나 다른 사람 주문 조회 가능
const order = await db.order.findUnique({
  where: { id: params.orderId },
});
```

### 안전 예시

```ts
// ✅ 조직 범위 제한
const order = await db.order.findFirst({
  where: {
    id: params.orderId,
    organizationId: user.organizationId,
  },
});
if (!order) return NextResponse.json({ error: "not_found" }, { status: 404 });
```

### Supabase RLS 예시

```sql
-- 본인 조직 데이터만 조회
CREATE POLICY "org_isolation" ON orders
  FOR SELECT
  USING (organization_id = auth.jwt() ->> 'org_id');
```

---

## D. 입력 검증·Injection·SSRF

### 입력 검증 대상

모든 외부 입력에 schema validation (zod / yup / valibot 권장):

- request body, query, path param, header, cookie
- file metadata (filename, size, mime)
- webhook payload
- AI prompt
- redirect URL
- sort, filter, page, limit 값

### SQL Injection

- ORM 또는 parameterized query 사용. 문자열 연결 금지
- 동적 정렬 컬럼은 allowlist

```ts
// ❌
const rows = await db.query(`SELECT * FROM orders WHERE org = '${orgId}'`);

// ✅
const rows = await db.query("SELECT * FROM orders WHERE org = $1", [orgId]);
```

### XSS

- 사용자 입력을 HTML로 직접 렌더링 금지
- Markdown 렌더링 시 HTML 허용 명시적 제한 (DOMPurify · rehype-sanitize)
- CSP 헤더 적용 검토 (`Content-Security-Policy: default-src 'self'`)

### Command Injection

- 사용자 입력을 shell 명령에 직접 연결 금지
- shell 실행 필요 시 인자 배열 기반 API 사용

```ts
// ❌
exec(`convert ${userFilename}.jpg out.png`);

// ✅
execFile("convert", [userFilename + ".jpg", "out.png"]);
```

### SSRF

- 사용자가 입력한 URL을 서버에서 직접 fetch 금지
- 외부 URL 호출 필요 시 도메인 allowlist
- **차단 대상**: `localhost`, `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.169.254` (cloud metadata endpoint)

```ts
// 예시
const ALLOWED_HOSTS = ["api.partner-a.com", "api.partner-b.com"];
const url = new URL(userUrl);
if (!ALLOWED_HOSTS.includes(url.host)) throw new Error("host not allowed");
```

---

## E. AI API 비용·남용 방어

AI Provider SDK는 **브라우저에서 직접 호출 금지**. 반드시 서버 라우트(`src/app/api/ai/**`)를 거친다.

### 금지

```ts
// ❌ 브라우저 컴포넌트에서
"use client";
import { GoogleGenerativeAI } from "@google/generative-ai";
```

### 허용

```ts
// ✅ src/app/api/ai/generate/route.ts (서버 라우트)
import { GoogleGenerativeAI } from "@google/generative-ai";

export async function POST(req: Request) {
  // 아래 모든 가드 통과 후에만 Provider 호출
}
```

```ts
// ✅ 클라이언트는 서버 라우트만 호출
"use client";
await fetch("/api/ai/generate", { method: "POST", body: ... });
```

### Provider 호출 전 검증 (모두 필수)

1. **세션·인증** 확인
2. **조직/브랜드 권한** 확인
3. 요청 schema validation (`zod`)
4. **prompt 길이 제한** (예: max 8000 chars)
5. **첨부 파일 크기·타입 제한**
6. **모델 allowlist** — 고비용 모델(gpt-4o, claude-opus 등)은 별도 권한
7. **요청당 max output token 제한** (예: max 2000)
8. **사용자별·조직별·브랜드별 일일 호출 한도** (예: 사용자 50회/일)
9. **일일 비용 한도** (예: 사용자 $5/일, 조직 $100/일)
10. 한도 초과 시 Provider 호출 전 차단

### 호출 이력 저장 (필수)

```ts
// 호출 후 즉시 기록
await db.aiCallLog.create({
  data: {
    userId, orgId, model, inputTokens, outputTokens,
    estimatedCost, requestPath, status, durationMs,
    timestamp: new Date(),
  },
});
```

### 비용 모니터링

- Provider 콘솔에서 **월간 지출 한도** 설정
- 비정상 사용량 알림 (Slack · email)
- 관리자 대시보드에서 사용자/조직별 사용량 가시화

---

## F. 파일 업로드·Webhook·관리자

### 파일 업로드

- **크기·개수 제한** (예: 단일 5MB, 동시 10개)
- **확장자 allowlist** (예: `.jpg`, `.png`, `.pdf`만)
- **MIME type 확인** (확장자와 일치 여부)
- **실행 가능 확장자 차단** (`.exe`, `.sh`, `.bat`, `.js`, `.php`)
- 서버에서 **파일명 재생성** (UUID 기반)
- 저장 경로 고정, path traversal 차단
- 공개 파일과 비공개 파일 저장소 분리
- 다운로드 시 권한 확인
- Presigned URL은 짧은 만료 (예: 5분)

### Webhook 수신

```ts
// ✅ signature 검증 예시
const signature = req.headers.get("x-webhook-signature");
const expected = createHmac("sha256", WEBHOOK_SECRET)
  .update(rawBody)
  .digest("hex");
if (signature !== expected) return new Response("invalid", { status: 401 });

// ✅ timestamp 검증 (replay 방지)
const ts = req.headers.get("x-timestamp");
if (Math.abs(Date.now() - Number(ts) * 1000) > 5 * 60 * 1000) {
  return new Response("expired", { status: 401 });
}

// ✅ idempotency
const eventId = req.headers.get("x-event-id");
const seen = await db.webhookEvent.findUnique({ where: { eventId } });
if (seen) return new Response("ok", { status: 200 });
```

### 관리자 페이지

- 별도 role/permission 검증 (`role === "admin"` 등)
- 관리자 작업 감사 로그 (`who, what, when, before/after`)
- 대량 수정·삭제·다운로드는 재확인 절차
- 일반 API와 endpoint 분리 (`/api/admin/**`)
- 관리자 검색·export에 rate limit

---

## G. Rate Limit · Abuse 방어

### 적용 대상

- 로그인, 회원가입, 비밀번호 재설정, 인증번호 발송
- AI 호출, 파일 업로드, 검색, export
- Webhook 수신, 관리자 작업

### 기준 단위 조합

- IP, 사용자 ID, 조직 ID, 브랜드 ID, API token
- 기간: 분당 / 시간당 / 일당

### 봇 공격 가능성 높은 공개 endpoint

- CAPTCHA / Turnstile
- email verification
- progressive throttling

---

## H. Dependency · Supply Chain

### 추가 시 확인

- 유지보수 상태 (마지막 커밋, 다운로드 수)
- repository, license
- `postinstall` script 유무 (있으면 주의)

### CI 필수

```bash
npm audit                       # vulnerability scan
npm audit --audit-level=high    # HIGH 이상만 노출
```

- HIGH/CRITICAL 발견 시 사용자에게 사유 보고
- lockfile 커밋 필수 (`package-lock.json`)

---

## I. 로깅·개인정보

### 로그 금지 항목

- API Key, Authorization header, Cookie
- Access token, Refresh token, Password
- 주민등록번호, 여권번호, 결제 카드 전체 번호
- 민감한 사용자 입력 전문
- Provider raw response 중 민감 정보

### 로그 권장 항목

- request id, user id, organization id, brand id
- endpoint, method, status code, 처리 시간
- 비용 추정치, 실패 유형
- client IP, user agent

개인정보는 목적에 필요한 범위로만 저장. 가능하면 마스킹·해시 처리.

---

## 카테고리 빠른 점검표 (자가검토용)

이 표를 코드 생성 후 자가검토 보고의 보조 도구로 사용한다.

| 작업 | 적용 카테고리 |
| --- | --- |
| 로그인·세션 생성 | B, G |
| 비밀번호 재설정 | B, D, G |
| 데이터 조회 API | C, D |
| 데이터 수정·삭제 API | C, D, F(관리자) |
| AI 호출 API | A, B, C, D, E, G, I |
| 결제 처리 | A, B, C, D, F(webhook), I |
| 파일 업로드 | C, D, F, G |
| 외부 URL 요청 | A, D(SSRF), G |
| 관리자 대시보드 | B, C, F, G, I |
| Webhook 수신 | D, F, G |

원본 보안 문서 전체 기준은 `security.md` 참조.
