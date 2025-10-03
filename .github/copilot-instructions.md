<!-- .github/copilot-instructions.md -->

# Quick instructions for AI coding agents

Purpose: provide the minimum, actionable project knowledge an AI needs to be immediately productive editing this React + Vite single-page app.

## Big picture (what this repo is)
- Client-only SPA built with Vite + React. Entry: `index.html` -> `src/main.jsx`.
- Routing and UI live in `src/` (not a multi-service monorepo). No backend or API code in this repo.
- HMR and build provided by Vite (`vite.config.js`, `package.json` scripts).

## Key files to read first
- `src/main.jsx` — app entry, router (BrowserRouter), nav and `Routes` definitions. Changing routes or top-level layout happens here.
- `index.html` — HTML shell; Vite mounts `src/main.jsx` via `<script type="module" src="/src/main.jsx">`.
- `package.json` — scripts: `dev`, `build`, `preview`, `lint`.
- `vite.config.js` — Vite config; uses `@vitejs/plugin-react` (fast refresh/HMR).
- `eslint.config.js` — project ESLint rules (note the `no-unused-vars` pattern below).
- `src/pages/` — canonical place for route pages (e.g., `Home.jsx`, `About.jsx`).
- `src/assets/` and project root (`vite.svg`) — how images are provided (imported or referenced as `/vite.svg`).

## How to run & common developer commands (PowerShell)
Run in repo root (Windows PowerShell):
```powershell
npm install
npm run dev    # start Vite dev server with HMR
npm run build  # produce production bundle in `dist/`
npm run preview
npm run lint   # run ESLint using the configured `eslint.config.js`
```

If you change dependencies, update `package.json` and run `npm install` again.

## Conventions and observable patterns (follow these!)
- Pages: place top-level route pages in `src/pages/` and export them as default React components (e.g. `export default function About(){...}`).
- Routes: `src/main.jsx` declares routes with `react-router-dom` v7 (`<Route path="/home" element={<Home/>} />`). When adding a page:
  1. Create `src/pages/NewPage.jsx` with a default export.
  2. Import it in `src/main.jsx` and add a `<Route path="/new" element={<NewPage/>} />` and a `<Link to="/new">` in the nav if needed.
- Assets:
  - Importable assets: put images you import in code under `src/assets/` (example: `import reactLogo from './assets/react.svg'` in `src/App.jsx`).
  - Static public assets: files in `public/` or root absolute paths (e.g. `/vite.svg`) are served as-is. Use `/path` when you want the file to be referenced directly in the browser.
- CSS:
  - Global styles in `src/index.css` (imported in `src/main.jsx`).
  - Component/feature CSS lives near components (e.g. `src/App.css` imported in `src/App.jsx`).

## ESLint / linting quirks to respect
- Config is in `eslint.config.js` using the modern `eslint/config` API.
- Important rule: `no-unused-vars` is configured with `varsIgnorePattern: '^[A-Z_]':` this means variables that start with an uppercase letter (common for React components) or underscore are ignored for "unused var" errors. When refactoring, be mindful that removing an import may reveal other unused non-capitalized vars.

## Dependencies & integration points
- React 19, React Router v7. Watch for v7 route element API when changing routing.
- Vite + `@vitejs/plugin-react` handle HMR; avoid changing plugin usage unless you understand Vite plugin lifecycle.
- There is no server-side code or API layer here; integration with backends will be external and out of scope for this repo unless new code is added.

## Minimal examples (how to add a page)
1) Create `src/pages/Contact.jsx` with a default export component.
2) In `src/main.jsx`:
   - `import Contact from './pages/Contact'`
   - Add `<Route path="/contact" element={<Contact/>} />` inside `<Routes>` and (optionally) a `<Link to="/contact">Contact</Link>` in the nav.

## What NOT to change without confirmation
- `type: "module"` in `package.json` — switching module type affects imports. Only migrate to TypeScript or CommonJS if intended.
- `vite.config.js` plugin list — removing `@vitejs/plugin-react` will break HMR/fast refresh behavior.

If anything above is unclear or you want more detail (tests, CI, or a contributor guide added), tell me which section to expand and I will iterate.
