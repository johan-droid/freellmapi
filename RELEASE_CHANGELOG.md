# RELEASE_CHANGELOG.md

## Unreleased (`upstream-sync/20261209`, Status: NO-GO)

### Security
- Ported upstream dependency security bumps (`CVE-2026-84375`, `CVE-2026-90711`, `#2357` deps) (`dc49a830`).
- Ported `#1926` fail-closed URL guard, reveal throttle, and checked fetches (`3653e2e1`).
- Ported `probeStoredSecrets()` boot probe adapted to async PostgreSQL (`88b36de6`).
- Ported `#2295` local-only Docker setup code handling (`51bfa610`).

### Database
- Ported 14 missing upstream migrations to PostgreSQL-native equivalents while preserving all 46 existing migrations (`9120638d`).
