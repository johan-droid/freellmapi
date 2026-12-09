# UPSTREAM_PORT_LEDGER.md

Date: 2026-12-09
Branch: `upstream-sync/20261209`

| Upstream Item | Commit / PR | Status | Fork Commit |
|---|---|---|---|
| Security dependency bumps (`sharp`, `multer`, `undici`, `compression`, `cross-spawn`) | `#2357` (`84a553d5`), `CVE-2026-84375`, `CVE-2026-90711` | INTEGRATED | `dc49a830` |
| Dockerfile Alpine base | `#2357` (`84a553d5`) | EXCLUDED | — (fork uses PostgreSQL `pg`, not `better-sqlite3`) |
| Fail-closed URL guard, reveal throttle, checked fetches | `#1926` (`a5c49a82`) | INTEGRATED | `3653e2e1` |
| `probeStoredSecrets()` boot probe | upstream `crypto.ts` | ADAPTED | `88b36de6` |
| 14 missing database migrations (PostgreSQL-native) | `20261007`..`20261203` | ADAPTED | `9120638d` |
| Local-only Docker setup code handling | `#2295` (`9d6440bd`) | INTEGRATED | `51bfa610` |
| OIDC identity linking | `20261124_000001_oidc_identities` | PARTIAL (DB schema ported, service pending) | `9120638d` |
| Cloudflare Neurons metering | `20261104_000001_cloudflare_neuron_usage` | PARTIAL (DB schema ported, service pending) | `9120638d` |
| Munito AI chat | `#2354` (`e780babf`) | PENDING | — |
| VoidAI & MegaNova BYOK adapters | `#2345` (`8ae40a6e`) | PENDING | — |
| HF Spaces, Apify & AI Horde media routes | `#2333` (`4df5a26e`) | PENDING | — |
| STT.ai & Puter transcription | `#2321` (`ef73bec6`) | PENDING | — |
