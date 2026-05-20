# 새 프로젝트 셋업 — Next.js 표준 구조

NoA Vibe 원클릭 배포는 ZIP 루트의 단일 `package.json` 기반 빌드/실행을 가정한다. 이 가정에서 벗어나면 빌드 단계에서 실패한다.

## 1. 디렉터리 구조 (최소)

```
my-app/
├── package.json
├── package-lock.json          ← 단일 lockfile (yarn.lock/pnpm-lock.yaml 금지)
├── next.config.ts             ← .ts 또는 .js
├── tsconfig.json
├── .env                       ← 내부망 정책상 ZIP 포함 허용
├── public/
└── src/
    ├── app/                   ← App Router 기준
    │   ├── layout.tsx
    │   ├── page.tsx
    │   └── api/               ← 서버 라우트
    ├── components/
    └── lib/
```

추가 래핑 폴더(`my-project/my-app/...`) 금지. ZIP 루트에서 `package.json`이 1단 깊이에 있어야 한다.

## 2. `package.json` 필수 필드

```json
{
  "name": "my-app",
  "version": "0.1.0",
  "private": true,
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "zip": "node scripts/make-zip.mjs",
    "lint": "next lint",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "next": "...",
    "react": "...",
    "react-dom": "..."
  }
}
```

- `engines.node`로 LTS 버전을 명시해 로컬/배포 환경 차이를 줄인다
- `build`, `start`, `zip`은 필수. 없으면 배포가 실패할 수 있다
- `lint`, `typecheck`는 가능하면 함께 유지 (검증 게이트에서 사용)

## 3. `.gitignore` 권장

```
node_modules
.next
.turbo
.cache
coverage
dist
*.log
```

`.env`는 원칙적으로 `.gitignore`에 추가하지만, NoA Vibe ZIP에는 포함되어도 된다 (내부망 정책).

## 4. 환경변수 스키마

서버에서만 읽는 Secret과 클라이언트에 공개 가능한 값을 분리한다.

```env
# 서버 전용 (Secret)
DATABASE_URL=...
GEMINI_API_KEY=...
JWT_SECRET=...

# 클라이언트 공개 가능 (Secret 금지)
NEXT_PUBLIC_APP_ENV=production
NEXT_PUBLIC_SENTRY_DSN=...
```

코드에서 누락 시 fail-closed로 동작하도록 검증한다.

```ts
// src/lib/env.ts
const required = ["DATABASE_URL", "JWT_SECRET"] as const;
for (const key of required) {
  if (!process.env[key]) {
    throw new Error(`Missing required env: ${key}`);
  }
}
```

## 5. 금지 패턴

- 모노레포 / workspaces / multi-package (turborepo, nx, pnpm workspaces 등)
- 패키지 매니저 혼용 (`package-lock.json`과 `yarn.lock` 동시 존재 등)
- ESM/CJS 무분별 혼합
- `postinstall`, `build`, `start` 단계에서 외부 API 호출 의존
- 네이티브 빌드 도구가 시스템 패키지(apt/yum/brew) 설치를 전제로 함
- 빌드 시점에 외부 API를 호출해 필수 산출물을 만드는 패턴

## 6. ESLint 제한 규칙 (AI Provider SDK 브라우저 격리)

브라우저 코드에서 AI Provider SDK 직접 import를 차단한다. App Router는 `src/app/` 기준이므로 서버 라우트(`src/app/api/**`)와 서버 전용 모듈(`src/server/**`)은 ignores에 포함해야 한다. 안 그러면 서버 라우트에서도 import가 막혀 정상 동작 불가.

```js
// eslint.config.js
export default [
  {
    files: ["src/**/*.{ts,tsx,js,jsx}"],
    ignores: [
      "src/app/api/**",       // ← Next.js App Router 서버 라우트
      "src/server/**",        // ← 서버 전용 유틸
      "src/lib/server/**",
      "worker/**",
      "functions/**",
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
            "stripe",
          ],
        },
      ],
    },
  },
];
```

> 원본 `security.md`의 ESLint 예시는 `app/api/**`만 ignores에 두지만, 본 스킬의 표준 구조(`src/app`)에서는 **반드시 `src/app/api/**`로 명시**해야 한다.

## 7. 사용자가 다른 스택을 요구할 때

`one-click-deploy-guardrails.md` 섹션 2 N-005, 섹션 6 D-002, 부록 A 참조. 미지원 사실을 먼저 고지하고 Next.js 대안을 제시한다.
