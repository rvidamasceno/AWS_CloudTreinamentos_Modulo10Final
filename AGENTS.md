# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Create React App (CRA) SPA (`react-scripts` 4.0.3, React 17). There is no backend/database/auth — the only runnable service is the CRA dev server. Standard scripts live in `package.json` (`start`, `build`, `test`).

### Node version (important, non-obvious)
`react-scripts` 4.0.3 is incompatible with the VM's default Node (v22) — `npm run build`/`npm start` fail with `ERR_PACKAGE_PATH_NOT_EXPORTED` (postcss). Node 16 is required.

- Node 16 (`v16.20.2`) is installed via nvm and `~/.bashrc` prepends it to `PATH`, so a **fresh login shell (`bash -l`) already uses Node 16** (verify with `node --version` → `v16.20.2`).
- Gotcha: a `/exec-daemon/node` shim (v22) sits early on `PATH` and shadows `nvm use`. The `~/.bashrc` PATH override is what makes Node 16 win. If you spawn a shell that doesn't source `~/.bashrc` (e.g. some non-login shells), Node 16 may not be active — prepend it manually: `export PATH="$HOME/.nvm/versions/node/v16.20.2/bin:$PATH"`.
- For long-running processes, start a login tmux shell (`bash -l`) so Node 16 is active.

### Run / build / test
From `/workspace` (in a Node 16 shell):
- Dev server: `BROWSER=none npm start` → http://localhost:3000
- Build: `CI=true npm run build`
- Tests: `CI=true npm test` (omit `CI=true` for watch mode)

### Known pre-existing test failure
`src/App.test.js` asserts on the default CRA text `/learn react/i`, but `src/App.js` was customized to Portuguese ("Cloud Treinamentos" / "Esse é meu Primeiro App."). The single test therefore fails by default — this is a pre-existing content mismatch in the repo, not an environment problem. The Jest test runner itself works correctly.

### Lint
There is no dedicated lint script. ESLint (`react-app` config in `package.json`) runs automatically as part of `npm start` and `npm run build`.
