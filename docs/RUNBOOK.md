# Runbook

## Verify a change

### Start the app
Needs `backend/.env` and `frontend/.env` (copy each `.env.example`; both exist on box).

**Dev, with live reload:**

```bash
docker compose up -d --build -V   # -V: fresh node_modules after a dependency change
curl -s localhost:5176/api/health # {"status":"ok"} = frontend, proxy and backend are up
docker compose logs --tail 50     # when it is not
docker compose stop
```

**Preview on box**, at https://box.shark-grouper.ts.net:8109. It serves the built frontend and uses the dev backend:

```bash
docker compose up -d --build -V backend
cd frontend && npm ci && VITE_API_URL= npm run build
systemctl --user stop preview-do-i-know-this-artist 2>/dev/null
systemd-run --user --collect --same-dir -E PATH="$PATH" --unit preview-do-i-know-this-artist \
  npx vite preview --host 127.0.0.1 --port 18109 --strictPort
curl -s https://box.shark-grouper.ts.net:8109/api/health   # {"status":"ok"}
```

After a frontend change, build again; the running preview serves the new files. Log: `journalctl --user -u preview-do-i-know-this-artist`. Stop: `systemctl --user stop preview-do-i-know-this-artist`, then `docker compose stop`.

### Test data
There is no test account, and an agent cannot do the real Google sign-in. Put a fake token in localStorage and answer the two YouTube calls in the browser, as the script below does. Say in the PR that the real sign-in was not tested.

### Browser check
This Playwright script (`browser_run_code_unsafe`) covers the core flows. Set `base` to the preview or to `http://localhost:5176`. Every value in the result must be `true`.

```js
async (page) => {
  const base = 'https://box.shark-grouper.ts.net:8109', out = {};
  const seen = (l) => l.waitFor({ timeout: 8000 }).then(() => true, () => false);
  await page.goto(base);
  out.landing = await seen(page.getByRole('button', { name: 'Sign in with Google' }));

  // signed in, nothing cached yet
  await page.evaluate(() => {
    localStorage.clear();
    localStorage.dikta_token = JSON.stringify({ accessToken: 'fake', expiresAt: Date.now() + 36e5 });
    localStorage.dikta_user = JSON.stringify({ name: 'Test User', email: '', picture: '' });
  });
  const playlist = (id, title) => ({ id, snippet: { title }, contentDetails: { itemCount: 1 } });
  const track = (id, title, artist) => ({ id, snippet: { title, videoOwnerChannelTitle: artist, resourceId: { videoId: id } } });
  const tracks = { p1: [track('v1', 'Creep', 'Radiohead')], p2: [track('v2', 'So What', 'Miles Davis')] };
  await page.route('**/api/youtube/playlists?*', (r) => r.fulfill({ json: { items: [playlist('p1', 'Rock'), playlist('p2', 'Jazz')] } }));
  await page.route('**/api/youtube/tracks?*', (r) => r.fulfill({ json: { items: tracks[new URL(r.request().url()).searchParams.get('playlistId')] } }));
  await page.reload();

  const box = page.getByPlaceholder('Search for an artist or track...');
  const search = async (q) => { await box.fill(q); await box.press('Enter'); };
  const close = () => page.getByRole('button', { name: 'Close' }).click();
  out.firstLoadOpensSettings = await seen(page.getByRole('heading', { name: 'Playlists' }));
  out.allPlaylistsChecked = await page.getByRole('checkbox', { checked: true }).count() === 2;
  await close();
  await search('radio');
  out.findsArtist = await seen(page.getByRole('link', { name: /Creep/ }));
  out.linksToTrack = await page.getByRole('link', { name: /Creep/ }).getAttribute('href') === 'https://music.youtube.com/watch?v=v1';
  await search('SO WHAT');
  out.findsTitle = await seen(page.getByRole('link', { name: /So What/ }));
  await page.getByRole('button', { name: 'Settings' }).click();
  await page.getByLabel(/Jazz/).uncheck();
  await close();
  await search('so what');
  out.skipsUncheckedPlaylist = await seen(page.getByText('No results found.'));

  // from here the YouTube calls fail, so only the cache can answer
  await page.unrouteAll();
  await page.reload();
  await search('radio');
  out.cacheSurvivesReload = await seen(page.getByRole('link', { name: /Creep/ }));
  await page.evaluate(() => localStorage.clear());
  for (const [path, title] of [['/privacy', /privacy policy/i], ['/terms', /terms of service/i]]) {
    await page.goto(base + path);
    out[path] = await seen(page.getByRole('heading', { level: 1, name: title }));
  }
  return out;
}
```

### API check
Without a token the backend answers 400, and with a wrong one it passes on YouTube's 401:

```bash
curl -s -w ' %{http_code}\n' localhost:5177/api/youtube/playlists
curl -s -o /dev/null -w '%{http_code}\n' 'localhost:5177/api/youtube/playlists?accessToken=fake'
```

### Tests, lint, build
On the host, after `npm ci` in both folders (about 5 s). They don't depend on each other, so run them side by side. Times are from box, all at once.

| In | Command | Time | Expect |
|---|---|---|---|
| `backend/` | `npx vitest run --dir src` | 2 s | 8 pass |
| `backend/` | `npm run build` (also the type check) | 3 s | exit 0 |
| `frontend/` | `npx vitest run` | 4 s | 28 pass |
| `frontend/` | `VITE_API_URL= npm run build` (also the type check) | 5 s | exit 0 |
| `frontend/` | `npm run lint` | 4 s | **fails:** 4 old errors, 1 warning |
| root | `bash check-node-version.test.sh` | 1 s | `ok` |

The 4 lint errors are `no-explicit-any` in `src/auth/google.ts` and `src/services/youtube.ts`. The backend has no linter. No flaky tests are known. A flaky test is never rerun until green: find the cause and fix it. If you can't, ask the maintainer in the PR (Needs you) before you skip or remove it, with what you found.

## Prod
Runs on the VPS (`ssh h`) in `/root/dikta`, which holds only `docker-compose.prod.yml` and `.env` (`YOUTUBE_API_KEY`, `PORT`). Cloudflare → the shared nginx (`/root/config/nginx.conf`) → `/api/` to `dikta-backend` on :5177, the rest to `dikta-frontend` on :5176.

Read-only checks:

```bash
curl -s https://do-i-know-this-artist.bradeac.dev/api/health   # {"status":"ok"}
ssh h 'docker ps -a --filter name=dikta'
ssh h 'docker logs --tail 50 dikta-backend'
```

`deploy.sh` runs from this repo and needs `ssh h`. It builds both images locally, uploads them and recreates the containers, then checks the Node version, the backend process and `/api/health`.
- It overwrites the prod `.env` with your local `backend/.env`.
- It builds your local `frontend/.env` into the frontend.
- It stops when an image's Node is not on the 22 line or is older than `MIN_NODE` in `check-node-version.sh`.
