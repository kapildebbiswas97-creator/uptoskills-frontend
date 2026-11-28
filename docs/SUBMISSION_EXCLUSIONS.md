# Frontend Submission — Exclusion Report

## 1. Purpose

This report lists everything intentionally **excluded** from the frontend-only submission package at:

```text
C:\Users\SAMSUNG USER\AppData\Local\Temp\opencode\uptoskills-frontend-submission-20261128
```

The original project and backup remain intact and were not modified:

- Original: `C:\Users\SAMSUNG USER\OneDrive\Documents\Default Project\uptoskills-recreation`
- Backup: `C:\Users\SAMSUNG USER\AppData\Local\Temp\opencode\uptoskills-recreation-backup-20261128-132600`

The included file list is in [`SUBMISSION_MANIFEST.md`](SUBMISSION_MANIFEST.md).

## 2. Backend Source and Backend Tests (11 files)

| Excluded path | Reason |
|---|---|
| `server/index.ts` | Express/Node API server |
| `server/security.ts` | Server authentication, hashing, rate limiting |
| `server/security.test.ts` | Backend security test |
| `server/index.test.ts` | Backend API test |
| `server/ai-gateway.test.ts` | Backend AI gateway test |
| `server/ai/prompts.ts` | Server prompt construction |
| `server/ai/providers.ts` | Provider credentials and server-side provider calls |
| `server/ai/router.ts` | Server model routing |
| `server/ai/types.ts` | Server AI types |
| `server/db/postgres.ts` | PostgreSQL adapter |
| `server/db/schema.sql` | Database schema |

## 3. Backend Configuration (2 files)

| Excluded path | Reason |
|---|---|
| `tsconfig.server.json` | Server-only TypeScript configuration |
| `.env.example` | Backend/API/provider environment template; excluded to avoid shipping backend configuration |

No `.env`, `.env.*`, private-key, certificate, or credential file is included. The package contains no backend environment configuration.

## 4. Backend-Dependent Frontend Tests (2 files, 31 test cases)

| Excluded path | Backend dependency | Test cases |
|---|---|---:|
| `src/test/ai-security-boundary.test.ts` | Reads `server/security.ts` and `.env.example` | 4 |
| `src/test/real-world-rag-and-auth-benchmark.test.ts` | Imports `server/db/postgres` and reads `server/db/schema.sql` | 27 |

These files genuinely require backend source or backend infrastructure and are therefore not in the frontend-only package. They remain in the complete repository. The provider-secret boundary is still covered by `src/test/frontend-hardening.test.ts`; production frontend behavior is covered by `src/test/production-readiness.test.ts`.

## 5. Historical Documentation (35 files)

The original repository has 42 files under `docs/`. This package keeps 5 required top-level documents and 2 route CSV fixtures, and adds this exclusion report plus the manifest. The remaining 35 files are excluded.

### 5.1 Historical M0 documents and templates (27 files)

All of `docs/m0/` is excluded except the two route fixtures listed in section 6. The excluded set is:

- `docs/m0/00-M0-SUMMARY.md`
- `docs/m0/01-public-route-inventory.md`
- `docs/m0/02-internops-route-inventory.md`
- `docs/m0/03-internops-feature-inventory.md`
- `docs/m0/04-design-token-evidence-template.md`
- `docs/m0/05-asset-inventory-template.md`
- `docs/m0/06-unknown-deviation-register.md`
- `docs/m0/07-capture-procedure.md`
- `docs/m0/08-M0.1-capture-report.md`
- `docs/m0/09-observed-public-design-evidence.md`
- `docs/m0/10-M0.1-reconciliation-report.md`
- `docs/m0/11-responsive-design-evidence.md`
- `docs/m0/12-public-dynamic-route-evidence.md`
- `docs/m0/13-M0.2-design-consolidation.md`
- `docs/m0/14-design-system-and-implementation-blueprint.md`
- `docs/m0/15-route-completeness-audit.md`
- `docs/m0/15-visual-fidelity-audit.json`
- `docs/m0/16-visual-fidelity-audit.md`
- `docs/m0/17-ai-assistants-audit.md`
- `docs/m0/manifests/internops-features.csv`
- `docs/m0/manifests/public-dynamic-routes.csv`
- `docs/m0/manifests/public-sitemap-verification.csv`
- `docs/m0/manifests/public-supplemental-routes.csv`
- `docs/m0/templates/asset-inventory-template.csv`
- `docs/m0/templates/capture-manifest-template.csv`
- `docs/m0/templates/design-tokens-template.csv`
- `docs/m0/templates/unknown-deviation-template.csv`

### 5.2 Historical progress logs (7 files)

- `docs/progress/BLOCKERS.md`
- `docs/progress/CODEX-HANDOFF-AUDIT.md`
- `docs/progress/DAILY-LOG.md`
- `docs/progress/MASTER-PROGRESS.md`
- `docs/progress/NEXT-ACTIONS.md`
- `docs/progress/QUALITY-REPORT.md`
- `docs/progress/SECURITY-AI-RAG-HARDENING-2026-11-27.md`

### 5.3 Internal prompt artifact (1 file)

- `docs/UpToSkills_Final_SRS_Claude_Prompt.md`

## 6. Retained Route Fixtures (2 files)

These are the only historical M0 files retained because existing frontend tests read them:

- `docs/m0/manifests/public-routes.csv` — required by `all-routes-coverage.test.ts` and `page-titles.test.ts`
- `docs/m0/manifests/internops-routes.csv` — required by `internops-routes-audit.test.ts`

## 7. Evidence, Tooling, and Generated Artifacts

| Excluded path | Reason |
|---|---|
| `reference/` | Captured screenshots/DOM/style evidence; not needed to build or run the frontend |
| `assets/` | Evidence inventory only |
| `work/` | Scratch directory |
| `tools/` | Capture/audit/inspection scripts; not application runtime |
| `dist/` | Generated build output; reproducible with `npm run build:frontend` |
| `node_modules/` | Installed dependencies; reproducible with `npm install` |
| `.git/` | Git history remains in the complete repository and backup |
| `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.pfx` | Never permitted in the frontend submission |
| `*.log`, temporary files | Not source; generated during local work |

The final source package is cleaned of `dist/` and `node_modules/` after verification. They are not counted in the 128-file manifest.

## 8. What Is Included Instead

The package keeps:

- All frontend source under `src/` except the two backend-dependent tests
- All frontend configuration (`package.json`, `package-lock.json`, `tsconfig.json`, `tsconfig.node.json`, `vite.config.ts`, `postcss.config.js`, `tailwind.config.js`, `vercel.json`, `.gitignore`, `.vercelignore`)
- The public brand asset
- `README.md`
- `docs/Frontend_SRS.md`, `docs/UpToSkills_Final_SRS.md`, `docs/FRONTEND_CLEANUP_REPORT.md`, `docs/FRONTEND_VERIFICATION_REPORT.md`, `docs/FINAL_TL_HANDOVER.md`
- The two route CSV fixtures
- This exclusion report and the manifest

## 9. Archive Status

The previous ZIP archive was **not modified or regenerated** in this pass, per instruction. Its old size/checksum must not be used for this corrected directory. Create a new archive only after accepting the final manifest.
