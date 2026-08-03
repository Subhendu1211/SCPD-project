# Certification Test Report

Project: `scpd+_web`  
Report Date: **May 18, 2026**  
Execution Timezone: `Asia/Calcutta`  
Execution Timestamp: `2026-05-18 06:45:45 +05:30`

## 1. Scope

This report covers both applications present in this repository:

1. `case-management-system`
2. `scpd-web`

## 2. Test Environment

- OS: Windows (PowerShell)
- Node runtime: Node.js v20.19.4 (as observed in command outputs)
- Test type: Build, lint, type-check, backend runtime smoke, and available automated test suite execution

## 3. Execution Summary

Total checks executed: **11**  
Passed: **6**  
Failed: **5**

| ID | Component | Check | Command | Status | Notes |
|---|---|---|---|---|---|
| TC-01 | case-management frontend | Production build | `npm run build` | PASS | Build completed; chunk-size warning present (>500 kB). |
| TC-02 | case-management frontend | Lint | `npm run lint` | FAIL | ESLint v9 config missing (`eslint.config.*` not found). |
| TC-03 | case-management backend | Type-check | `npx tsc -p backend/tsconfig.json --noEmit` | PASS | TypeScript compile check passed. |
| TC-04 | case-management backend | Lint | `npm run lint` | FAIL | ESLint v9 config missing (`eslint.config.*` not found). |
| TC-05 | case-management backend | Unit test run | `npm run test` | FAIL | `vitest`: no test files found. |
| TC-06 | case-management backend | Production build | `npm run build` | FAIL | Prisma engine rename error on Windows (`EPERM ... query_engine-windows.dll.node`). |
| TC-07 | case-management backend | Runtime smoke + health | Start with `node --require ...tsx... --import ...loader... src/index.ts` and call `GET /api/v1/health` on temporary port `4101` | PASS | Health response: `{"ok":true,"service":"scpd-cms-api","version":"v1"}`. |
| TC-08 | scpd-web frontend | Production build | `npm run build` | PASS | Build completed; large chunk warning (>500 kB, main chunk ~1.76 MB). |
| TC-09 | scpd-web frontend | Lint | `npm run lint` | FAIL | 33 lint errors across multiple files (unused vars, no-useless-escape, no-empty). |
| TC-10 | scpd-web backend | Syntax check | `node --check src/index.js` | PASS | No syntax errors reported. |
| TC-11 | scpd-web backend | Runtime smoke + health | Start `node src/index.js` on temporary port `4100` and call `GET /api/health` | PASS | Health response: `{"ok":true}`. |

## 4. Defect and Risk Register

### High Severity

1. **Lint pipeline not runnable in `case-management-system` (frontend + backend)**  
   - Evidence: ESLint v9 error: missing `eslint.config.(js|mjs|cjs)`.  
   - Impact: Quality gate fails; coding standard verification not possible.

2. **No backend automated tests in `case-management-system`**  
   - Evidence: `vitest run` exits with “No test files found”.  
   - Impact: No regression protection for backend business logic/API changes.

3. **`scpd-web` frontend lint violations (33 errors)**  
   - Evidence: `eslint` reported 33 errors in multiple files.  
   - Impact: Code quality and maintainability risk; CI may fail where lint is enforced.

### Medium Severity

1. **Local Windows backend build failure in `case-management-system` due Prisma binary file lock**  
   - Evidence: `EPERM` rename failure for Prisma query engine DLL during `prisma generate`.  
   - Impact: Local build instability; developer productivity risk.  
   - Note: Runtime health check passed, so this appears environment-specific, not a runtime API crash.

2. **Large frontend bundles in both apps**  
   - Evidence: Vite warnings for chunks above 500 kB.  
   - Impact: Slower initial load/performance risk in production.

## 5. Certification Readiness Verdict

**Current verdict: NOT READY for certification submission** until the high-severity items are resolved.

Minimum required actions before certification:

1. Add valid ESLint flat config (`eslint.config.js`) or migrate lint scripts to compatible config in `case-management-system`.
2. Add and run real backend tests for `case-management-system` (at least smoke tests for auth, health, and key API paths).
3. Resolve 33 lint errors in `scpd-web/frontend`.
4. Stabilize local Prisma generate/build workflow for `case-management-system` backend (Windows compatibility/process lock handling).

## 6. Positive Validation Notes

1. Both backends responded successfully to health checks under isolated runtime smoke tests.
2. Both frontends successfully produced production build artifacts.
3. `case-management-system` backend TypeScript compile check passed.

## 7. Final Statement

This report is prepared from direct command execution on **May 18, 2026** in the local development environment and reflects the repository state at test time. Re-run this report after remediation to obtain certification-ready status.
