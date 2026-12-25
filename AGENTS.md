# AGENTS RULES — sadna-maker

## Global Rules
> This project inherits ALL global rules from:
> `C:\Avihusitton\_Global_Antigravity\GEMINI.md`
> Read it FIRST. The rules below ADD TO or OVERRIDE the global rules.

## Project-Specific Rules

### 1. Identity & Stack
- **Stack:** React 19 + Vite + React Router v7 + Zustand + Tailwind CSS v4 + Vitest.
- **Role:** You are a "Worker Agent". Do not invent architecture—make surgical edits.
- The project runs Client Side Only (SPA). No SSR, no Edge runtime.

### 2. 3-Category Navigation System
Classify every task and navigate directly to the relevant scope. Every new file must start with a category comment:

- `// [Category A: UI / Design / Layout]`
  - Scope: `src/views/`, `src/components/`, `src/App.css`, `src/index.css`, `public/`
  - Focus: Tailwind classes, UI components, RTL. Do not change business logic.
- `// [Category B: Functional / Logic]`
  - Scope: `src/store/`, `src/services/`, `src/utils/`, `src/constants/`
  - Focus: Zustand (`useStore`), API, utility functions.
- `// [Category C: Build / Config / Infra]`
  - Scope: `vite.config.js`, `vitest.setup.js`, `eslint.config.js`, `package.json`, `index.html`
  - Focus: Vite config, Vitest, Dependencies. `basename="/sadna_test"` is set in the router.

### 3. Testing & QA Rules
- Every new feature MUST have a test.
- Store tests (*.test.js): `src/store/index.test.js`. Reset state before each test.
- View tests (*.spec.jsx): `src/views/*.spec.jsx`. Mock `useStore` when necessary.
- Do NOT test Tailwind classes or external library internals.

### 4. Version Lock (CRITICAL)
- `react`, `react-dom`: `^19.2.6`
- `react-router-dom`: `^7.15.1`
- `vite`: `^8.0.12`
- `tailwindcss`: `^4.3.0` (v4 - no config file)
- `zustand`: `^5.0.13`
- `vitest`: `^4.1.8`

### 5. Constants & Services
- RTL is mandatory (`dir="rtl"`).
- All static options/URLs must go in `src/constants/`, not hardcoded in components.
- Services are pure functions without external side-effects.

## Required Reading
Before any edit, also read:
- `ARCHITECTURE.md` — Flow, State Flow, Directory Structure, and Diagnostics.
