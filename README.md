# NoA Vibe Guide

NoA Vibe에서 DaaS 데이터를 조회·집계하고, 그 결과를 배포 가능한 Next.js 앱이나 대시보드로 만드는 작업을 위한 AI 에이전트 가이드 번들입니다.

이 저장소는 실행용 애플리케이션이 아니라 **규칙·참조 문서 모음**입니다. 사람은 이 README로 전체 구조를 파악하고, AI 에이전트는 `AGENTS.md` 또는 `CLAUDE.md`를 진입점으로 삼아 필요한 참조 문서를 확인합니다.

## 빠른 시작

| 상황                           | 먼저 볼 파일                                                    |
| ------------------------------ | --------------------------------------------------------------- |
| 전체 구조 파악                 | `README.md`                                                     |
| AI 에이전트 작업 규칙          | `AGENTS.md`                                                     |
| Claude Code 진입점             | `CLAUDE.md`                                                     |
| 현업 사용자의 DaaS 요청 예시   | `.agents/skills/eland-daas-rules/references/daas-user-guide.md` |
| SQL·VIBE 집계·Python 배치 규칙 | `.agents/skills/eland-daas-rules/SKILL.md`                      |
| NoA Vibe 배포·보안 규칙        | `.agents/skills/noa-vibe-deploy-guard/SKILL.md`                 |

## 저장소 구조

```text
.
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── skills-lock.json
├── .agents/
│   └── skills/
│       ├── eland-daas-rules/
│       ├── noa-vibe-deploy-guard/
│       ├── find-skills/
│       └── skill-creator/
├── .claude/
│   └── skills/               # .agents/skills/* 를 가리키는 상대경로 심볼릭 링크
│       ├── eland-daas-rules -> ../../.agents/skills/eland-daas-rules
│       ├── noa-vibe-deploy-guard -> ../../.agents/skills/noa-vibe-deploy-guard
│       ├── find-skills -> ../../.agents/skills/find-skills
│       └── skill-creator -> ../../.agents/skills/skill-creator
├── memory/
│   ├── MEMORY.md           # durable 큐레이션 (OpenClaw)
│   ├── SOUL.md             # 에이전트 정체성·태도·외부 행동 가드
│   ├── USER.md             # 사용자 프로필 (Hermes)
│   ├── domain/             # 도메인 고정 지식 (Karpathy LLM Wiki)
│   │   ├── brands.md
│   │   ├── glossary.md
│   │   └── kpi-definitions.md
│   └── log/                # 일일 working memory (자동 import 안 함)
```

## 루트 파일

| 파일               | 대상                                  | 역할                                       |
| ------------------ | ------------------------------------- | ------------------------------------------ |
| `README.md`        | 사람                                  | 저장소 목적, 문서 관계, 우선순위 안내      |
| `AGENTS.md`        | Codex, Claude Code, Windsurf, Kiro 등 | 공통 에이전트 작업 규칙                    |
| `CLAUDE.md`        | Claude Code                           | `@AGENTS.md`로 위임하는 Claude Code 진입점 |
| `skills-lock.json` | 사람, 도구                            | 설치된 스킬의 출처와 로컬/외부 구분 기록   |

`AGENTS.md`와 `CLAUDE.md`는 사용자 매뉴얼이 아니라 에이전트가 작업 전에 자동으로 읽는 운영 규칙입니다. 정체성·태도 같은 지속 메모리는 `memory/SOUL.md`에 둡니다. 실제 세부 규칙은 각 가이드 디렉터리의 `SKILL.md`와 `references/` 문서에 있습니다.

## 주요 가이드

### `noa-vibe-deploy-guard`

NoA Vibe 원클릭 배포, ZIP 패키징, 인증·권한·세션, Secret/API Key, 외부 SaaS·AI API 호출, 결제, 파일 업로드, 관리자 기능, Next.js 앱 셋업 규칙을 담고 있습니다.

핵심 원칙:

- Secret은 서버에서만 다루고 브라우저 번들에 노출하지 않습니다.
- AI Provider, 결제, 관리자 API 호출은 서버 라우트에서 처리합니다.
- ZIP 배포 시 `node_modules/`, `.next/`, `.git/`, 캐시·빌드 산출물을 제외합니다.
- `lint`, `typecheck`, `build`, 환경변수, secret scan 등 배포 전 검증 게이트를 통과해야 합니다.
- NoA Vibe 기본 스택은 Next.js App Router, TypeScript, Node.js LTS, npm, 단일 패키지입니다.

주요 참조:

| 문서                                                                             | 역할                            |
| -------------------------------------------------------------------------------- | ------------------------------- |
| `.agents/skills/noa-vibe-deploy-guard/references/security.md`                    | 보안 개발 기준 원문             |
| `.agents/skills/noa-vibe-deploy-guard/references/one-click-deploy-guardrails.md` | 원클릭 배포 가드레일 원문       |
| `.agents/skills/noa-vibe-deploy-guard/references/guidelines-summary.md`          | 사람용 핵심 요약                |
| `.agents/skills/noa-vibe-deploy-guard/references/project-setup.md`               | Next.js 프로젝트 셋업           |
| `.agents/skills/noa-vibe-deploy-guard/references/zip-packaging.md`               | ZIP 패키징 규칙과 검증 스크립트 |
| `.agents/skills/noa-vibe-deploy-guard/references/security-rules.md`              | 보안 hard rules 상세 적용       |

### 메모리 (`memory/`)

