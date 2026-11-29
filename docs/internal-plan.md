# Plan: bring Wishly internal

Written 2026-11-29. Status: **planned, nothing moved yet.** Wishly stays public until this is done.

The goal is the "internal app" row of the app standard (homek8s `docs/app-standard.md`): one image at
`https://wishly.ui.gavinf.com`, reached through Caddy → Traefik on the LAN and tailnet, with nothing exposed
to the internet. easydocs and homecloud made the same move (2026-11-28/29); this follows them.

## Today vs. after

| Piece | Today | After |
|---|---|---|
| Pages | `wishly-prod` Worker (static assets) on `wishly.dev` | served by the API's image at `/` |
| API | `api.wishly.dev` → Cloudflare Tunnel → 3 × cloudflared → 3 × `wishly-api` | `wishly.ui.gavinf.com/v1` → Caddy → Traefik → 1 × `wishly` |
| Origins | two (`wishly.dev`, `api.wishly.dev`), so CORS | one, so no CORS |
| Replicas | 3, RollingUpdate, PDBs, 60s tolerations | 1, Recreate, 30s tolerations (the standard) |
| Scheduler | runs in all 3 pods; the `sends` key lets one claim win | runs in the one pod |
| Auth | email + password sessions, token in localStorage | unchanged (see "Decisions") |
| Email | Resend, from `reminders@wishly.dev` | **unchanged**: outbound only, needs no inbound exposure |
| Cloudflare | tunnel, `api` DNS record, Worker + custom domain, Access policy, `www` redirect rule | only the `wishly.dev` zone's email records (Resend SPF/DKIM/return path) |
| Terraform | tunnel + DNS (`infra/terraform`) | nothing; the directory is deleted after `terraform destroy` |

## What stays and why

- **The `wishly.dev` domain and zone.** Resend sends as `reminders@wishly.dev`, and its SPF/DKIM records live in
  that zone. Delete the zone, or let the domain lapse, and every reminder lands in spam or bounces. Keep the
  registration renewing. Only the web records go.
- **The 9am scheduler and its retry logic.** With one pod and `Recreate`, a deploy is a few seconds of downtime.
  The scheduler ticks every 15 minutes and retries anything unsent until midnight Eastern, so a deploy or a node
  failure during the 9:00 tick delays a reminder by at most 15 minutes plus the reschedule. It doesn't lose it.
  That was the reason for the exception (3 replicas, always up), and it doesn't hold once nobody outside the
  tailnet depends on it.
- **Postgres** on `postgres.ad.gavinf.com`, the `wishly` role and the schema: untouched.

## Decisions to make before starting

