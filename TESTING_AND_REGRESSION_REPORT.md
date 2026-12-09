# TESTING_AND_REGRESSION_REPORT.md

Date: 2026-12-09
Repository: `https://github.com/johan-droid/freellmapi`
Branch: `upstream-sync/20261209` / `main` (`b1616d61eac465fa228458d87819a6a603c2af79`)
PostgreSQL: `postgres:16-alpine` (`localhost:5433/freellmapi`)

## 1. Exact Repository HEAD and Branch Tested
- `HEAD`: `b1616d61eac465fa228458d87819a6a603c2af79`
- `origin/main`: `b1616d61eac465fa228458d87819a6a603c2af79`
- `upstream/main`: `2599abcc` (fetch-only, `no_push`)

## 2. Project Architecture & Test Framework
- Async PostgreSQL (`pg` pool, `PgDb`, `$n` placeholders, `information_schema` introspection).
- Vitest (`--pool=forks --fileParallelism=false`) for `server`, Node test runner (`node --test`) for `scripts/dev-bootstrap.test.mjs` and `.claude/hooks/contributing-check.test.mjs`.

## 3. Targeted Security, Crypto, Docker & Migration Tests (Verified Passing)
- `url-guard.test.ts`: **24/24 passed**
- `crypto.test.ts` (including `probeStoredSecrets`): **10/10 passed**
- `docker-local.test.ts`: **17/17 passed**
- `setup-code-log.test.ts`: **5/5 passed**
- `auth-setup-code.test.ts`: **10/10 passed**
- `registry-drift.test.ts`: **2/2 passed**
- `roundtrip.test.ts` (`npm run test:migrations` on PG16): **3/3 passed**
- `embeddings.test.ts` + `media.test.ts` (with `stubPublicDns()`): **97/97 passed** (38 + 59)

## 4. Full Test Suite Results (PG16)
- `npm test` (`task-34`, 354 files): **310 passed | 44 failed** test files; **4,241 passed | 123 failed** tests; **22 unhandled errors**; exit code 1.
- Unhandled errors breakdown: 14 `Cannot use a pool after calling end on the pool`, 6 `rate_limit_usage.key_id` not-null violations, 1 `pg_type_typname_nsp_index` duplicate key, 1 `#1926` DNS guard block.

## 5. Lint, Build & Security Audit
- `npm run lint`: **PASS** (`server` + `cli`)
- `npm run build`: **PASS** (`server` + `cli` + `client`)
- `npm audit`: **35 vulnerabilities** (19 moderate, 12 high, 4 critical), down from 41 in baseline `6ce0de17`.

## 6. Application Parity Status
- Integrated/Adapted: 14 PostgreSQL-native migrations (`9120638d`), `#1926` (`3653e2e1`), `CVE-2026-84375`/`CVE-2026-90711`/`#2357` deps (`dc49a830`), `probeStoredSecrets` (`88b36de6`), `#2295` (`51bfa610`).
- Pending: OIDC service, Cloudflare Neurons metering, Munito (`#2354`), VoidAI/MegaNova (`#2345`), HF Spaces/Apify/AI Horde (`#2333`), STT.ai/Puter (`#2321`), Wrapped (`#2353`).

## 7. Final Recommendation: **NO-GO**
- Targeted security, crypto, migration, lint, and build gates pass, but the full 354-file `npm test` suite has 44 failing files (123 failing tests, 22 unhandled errors) and application-layer parity is incomplete.
