# Copilot / AI Agent Instructions — eat-n-split

Purpose: help AI coding agents become productive quickly in this Create React App sample project.

- **Big picture:** This is a single-page React app bootstrapped with Create React App. Entry: `src/index.js` → mounts `App` from `src/App.js`. Static assets and meta files live in `public/` and CSS is in `src/index.css`.

- **Key files:**
  - [src/index.js](src/index.js#L1-L20): app bootstrap.
  - [src/App.js](src/App.js#L1-L40): main component (contains `initialFriends` example data).
  - [package.json](package.json#L1-L60): scripts and dependencies (`react`, `react-scripts`).
  - [public/index.html](public/index.html): HTML shell.

- **What to assume:**
  - No backend or API integration is present; sample data (e.g., `initialFriends`) is in `src/App.js`.
  - Project uses plain JavaScript (no TypeScript) and standard CRA conventions.

- **Common tasks & exact commands:**
  - Start dev server: `npm start` (uses `react-scripts start`).
  - Run tests: `npm test` (CRA interactive runner).
  - Create production build: `npm run build`.

- **Coding patterns to follow in this repo:**
  - Use React functional components and hooks (the project currently exports a default function `App`).
  - Keep demo data in component-local modules (see `initialFriends` in `src/App.js`). If you add fixtures, place them under `src/fixtures` or next to the component.
  - CSS is global in `src/index.css`; prefer component-scoped classNames rather than introducing new global rules unless necessary.

- **Tests & coverage:**
  - The project includes `@testing-library/*` dependencies. Use `@testing-library/react` patterns for components and `user-event` for interaction tests.

- **When modifying files:**
  - Preserve CRA default scripts in `package.json` (do not `eject` unless explicitly asked).
  - Keep changes minimal and focused; this is a sample/tutorial repo — prefer clear, readable code over micro-optimizations.

- **Examples from the codebase:**
  - Data shape: each friend object has `id`, `name`, `image`, `balance` (see `initialFriends` in [src/App.js](src/App.js#L1-L20)). Use the same keys when adding sample data.

- **What not to do:**
  - Do not assume any authentication or server runtime. Do not add server-side code to repo root.
  - Do not change project scaffold (webpack/Babel) — avoid `eject`.

- **If you need to add files:**
  - Put React components under `src/` and follow existing naming (PascalCase for components, default export for the primary component in the file).
  - For helper modules, use `src/utils/`.

- **Debugging tips:**
  - Use `npm start` and inspect browser console; CRA shows compile-time lint/warning overlays.
  - For unit tests, run `npm test` and press `a` to run all tests in watch mode.

If anything above is unclear or you want me to include additional examples (component tests, a sample fixture file, or a short checklist for PRs), tell me which area to expand.
