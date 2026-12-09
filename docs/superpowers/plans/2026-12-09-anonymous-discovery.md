# Публічні discovery-документи для FBReader — план реалізації

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Пошук Searchfloor не зникає після перезапуску FBReader: quiet catalogue reload без credentials отримує `/opds` (з direct search template) і `opensearch.xml`.

**Architecture:** У `src/api/app.ts` зареєструвати fixed GET handlers `/opds` і `/opds/searchfloor/opensearch.xml` перед Basic middleware, як наявний icon route. Рендерери не змінюються. Решта `/opds/*` лишається під `privateAuth`. Оновити operator-скрипти, які очікують анонімний 401 саме на цих двох шляхах.

**Tech Stack:** Node24, TypeScript, Hono, Vitest; Python unittest для operator-скриптів; без нових залежностей.

**Spec:** spec.md 0.8.4 OPDS-001 та AUTH-001 (погоджено власником після b2ba3d4, 2026-12-09); також OPDS-008, AUTH-003, OPS-001, DEPLOY-001, ACCEPT-001. Evidence: docs/search-direct-link-acceptance.md.

## Global Constraints

- Публічні лише exact `GET/HEAD /opds` і `GET/HEAD /opds/searchfloor/opensearch.xml`. `/opds/`, `/opds/searchfloor`, `/opds/other/opensearch.xml`, feeds, search, cards, covers, download — без змін (Basic або AUTH-003 grant).
- Вміст і headers (`Content-Type`, `Cache-Control: private, no-store`) однакові без credentials, з невірним і з вірним Basic. Без Catalog/cache/source викликів.
- Deployer readiness probe (`scripts/run-deploy.mjs`) робить authenticated `/opds` — лишається валідним, не змінюється (встановлений deployer не оновлюється артефактом).
- Access log labels `root`/`opensearch` не змінюються.
- Робоча копія `/home/ysi/opds/production-rollout`, гілка `codex/anonymous-search-discovery` (містить неперенесений PR15 acceptance commit; PR15 закривається як superseded).

## Review Focus

1. Жоден інший шлях не став публічним (trailing slash, інші source names, HEAD, query string).
2. Невірний Basic не дає 401 на публічних і не дає доступу до приватних.
3. Operator-скрипти: `check_revoked` у change-opds-credentials.py і anonymous-401 список у verify-existing-prototype.py перевіряють приватний шлях, а не публічний root.
4. Discovery не робить source I/O.

## Task 1: Public discovery routes

**Files:** Modify src/api/app.ts, tests/search-discovery-api.test.ts, tests/auth.test.ts (за потреби), scripts/change-opds-credentials.py, scripts/verify-existing-prototype.py, відповідні Python tests.

- [x] BASE=`git rev-parse HEAD`; `npm ci`.
- [x] RED API тест: `/opds` і `/opds/searchfloor/opensearch.xml` без auth, з невірним Basic і з вірним Basic → 200, однакове body; HEAD → 200 без body; Catalog.page/book не викликались. Перший `rel="search"` у анонімному root — direct template; підставлений URL без auth → 401 з `WWW-Authenticate: Basic`.
- [x] RED негативний тест: без auth 401 на `/opds/searchfloor`, `/opds/searchfloor/completed`, `/opds/searchfloor/search?q=x`, `/opds/other/opensearch.xml`, book card/cover/download; signed grant не відкриває feeds. Оновити наявний тест, що очікує 401 на `/opds` та `opensearch.xml`.
- [x] Python RED: тести operator-скриптів очікують revocation-перевірку і anonymous-401 список на `/opds/searchfloor` (не на `/opds`/`opensearch.xml`); public root/OpenSearch перевіряються як 200 feed/opensearch.
- [x] Реалізація: перенести `/opds` і fixed `/opds/searchfloor/opensearch.xml` handlers над `privateAuth`; не змінювати renderers. Оновити два скрипти.
- [x] GREEN: typecheck, `npm test`, `python3 -m unittest discover -s tests -p '*_test.py'`, `git diff --check`; записати counts. Commit `fix: serve OPDS discovery documents without Basic auth`.

## Task 2: Review, release та phone acceptance

**Files:** spec.md status, docs/backlog.md, docs/search-direct-link-acceptance.md.

- [ ] Незалежне review; findings з регресіями.
- [ ] PR (закрити PR15 як superseded), exact-head CI, merge з дозволу власника, timer rollout, health SHA.
- [ ] Публічна перевірка без credentials: `/opds` і `opensearch.xml` 200, `/opds/searchfloor`, search, download 401.
- [ ] Власник: редагує каталог один раз, шукає, повністю перезапускає FBReader, знову шукає, відкриває наступну сторінку. PASS: access log після restart має root 200 без 401 перед ним, потім `search` 200, і наступна сторінка `search` 200.

## Self-review

OPDS-001/AUTH-001 0.8.4 → Task1 API/negative tests; operator compatibility → Task1 Python; OPS-001 labels незмінні; phone/restart → Task2. Deployer не змінюється, бо його probe автентифікований.

## Task 1 execution record (2026-12-09)

BASE b2ba3d4. Node v24.22.3, Linux. RED: Node — anonymous `/opds` returned 401
in the new 0.8.4 test (negative exact-exception test already GREEN as a guard);
Python — 4 failures + 1 error in operator-script tests (anonymous-401 list and
revocation probe on `/opds`). `tests/runtime.test.ts` asserted the old anonymous
`/opds` 401 and was updated to protect `/opds/searchfloor`. GREEN: typecheck
exit0; `npm test` 34 files, 181 passed, 0 skipped; Python 60 OK; `git diff --check` exit0.
Deployer probe unchanged (authenticated `/opds`).

## Task 2 review record (2026-12-09)

Independent review of ec176a2..aefd1ce: no route bypass (raw-HTTP probe through
the Node server; only the two documents and their decoded aliases are public).
Fixed: `verify-existing-prototype.py` now accepts either the public document or
a Basic 401 for `/opds`/`opensearch.xml`, so credential rotation and re-runs
against pre-0.8.4 releases (rollback, pinned historical scripts) keep working;
tests for an old release and for malformed public responses. Spec: stale
0.8.3 scenario wording, Approved label, inference marking, AUTH-003 wording.
Other-method assertions tightened to 401. Follow-up (not in this release):
deployer readiness probe authenticates against now-public `/opds`, so it no
longer proves auth; probe `/opds/searchfloor` in the next reviewed deployer update.
