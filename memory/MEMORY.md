# MEMORY.md — durable 큐레이션

> OpenClaw 2-레이어 모델의 **durable** 층. 매 세션 자동 로드된다.
> 사용자가 명시적으로 "기억해둬"·"앞으로는"·"매번"이라고 한 규칙, 또는 두 세션 이상 반복 확인된 의사결정만 여기에 남긴다.
> 시간이 지나도 유효한 사실만 적는다. 1회성 작업 메모는 `memory/log/YYYY-MM-DD.md`로.

---

## 사용 규칙

- 진입: 매 세션 시작 시 `AGENTS.md`의 `@import`로 자동 로드된다
- 갱신: 사용자 확인 후에만 추가/수정. 추측으로 늘리지 않는다
- 줄 수: 200줄을 넘기면 도메인별로 쪼개거나 `memory/domain/*.md`로 이동한다
- 출처: 각 항목 끝에 `(YYYY-MM-DD, 출처 또는 화자)` 표기

---

## 1. 운영 환경

- DB 계정: `.env`의 `DB_USER` 값을 사용한다 (수강생 본인 read-only 계정 · FPW/ODS)
- DW 최신일: `20260519` 기준 (data-inventory.md 확인일 2026-05-20)
- 강의 대상: 이랜드 패션 사업부 비개발자 — 응답은 한국어·정중체·구체 팩트

## 2. 합의된 도메인 결정

- 한국어 벤더명 조인 조건은 `langu = '3'` 고정 (DW 초안의 `'K'`는 매칭 0건 — 2026-05-20 data-inventory 실측)
- 재고 현재값은 `20240315`부터 누적 SUM. 단일 calday는 델타 (2026-05-20 data-inventory 실측)
- `ods.fpw_tplant_test` 사용 금지 — 문서에 없는 테스트 테이블

## 3. 진행 중인 작업

(세션 종료 시 정리. 비어 있어야 정상)

---

## 4. 관련 메모리

- 에이전트 정체성·태도: [SOUL.md](./SOUL.md)
- 사용자 프로필: [USER.md](./USER.md)
- 브랜드별 운영 컨텍스트: [domain/brands.md](./domain/brands.md)
- 도메인 용어: [domain/glossary.md](./domain/glossary.md)
- KPI 산식: [domain/kpi-definitions.md](./domain/kpi-definitions.md)
