# VaultGram

A self-hosted, real-time private messaging platform. Username-only accounts, invite-only Groups, no access logs, no analytics and no third-party requests — running on your own VPS.

**Live deployment:** https://vaultgram.prashant64bit.com/chat/ (base: https://vaultgram.prashant64bit.com/ — fallback: https://rood.67.231.241.37.nip.io)

![VaultGram sign-in](ppt-assets/login-desktop.png)

## What VaultGram does

- **Username-only accounts** — username + password, no email or phone. bcrypt password hashes, JWT in `HttpOnly; Secure; SameSite=Lax` cookies, HTTPS with HSTS.
- **Invite-only Groups** — create a Group and share its 9-character code; only people with the code can join.
- **Self-hosted** — three containers on one VPS: Caddy (TLS + static SPA), FastAPI + Socket.IO backend, MongoDB. You own the server, the database and the backups.
- **No access logs, no analytics, no third-party requests** — Uvicorn runs with `--no-access-log`, app log level defaults to `WARNING`, every Docker container uses the `none` log driver. Fonts are self-hosted (no Google Fonts), pages send `Referrer-Policy: no-referrer` with `noindex, nofollow`, and load zero third-party scripts, pixels or CDNs.
- **Light theme** — "Ink on Paper" interface: light warm-paper surfaces with a restrained ember accent.

**Honest scope:** VaultGram stores accounts, messages and uploads in its own MongoDB so it can deliver and sync them. Privacy here means no access logs, no analytics, no third-party requests and no external data sharing — not that messages vanish. This release does not implement end-to-end encryption: TLS protects data in transit, messages are stored server-side in plaintext in MongoDB, and E2EE is listed as future work.

## Project layout

```
vaultgram/
├── VaultGram_Project.pptx          # 13-slide presentation (speaker notes included)
├── backend/                        # FastAPI + python-socketio backend, Dockerfile
├── frontend/                       # React 19 SPA, prebuilt production bundle in build/
├── deploy/                         # docker-compose.yml, Caddyfile, deploy/README.md
├── docs/report-format.pdf          # S.D. Bansal College minor-project report format
├── report/                         # minor-project report sources, figures and generated report
│   ├── VaultGram_Minor_Project_Report.pdf
│   └── VaultGram_Minor_Project_Report.docx
└── ppt-assets/                     # live screenshots, generated backgrounds, build_ppt.py
```

## The deck

`VaultGram_Project.pptx` — 13 slides, 16:9, dark theme, with speaker notes:

1. Title
2. The problem with mainstream chat
3. VaultGram's approach — the three pillars
4. Privacy framework: implementation of each promise
5. Feature overview
6. System architecture
7. Technology stack
8. Data model & security controls
9. Interface walkthrough (live desktop + mobile screenshots)
10. VPS deployment
11. End-to-end verification results
12. Conclusion & future scope
13. References (IEEE)

Regenerate it after changes with:

```bash
python3 ppt-assets/build_ppt.py
```

## Deployment

Target: Breeze **Kaze 8** VPS `rood` — `67.231.241.37`, 8 vCPU, 16 GB RAM, 240 GB NVMe, Ubuntu 26.04 LTS. App lives at `/opt/whisper` on the VPS.

| Container | Image | Exposure | Role |
| --- | --- | --- | --- |
| `caddy` | `caddy:2-alpine` | host `80`, `443` | Automatic Let's Encrypt TLS, reverse proxy `/api/*` → `backend:8001`, serves SPA from `/srv` |
| `backend` | built from `backend/Dockerfile` | internal `:8001` | FastAPI REST + Socket.IO |
| `mongo` | `mongo:4.4` | internal `:27017` | Persistent data in `mongo-data` volume |

Notes:

- MongoDB is pinned to **4.4** because the host's virtual CPU exposes SSE2 only; newer MongoDB releases require AVX/SSE4.2 and crash with `SIGILL`.
- All containers use the `none` log driver and `restart: unless-stopped`.
- `deploy/.env` is generated on the server (not committed) and holds `PUBLIC_HOST`, `PUBLIC_URL`, `DB_NAME`, `COOKIE_SECURE` and a random `JWT_SECRET`.

Redeploy from the project root:

```bash
rsync -az --delete --exclude node_modules --exclude __pycache__ --exclude .env \
  ./ root@67.231.241.37:/opt/whisper/
ssh root@67.231.241.37 'cd /opt/whisper/deploy && docker compose up -d --build'
```

See `deploy/README.md` for the full architecture and privacy checklist.

## Local development

Backend (needs MongoDB and `backend/.env` with `MONGO_URL`, `DB_NAME`, `JWT_SECRET`):

```bash
cd backend
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8001 --no-access-log
```

Frontend:

```bash
cd frontend
npx --yes yarn@1.22.22 install --frozen-lockfile
NODE_OPTIONS=--max-old-space-size=4096 npx --yes yarn@1.22.22 build
```