1. **Who has an account?** `SELECT email, created FROM users;` as `wishly`. Anyone who isn't on the tailnet
   loses the web UI. Their reminders keep arriving (the scheduler doesn't care where the UI is), but they can't
   add or change events. If that's only me, go ahead. If not, tell them first, or add them to the tailnet
   (Tailscale share or invite).
2. **Keep the sign-in?** The recommendation is **keep it**. Email + password is part of what Wishly demonstrates,
   it already works, and accounts map to the inboxes reminders go to. The alternative is easydocs-style profiles
   (pick a name, no password). That's less code, but anyone on the tailnet could read and edit anyone's events.
   Either way, `WISHLY_SIGNUP_ENABLED` stays `false`.
3. **`/v1` stays the API prefix.** The standard says `/api`, but every frontend call and test uses `/v1`. Moving
   it is churn with no benefit. The SPA fallback just has to skip `/v1`, `/healthz` and `/readyz`.

## The plan

Least risk first. The code can ship and run in the cluster before the cutover, while the public site keeps
working. Each step is its own commit, and is done when its check passes.

### 1. One image (no user-visible change)

- [ ] Root `Dockerfile`, nextup's shape: stage 1 `node:22-slim` runs `npm ci && npm run build` in `frontend/`
      with `VITE_API_BASE_URL=/v1`. Stage 2 is today's `backend/Dockerfile`, plus `COPY --from=web
      /web/dist /app/web-dist` and `ENV WISHLY_WEB_DIST=/app/web-dist`.
- [ ] `backend/src/wishly/main.py`: after the routers, serve `WISHLY_WEB_DIST` if it's set. A request for a file
      that exists gets that file (`/assets/*` with `Cache-Control: public, max-age=31536000, immutable`). Anything
      else not under `/v1`, `/healthz` or `/readyz` gets `index.html` with `no-cache` (SPA fallback for
      `/app/history` and other deep links). nextup's `web.py` is the reference.
- [ ] Tests: `/` and a deep link return the page; `/v1/...` 404s stay JSON; `/assets/x.js` has the immutable
      header.
- [ ] CI (`.github/workflows/api.yml`): build context `.`, trigger on `frontend/**` and `Dockerfile` too. The
      image name stays `ghcr.io/gavinfancher/wishly` (already public).
- **Check:** `docker run` the image with `WISHLY_DATABASE_URL` pointed at a local Postgres, open
  http://localhost:8000, sign in, and a hard refresh on `/app/history` doesn't 404.

### 2. Internal route alongside the public one (no user-visible change)

- [ ] `deploy/k8s/ingress.yaml`: host `wishly.ui.gavinf.com` → Service `wishly-api`, port `http` (copy
      easydocs'). Add it to `kustomization.yaml`.
- [ ] `networkpolicy.yaml`: allow Traefik (`kube-system`, `app.kubernetes.io/name: traefik`) **and** cloudflared,
      for now.
- [ ] `WISHLY_CORS_ORIGINS` doesn't matter for the `.ui` origin (same-origin requests need no CORS); leave it.
- **Check:** https://wishly.ui.gavinf.com loads from a tailnet device, sign in works, and adding an event there
  shows up on wishly.dev (same database). `curl https://api.wishly.dev/readyz` still answers.

### 3. Cutover (a minute of downtime; not between 9:00 and 9:30 Eastern)

- [ ] `api.yaml`: `replicas: 1`, `strategy: { type: Recreate }`, tolerations 30s; delete the API's
      PodDisruptionBudget (a PDB with `minAvailable: 1` on one replica blocks node drains).
- [ ] Delete `deploy/k8s/cloudflared.yaml` and drop it from `kustomization.yaml`. Argo prunes the 3 connectors
      and their PDB.
- [ ] `networkpolicy.yaml`: Traefik only.
- [ ] Push. Argo applies it; `api.wishly.dev` starts returning 530 (no connector).
- [ ] `wrangler delete --name wishly-prod`: removes the Worker and its `wishly.dev` custom domain.
- [ ] Cloudflare dashboard, `wishly.dev` zone: delete the Access application on `wishly.dev` and the `www`
      redirect rule. **Leave every MX/TXT/CNAME record Resend uses.**
- **Check:**
  - `kubectl -n wishly get pods` shows one `wishly-api`, no cloudflared.
  - https://wishly.ui.gavinf.com: sign in (the token was per-origin, so this is a fresh sign-in), list events,
    and send a test reminder (the "send test" button), which arrives.
  - `curl -sI https://wishly.dev` and `https://api.wishly.dev` fail from off the tailnet.
  - The next morning: `kubectl -n wishly logs deploy/wishly-api | grep "scheduled send"` shows the 9:00 run.
- **Back out:** revert the cutover commit (Argo brings cloudflared back, and the tunnel still exists), then
  `npm run deploy` in `frontend/` to restore the Worker.

### 4. Cleanup (a week later)

- [ ] `terraform -chdir=infra/terraform destroy`: the tunnel and the `api` DNS record. Then delete
      `infra/terraform/`. The state bucket can go too if nothing else uses it (homecloud's and easydocs' state
      share it; check first).
- [ ] Infisical (`wishly-tg-hh`, prod): delete `TUNNEL_TOKEN` and `WISHLY_CORS_ORIGINS`. Drop the CORS middleware
      and the `cors_origins` setting from the API.
- [ ] Delete `frontend/wrangler.toml` and the Workers Builds project, if one is connected.
- [ ] Docs: README ("How the pieces connect", steps 3, 5–7, teardown), `docs/infrastructure.md` (diagram, the
      paths, secrets table, failure table: "Cluster or home network down" no longer shows a Cloudflare error,
      and "A worker node dies" becomes ~70s of downtime), `AGENTS.md`'s tech stack.
- [ ] homek8s `docs/app-standard.md`: remove the wishly exception and mark the table row done.
- [ ] homelab `dash`: Wishly's card to `https://wishly.ui.gavinf.com`, no `public` tag; `dash/deploy.sh`.
- [ ] Portfolio (`website/src/content/projects/wishly.md`): it describes the tunnel. Reword to "runs on my
      tailnet", and note that the live demo isn't public.

## What's lost

- **Anyone off the tailnet** can't open Wishly. Reminders still reach them by email.
- **A public demo.** Recruiters can't click through to a live app. The portfolio write-up, the repo and
  screenshots have to carry it.
- **Edge caching and uptime of the pages.** The UI is down whenever the homelab is. The API already was.
