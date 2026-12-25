<!-- BEGIN MANAGED: AGENT-GOVERNANCE PHASE-2A SADNA-MAKER -->
# Project profile — sadna-maker

- Path: `C:\Avihusitton\sadna-maker`.
- Phase 2A owner: Avihu Sitton.
- Audit classification: non-production pilot candidate; no deployment action is authorized or implied.
- Application shape: client-side-only SPA; no SSR and no Edge runtime.
- Stack: React 19, Vite, React Router v7, Zustand, Tailwind CSS v4, and Vitest.
- Router boundary: `basename="/sadna_test"` is an existing project rule.
- UI boundary: RTL is mandatory.

## Existing project categories

- Category A — UI/design/layout: `src/views`, `src/components`, `src/App.css`, `src/index.css`, `public`.
- Category B — functional/logic: `src/store`, `src/services`, `src/utils`, `src/constants`.
- Category C — build/config/infra: Vite, Vitest, ESLint, `package.json`, and `index.html`.

The unchanged `C:\Avihusitton\sadna-maker\AGENTS.md` is authoritative for exact version locks, test rules, category comments, constants, services, and surgical-edit requirements.

## Protected Phase 2A inputs

- `AGENTS.md` is the canonical local baseline and must remain byte-identical to SHA-256 `ac0de4ff5dc6bd16843df17e9908516ddcadcddf4c07ef54bb2cce9a4f109b78`.
- `ARCHITECTURE.md` is a read-only input and contains pre-existing user work.
- Application source, dependency files, Git state, runtime settings, and deployment state are outside the governance-only pilot.

No build, test, install, deploy, restart, credential use, database call, or external network call is authorized by this profile.
<!-- END MANAGED: AGENT-GOVERNANCE PHASE-2A SADNA-MAKER -->
