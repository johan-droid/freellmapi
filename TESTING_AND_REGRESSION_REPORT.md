# TESTING_AND_REGRESSION_REPORT.md

Date: 2026-12-09
Repository: `https://github.com/johan-droid/freellmapi`
Integration Branch: `upstream-sync/20261209` (HEAD: `18fc4554` before this doc commit)
`main` / `origin/main`: `3eea3898f507e351a3e7ea8bfc1bb47865c90583`
`upstream/main`: `2599abcc77b7188c3f2d9b050e54441d1c9a275b` (fetch-only, `no_push`)
PostgreSQL: `postgres:16-alpine` (`localhost:5433/freellmapi`)

## 1. Git State Verification
- `git show-ref --heads --remotes` exited with code 129 because `git show-ref` does not support `--remotes` in this Git build (`git show-ref` without `--remotes` lists all refs with exit 0).
- `origin` fetch & push: `https://github.com/johan-droid/freellmapi.git`
- `upstream` fetch: `https://github.com/tashfeenahmed/freellmapi.git`, push: `no_push`

## 2. Validated Fixes (Zero Unhandled Errors)
- `3eea3898`: `router-window-headroom.test.ts` (**8/8 passed**, resolved 6 `rate_limit_usage.key_id` NOT NULL errors caused by unawaited `keyId()` / `recordRequests()`); `provider-minute-cap.test.ts` (**8/8 passed**, resolved pool-after-end caused by unawaited `seedRequests()`).
- `41d1ae8f`: `key-budget.test.ts` (**14/14 passed**, resolved `pg_type_typname_nsp_index` collision caused by unawaited `ledgerMigration.down/up`); `keys-import-models.test.ts` (**6/6 passed**, replaced intentional NXDOMAIN mock with `stubPublicDns()` and fixed `(await customModels()).map(...)`).
- `8142e90e`: `fusion-chain-decision.test.ts` (**2/2 passed**, awaited `inRequest` and `firstModelId`).
- `24cbcf07`: `router-task-type.test.ts` (awaited `addHistory`, `seedSmartVsFast`, `seedSmartVsFlakyFast`).
- `18fc4554`: `custom-endpoint-identity.test.ts` (awaited `rowOn`, `logRequests`, `setCooldown` and wired `stubPublicDns()`).

## 3. Targeted Suites (Previously Verified Passing)
- `url-guard.test.ts`: **24/24**
- `crypto.test.ts`: **10/10**
- `docker-local.test.ts`: **17/17**
- `setup-code-log.test.ts`: **5/5**
- `auth-setup-code.test.ts`: **10/10**
- `registry-drift.test.ts`: **2/2**
- `roundtrip.test.ts` (`npm run test:migrations` on PG16): **3/3**
- `embeddings.test.ts` + `media.test.ts`: **97/97**
- `npm run lint`: **PASS**; `npm run build`: **PASS**

## 4. Full Test Suite (PG16)
- Baseline `task-34`: 310 passed | 44 failed files; 4,241 passed | 123 failed tests; 22 unhandled errors (exit 1).
- Post-fix full run `task-310`: currently running against PostgreSQL 16.

## 5. Security Audit Disposition (`npm audit`: 35 total — 19 moderate, 12 high, 4 critical)
- **4 Critical (All Dev/Test-Only — Not in Production Server Runtime):**
  - `concurrently` (`^9.1.2`, direct dev) & `shell-quote` (transitive): `quote()` command injection; `fixAvailable: true`.
  - `vitest` (`^3.1.3`, direct dev/test) & `tinypool` (transitive): `@vitest/mocker` / worker option prototype pollution; `fixAvailable: vitest@5.1.2` (semver major, deferred to avoid breaking Vitest 3 test suite).
- **Production/Client High Findings:** `body-parser`, `@modelcontextprotocol/sdk`, `react-router`, `zod` (`^3.24.4` -> `4.6.7` is semver major, deferred to avoid breaking Zod 3 schemas).

## 6. Final Recommendation: **NO-GO**
Held at **NO-GO** until `task-310` completes and any remaining full-suite failures and application-layer parity items are resolved. Do not push to `main` or deploy.
