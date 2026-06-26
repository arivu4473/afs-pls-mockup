# Asiatic Fire — PLS Prototype

A login-gated mockup of a Sales Order / Delivery Order screen, built to demo
a PLS (Picking/Logistics) workflow concept before real Globe3 integration.

## Run locally

```bash
npm install
npm start
```
Visit http://localhost:3000 — you'll be redirected to /login.

## Demo credentials

- Username: `admin`
- Password: `afs2026`

You can override these via environment variables (`DEMO_USER`, `DEMO_PASS`)
instead of hardcoding — recommended once you deploy.

## Deploy to Railway

1. Push this folder to a new GitHub repo.
2. On railway.app → **New Project** → **Deploy from GitHub repo** → select the repo.
3. Railway auto-detects Node via Nixpacks and runs `npm install` then `npm start`.
4. Under **Variables**, set:
   - `DEMO_USER` = your chosen username
   - `DEMO_PASS` = your chosen password
   - `SESSION_SECRET` = any long random string
5. Railway will give you a live URL like `your-app-name.up.railway.app`.

## Notes

- This is a static mock — no real database, no Globe3 connection.
- Session-based login only; good enough to keep a public Railway URL from
  being casually browsed, not meant for sensitive production data.
- Edit `public/index.html` to change the SO/DO content shown.
