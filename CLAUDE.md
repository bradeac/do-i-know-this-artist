# Do I Know This Artist?

Search your own YouTube playlists for an artist or track. The user signs in with Google, the browser loads all playlists once, and every search after that runs in the browser.
React 19 + Vite + Tailwind 4 frontend, Express 5 backend, both TypeScript. No database, no accounts of our own. Live at https://do-i-know-this-artist.bradeac.dev.

## Map
- `frontend/src/components/App.tsx`: first load, cache, search and settings state
- `frontend/src/context/AuthProvider.tsx`, `frontend/src/auth/google.ts`: Google sign-in, token in localStorage
- `frontend/src/services/`: `MusicProvider` interface and its YouTube implementation
- `frontend/src/Root.tsx`: picks the page from the path (`/`, `/privacy`, `/terms`); there is no router
- `backend/src/youtube.ts`: the two proxy endpoints that add the API key; `index.ts` adds `/api/health`
- `deploy.sh`, `docker-compose.prod.yml`, `*/Dockerfile.prod`: prod only

## Commands
Run tests, lint and builds on the host, after `npm ci` in `backend/` and in `frontend/`. In the dev containers `node_modules` belongs to root, so the frontend tests and build fail as your user.

- Dev: `docker compose up -d --build -V` (frontend :5176, backend :5177)
- Backend, in `backend/`: `npx vitest run --dir src`, `npm run build`
- Frontend, in `frontend/`: `npx vitest run`, `npm run lint`, `VITE_API_URL= npm run build`
- Deploy script, in the root: `bash check-node-version.test.sh`
- Deploy: `bash deploy.sh` (read the prod part of the runbook first)

Lint fails on `master` with 4 `no-explicit-any` errors in `auth/google.ts` and `services/youtube.ts`. Add no new ones.

## Traps
- `npm test` is Vitest in watch mode. In `backend/` it also picks up the compiled test in `dist/` after a build and fails; `--dir src` avoids that.
- `VITE_API_URL` stays empty: the browser calls `/api` on its own address, and Vite (dev, preview) or nginx (prod) forwards it. The value in `frontend/.env.example` points at a port that Docker does not publish.
- Vite reads `VITE_*` at build time, so prod gets the Google client ID from the `frontend/.env` of the machine that deploys.
- All user state is in localStorage under `dikta_*`. Once `dikta_track_cache` holds data, the app never loads playlists again, so clear it to test the first load.
- `docs/plans/` is the original build plan and is out of date (it lists a search endpoint that does not exist).

## Docs
- `docs/RUNBOOK.md`: read it before you verify a change (start, preview, browser check without a Google account, test times) and before you touch or debug prod.
