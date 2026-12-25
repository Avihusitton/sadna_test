# Architecture Quick Reference

```text
sadna_test/
├── index.html               # Entry point
├── vite.config.js           # Build tool config
├── vitest.setup.js          # Test setup
├── src/
│   ├── main.jsx             # React DOM render
│   ├── App.jsx              # Router + layout + theme toggle
│   ├── store/
│   │   ├── index.js         # Zustand store (single source of truth)
│   │   └── index.test.js    # Store unit tests
│   ├── views/               # Page-level components (routed)
│   │   ├── TopicInput.jsx
│   │   ├── MarketAnalysis.jsx
│   │   ├── MarketAnalysis.spec.jsx
│   │   ├── GeneratedMaterials.jsx
│   │   └── WorkshopCustomizer.jsx
│   ├── components/          # Reusable UI components
│   ├── services/            # API calls / external integrations
│   ├── constants/           # Static data, enums, config values
│   ├── utils/               # Pure utility functions
│   └── assets/              # Static assets
```

## Flow of the Application
```text
TopicInput → /analysis (MarketAnalysis) → /materials (GeneratedMaterials) → /customize (WorkshopCustomizer)
```

## State Flow
```text
useStore (Zustand) ← Each View reads directly
status: idle → generating → done / error
```

## Diagnostic Checklist
| Symptom | Check |
|---------|-------|
| Route not working | `basename="/sadna_test"` in BrowserRouter, and `vite.config.js` → `base` |
| Tailwind classes not styling | Tailwind v4 — ensure `@import "tailwindcss"` in CSS, no config file |
| Store not updating | Ensure using `useStore` and not creating a new instance |
| Test failing with old state | Ensure `beforeEach(() => useStore.setState(initialState, true))` |
| Mock not working in test | Ensure `vi.mock('../store', ...)` is before the `describe` |