# ZIP 패키징 규칙

원클릭 배포 오류의 가장 큰 비중은 ZIP 업로드 실패 또는 잘못된 압축 구조에서 발생한다. 본 문서는 그 원인을 사전에 차단하기 위한 강제 규약이다.

## 1. 포함 대상

```
my-app.zip
├── package.json               ← ZIP 루트에 위치 (필수)
├── package-lock.json
├── next.config.ts
├── tsconfig.json
├── .env                       ← NoA Vibe 내부망 ZIP 한정 포함 허용 (저장소·외부 배포는 절대 금지)
├── public/
├── src/
└── (기타 빌드 필요 파일)
```

빌드에 필요한 모든 정적 자산, 설정 파일은 포함한다.

## 2. 반드시 제외할 대상

| 항목 | 이유 |
| --- | --- |
| `node_modules/` | 배포 서버가 `npm ci`로 직접 설치. 크기 폭증과 OS/아키텍처 비호환 위험 |
| `.next/` | 배포 서버가 직접 `next build` 수행 |
| `.turbo/`, `.cache/` | 로컬 캐시 — 배포에 불필요 |
| `.git/`, `.github/` | 저장소 메타데이터, CI 설정 — 배포 산출물 아님 |
| `coverage/`, `dist/` | 로컬 테스트/빌드 산출물 |
| 1MB 초과 임시 파일·로그·덤프 | 배포 ZIP에 들어갈 이유 없음 |
| `*.log`, `*.tmp` | 동일 |

## 3. 구조 규칙

- **ZIP 루트 = `package.json` 위치**. 추가 래핑 폴더(`my-project/my-app/...`)로 한 번 더 감싸지 않는다
- 심볼릭 링크 / 하드링크 포함 금지
- 파일명에 OS 의존 특수문자 금지: `?`, `*`, `:`, 한글 외 비ASCII 제어문자
- ZIP 안에서도 경로 구분자는 `/` (Windows 백슬래시 금지)

## 3.5. `.env` ZIP 포함 정책 (중요한 경계)

NoA Vibe 원클릭 배포 ZIP에서만 `.env` / `.env.local` 포함이 허용된다. 그 이유는 NoA Vibe 플랫폼이 ZIP을 내부망 S3에 저장하고 외부에 노출하지 않는 통제가 적용되어 있기 때문.

다음 경우에는 **절대 포함 금지**:

- Git 저장소 커밋 (`.gitignore`에 `.env` 명시 필수)
- 외부 배포 플랫폼 ZIP/패키지 (Vercel, Netlify, Cloudflare, AWS, Render 등)
- 공개 공유, 메신저 첨부, 클라우드 드라이브 업로드
- 빌드 산출물(`dist`, `out`, `build`) — 이쪽에 `.env`가 들어가면 안 됨

가능하면 `.env` 자체를 ZIP에 넣지 않고 **NoA Vibe 플랫폼 Env UI에 직접 등록**하는 것을 권장한다. ZIP 포함은 운영 편의를 위한 예외이며, 표준 경로는 Secret Manager / Env UI 등록이다.

## 4. 사이즈 가드

압축 후 ZIP 사이즈가 비정상적으로 크면(예: 100MB 초과) 원인 진단 후에만 진행을 권고한다.

가장 흔한 원인:
1. `node_modules` 미제외
2. `.next` 미제외
3. 큰 미디어 파일이 `public/`에 다수 포함
4. `.git/` 미제외

## 5. `zip` 스크립트 예시

`package.json`의 `zip` 스크립트는 위 규칙을 자동으로 강제해야 한다. 두 가지 방식 중 선택.

### 방식 A — Node 스크립트 (권장)

`scripts/make-zip.mjs`:

```js
import { create } from "archiver";
import { createWriteStream, existsSync } from "node:fs";
import { resolve } from "node:path";

const EXCLUDE = [
  "node_modules/**",
  ".next/**",
  ".turbo/**",
  ".cache/**",
  ".git/**",
  ".github/**",
  "coverage/**",
  "dist/**",
  "*.log",
  "*.tmp",
];

const outputPath = resolve("dist", `${process.env.npm_package_name}.zip`);
const output = createWriteStream(outputPath);
const archive = create("zip", { zlib: { level: 9 } });

archive.pipe(output);
archive.glob("**/*", {
  ignore: EXCLUDE,
  dot: true, // .env 등 포함
});

output.on("close", () => {
  console.log(`ZIP: ${outputPath} (${archive.pointer()} bytes)`);
});

await archive.finalize();
```

`package.json`:

```json
{
  "scripts": {
    "zip": "node scripts/make-zip.mjs"
  },
  "devDependencies": {
    "archiver": "..."
  }
}
```

### 방식 B — 셸 명령 (단순)

```json
{
  "scripts": {
    "zip": "zip -r dist/app.zip . -x 'node_modules/*' '.next/*' '.turbo/*' '.cache/*' '.git/*' '.github/*' 'coverage/*' 'dist/*' '*.log'"
  }
}
```

macOS/Linux 기본 `zip` 명령에 의존. Windows에서는 동작하지 않으니 크로스 플랫폼 필요 시 방식 A 권장.

## 6. 빌드 산출물 Secret Scan

ZIP 생성 직후 Secret 노출 검사를 권장한다.

```bash
npm run build
gitleaks detect --source .
gitleaks detect --source dist
```

또는 `trufflehog filesystem .`.

## 7. 자가 검증 체크리스트

ZIP 생성 후 다음을 확인하고 보고한다.

- [ ] ZIP 루트 1단 깊이에 `package.json`이 있다 (`unzip -l app.zip | head`로 확인)
- [ ] `node_modules/`, `.next/`, `.git/`이 포함되지 않았다
- [ ] 사이즈가 정상 범위(보통 1~20MB)
- [ ] 심볼릭 링크가 포함되지 않았다
- [ ] 파일명에 비정상 특수문자가 없다
- [ ] Secret Scan을 통과했다

검증 명령 예시:

```bash
unzip -l dist/app.zip | grep -E '(node_modules|\.next|\.git)' && echo "FAIL: 제외 대상 포함" || echo "OK"
unzip -l dist/app.zip | head -5
```
