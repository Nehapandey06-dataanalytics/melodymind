# Deployment

| Area | Choice | Why |
|---|---|---|
| Deployment | Docker, Kubernetes or managed containers; Vercel for internal web shell where appropriate | Separates stateless services from persistent stores and supports controlled releases and rollback. |

## How MelodyMind maps to this

| Stateless (replaceable) | Persistent (own lifecycle) |
|---|---|
| `melodymind-api` container (FastAPI + built React dashboard, model baked in) | **PostgreSQL**: memories, chats, songs, Spotify tokens + OAuth state (use a managed DB in prod) |
| `melodymind-worker` (same image, 1 replica, runs the Spotify auto-sync loop) | **Chroma** server with its own volume (derived from Postgres; `docker compose exec api python rebuild_index.py` can recreate it) |

## Run with Docker Compose
```bash
cp .env.example .env        # fill GROQ_* / SPOTIFY_* / POSTGRES_PASSWORD
docker compose up --build   # http://localhost:8000
```
Set `SPOTIFY_REDIRECT_URI=http://127.0.0.1:8000/api/spotify/callback` (must match the Spotify dashboard).

## Kubernetes (managed cluster)
1. CI (`.github/workflows/ci.yml`) pushes `melodymind-api:<git-sha>` and `melodymind-chroma:<git-sha>` to GHCR.
2. Create the secret (see `k8s/secret.example.yaml`), edit `k8s/configmap.yaml`, `k8s/ingress.yaml` (host) and `k8s/kustomization.yaml` (OWNER + tag).
3. `kubectl apply -k k8s`

**Release:** bump the tag in `kustomization.yaml`, `kubectl apply -k k8s`, watch `kubectl -n melodymind rollout status deploy/melodymind-api`.
Rolling update with `maxUnavailable: 0`; pods only get traffic once `/health/ready` (Postgres + Chroma reachable) passes.

**Rollback:** `kubectl -n melodymind rollout undo deploy/melodymind-api` (or re-apply the previous SHA).

## Vercel (optional web shell)
Deploy `frontend/` to Vercel with env `VITE_API_URL=https://<your-api-host>`; on the API set
`CORS_ORIGINS=https://<vercel-domain>` and `FRONTEND_URL=https://<vercel-domain>` (so the Spotify callback returns to the shell).
Without Vercel, leave `VITE_API_URL` empty: the API serves the dashboard itself (same origin).

## New environment variables
`CORS_ORIGINS`, `FRONTEND_URL`, `ENABLE_SPOTIFY_AUTO_SYNC`, `CHROMA_HOST`, `CHROMA_PORT`, `CHROMA_PATH`.
Defaults keep the old local behaviour (local Chroma folder, sync on, localhost CORS).

## Notes
- Never bake `.env` into an image or commit it (`.dockerignore` excludes it). If it was ever shared or pushed, rotate the Groq/Spotify keys and DB password.
- Tables are created at startup (`create_all`); schema changes later need a migration tool (e.g. Alembic) for safe rollbacks.
- Chroma server data is not migrated from your local `chroma_db/`; run `docker compose exec api python rebuild_index.py` (or the app's reindex) against the new server.