에이전트가 매 세션 자동 로드하는 운영 지식·도메인 지식 모음. 스킬에 들어가는 강제 규약(코드 규칙·체크리스트)과는 역할이 다르고, **사람·브랜드·용어·KPI 산식** 같은 비코드 컨텍스트를 담는다.

| 파일                               | 역할                                              |
| ---------------------------------- | ------------------------------------------------- |
| `memory/MEMORY.md`                 | 사용자가 명시한 합의·결정의 durable 큐레이션      |
| `memory/SOUL.md`                   | 에이전트 정체성·태도·외부 행동 가드               |
| `memory/USER.md`                   | 수강생·운영자 본인 프로필 (직무·담당 브랜드·선호) |
| `memory/domain/brands.md`          | 7개 브랜드 비즈니스 컨텍스트, 시즌 코드 매핑      |
| `memory/domain/glossary.md`        | 패션 유통·DW 용어집 (단품·SKU·델타·VIBE 등)       |
| `memory/domain/kpi-definitions.md` | 매출·재고·판매율 등 자주 쓰는 KPI 산식            |
| `memory/log/YYYY-MM-DD.md`         | 일일 working memory (자동 import 안 함)           |

설계는 OpenClaw 2-레이어(durable + working) + Hermes 카테고리(memory/user) + Karpathy LLM Wiki(도메인 카테고리) 결합. 스키마·테이블 정의는 메모리에 중복하지 않고 `eland-daas-rules/references/daas-tables-schema.yaml`이 원본이다.

### `eland-daas-rules`

이랜드 패션 DW(PostgreSQL `FPW` / `ODS` / `VIBE`)에서 SQL 조회, Materialized View, SQL Procedure, Python 배치, 데이터 기반 API·대시보드를 만들 때 필요한 규칙을 담고 있습니다.

핵심 원칙:

- SQL로 가능한 집계는 Python 배치보다 Materialized View 또는 SQL Procedure를 우선합니다.
- `/bic/` 컬럼은 소문자 그대로 쌍따옴표로 감쌉니다.
- `calday`는 `VARCHAR(8)`이므로 필터에는 문자열 `BETWEEN`을 사용합니다.
- 실제 데이터 시작일은 `20240315`입니다.
- 재고 컬럼은 일별 현재고가 아니라 델타값이므로 현재 재고는 시작일부터 누적 SUM으로 계산합니다.
- 마스터 조인 시 `fpw_tmaterial` 중복, `fpw_tvendor.langu = '3'`, 활성 매장 필터를 반드시 고려합니다.

주요 참조:

| 문서                                                                 | 역할                                         |
| -------------------------------------------------------------------- | -------------------------------------------- |
| `.agents/skills/eland-daas-rules/references/daas-guide.md`           | SQL·VIBE 적재·Python 배치 생성 규칙과 템플릿 |
| `.agents/skills/eland-daas-rules/references/daas-tables-schema.yaml` | 테이블·컬럼 스키마 메타데이터                |
| `.agents/skills/eland-daas-rules/references/data-inventory.md`       | 실제 DB 확인 결과와 데이터 품질 메모         |
| `.agents/skills/eland-daas-rules/references/daas-user-guide.md`      | 현업 사용자 요청 예시와 사용법               |

## 우선순위

문서나 규칙이 서로 충돌하면 아래 순서로 판단합니다.

1. 보안 규칙: `security.md`, `security-rules.md`
2. NoA Vibe 배포 규칙: `one-click-deploy-guardrails.md`, `zip-packaging.md`, `project-setup.md`
3. 실제 DB 확인 결과: `data-inventory.md`
4. DaaS 코드 생성 규칙: `daas-guide.md`
5. 테이블 스키마 정의: `daas-tables-schema.yaml`
6. 사용자 요청 예시와 요약 문서: `daas-user-guide.md`, `guidelines-summary.md`

특히 실제 데이터와 초안 문서가 다르면 `data-inventory.md`를 우선합니다. 예를 들어 한국어 벤더명 조인은 `langu = '3'`을 사용하고, 실제 데이터 시작일은 `20240315`입니다.

## 작업 흐름

1. 사람이 요청을 작성할 때는 `daas-user-guide.md`의 예시처럼 원하는 산출물을 자연어로 설명합니다.
2. AI 에이전트는 요청 범위에 맞는 가이드와 참조 문서를 확인합니다.
3. DaaS 작업이면 `eland-daas-rules`의 스키마·인벤토리·SQL 규칙을 확인합니다.
4. 배포 가능한 앱, 인증, Secret, 외부 API, 관리자 기능이 포함되면 `noa-vibe-deploy-guard`의 보안·배포 규칙을 추가로 확인합니다.
5. 코드 생성 후에는 관련 가이드가 정의한 자가검토 포맷으로 검증 결과를 보고합니다.

## 관리 메모

- 프로젝트 전용 가이드 디렉터리는 `.agents/skills/<name>/` 아래에 둡니다.
- `.claude/skills/`에는 `.agents/skills/*`를 가리키는 심볼릭 링크만 둡니다. 세션 로그, 프롬프트 기록, 임시 파일을 넣지 않습니다.
- 외부에서 가져온 항목은 `skills-lock.json`의 `computedHash`로 동기화 상태를 추적합니다.
- 로컬 자체 작성 항목은 `sourceType: "local"`로 기록합니다.
- 핵심 NoA Vibe/DaaS 규칙의 원천은 `.agents/skills/**/references/`입니다.
