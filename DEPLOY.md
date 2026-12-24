# Deploying SecTube to the VPS

How the production deployment works. Read `docker-compose.prod.yml`'s own header comment too.

## How it works

Three separate GitHub Actions workflows, each doing one thing, not a single chained pipeline:

1. **`.github/workflows/ci.yml`**: lint, test. This is the only one that runs automatically, on every push and PR.
2. **`.github/workflows/docker-build.yml`**: builds service images and pushes them to GHCR (`ghcr.io/maltoishere/sectube-*`). Manual trigger only (Actions tab -> this workflow -> "Run workflow"); pushing code does not build or push images by itself. Has a **`service` input** (`all` / `backend` / `frontend`), defaulting to `all`: pick one to build and push just that image instead of both, e.g. only `frontend` changed, no reason to also rebuild `backend`.
3. **`.github/workflows/docker-deploy.yml`**: SSHes into the VPS as the `deploy` user (a dedicated key, scoped to just that user, not root), pulls and restarts containers, all from `/var/www/sectube`. Also manual trigger only, and never chained after a build finishes. The VPS never builds anything itself, and there's no source checkout or sync step: it only ever pulls whatever's currently tagged `:latest` on GHCR. Has the same **`service` input** as `docker-build.yml`, scoping `pull`/`up -d` to just that one container. Routine changes need nothing more than running this workflow; manually SSHing in is only for one-off VPS administration (the one-time setup below, troubleshooting, and the rollback escape hatch at the bottom).

There is no `mongodb` service anywhere in this stack: SecTube connects to a remote MongoDB Atlas cluster via `MONGODB_URI` in `.env`, not a database container this repo runs or provisions.

nginx (already running on the VPS for `app`/`blink`/`decrity`/`monitor`) routes `app.malto.icu` to the `frontend` container (`127.0.0.1:8080`) — this block already exists and needs no changes. `backend`'s HTTP port stays bound to `127.0.0.1`, not reachable from outside the host; its RTMP port (`1935`) is bound to all interfaces since streamers' OBS needs to reach it directly from the internet.

This matches the VPS's existing convention: Docker containers reverse-proxied through nginx, one shared `malto.icu` origin TLS cert (Cloudflare in front), `/var/www/<app>` owned by the `deploy` user.

## Current state (as found 2026-12-24) and migration still needed

SecTube is already live at `app.malto.icu`, but deployed the old way this doc is meant to replace: a full `git clone` of this repo at `/root/SecTube`, owned by `root`, built and run in place with `docker compose up --build` from the checked-in (not `.prod`) `docker-compose.yml`. nginx already points at the right port (`127.0.0.1:8080`) so no nginx/DNS change is needed — only the migration steps below:

- [ ] Run `docker-build.yml` once (`service: all`) to publish the first `sectube-backend`/`sectube-frontend` images to GHCR, and make both GHCR packages public.
- [ ] Create `/var/www/sectube/`, owned by `deploy`, holding `docker-compose.prod.yml` and a `deploy`-owned `.env` (`chmod 600`) built from `.env.docker` — copy the real `JWT_SECRET`, `MONGODB_URI` (the existing Atlas connection string), and any other secrets currently in `/root/SecTube/backend/.env` on the VPS, since that's the live configuration already proven to work. Do **not** reuse this repo's own local-dev `.env` values.
- [ ] Generate one more dedicated ed25519 keypair (`github-actions-sectube-deploy`, following the naming already used for `github-actions-deploy`/`github-actions-decrity-deploy`/`github-actions-draw-deploy`), add its public half to `deploy@`'s `authorized_keys`, and store the private half as this repo's `VPS_SSH_KEY` secret, alongside `VPS_HOST=178.104.224.137` and `VPS_USER=deploy`.
- [ ] Bring up `docker compose -f docker-compose.prod.yml up -d` from `/var/www/sectube` and confirm `app.malto.icu` still serves correctly from the new containers.
- [ ] Stop and remove the old `sectube-backend-1`/`sectube-frontend-1` containers and volumes from `/root/SecTube`, then delete that checkout — the whole point of this migration is no full source checkout on the VPS.

## Deploying (once migrated)

1. When you want new images built, run `docker-build.yml` manually: Actions tab -> "Build and push Docker images" -> "Run workflow", pick `service` (default `all`). Check the run for status and the per-image summary (status, image reference, tag, digest).
2. When you're ready to actually put those images live, separately run `docker-deploy.yml`: Actions tab -> "Deploy to VPS" -> "Run workflow", pick `service` again (independent of what you picked for the build, though normally the same). That's it, no local command needed.

`pull` fetches whatever's newly tagged `:latest` for each image; `up -d` recreates only the containers whose image actually changed, leaving the rest running undisturbed.

If you'd rather run it by hand instead of through Actions, the equivalent manual command is:

```bash
ssh -i "C:\Users\Mohamed AIT OUAARAB\.ssh\id_ed25519_hetzner" root@178.104.224.137
cd /var/www/sectube
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml ps
```

To scope this to one service instead of both, same as the `service` input does, just name it on the `pull`/`up -d` lines: `docker compose -f docker-compose.prod.yml pull frontend` / `... up -d frontend`.

## Not done yet

- Only `frontend` has a public nginx route. `backend`'s HTTP API stays internal (reached only via `frontend`'s own nginx reverse-proxy inside the Docker network) until there's a reason to expose it directly.
- No rollback tooling yet: each image is also tagged with its git SHA (visible in the build summary), so a manual rollback is possible by editing `docker-compose.prod.yml`'s tag and re-running `deploy`, but nothing automates this yet.
