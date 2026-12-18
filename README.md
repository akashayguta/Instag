# flash — Instagram → Gmail availability hunter (Render worker)

Single-file long-running Telegram worker (`l.py`), taken from `/root/l.py` and wired for non-interactive Render hosting.

## What it does

- Picks random Instagram user IDs, fetches profiles through Instagram's GraphQL endpoint.
- Keeps profiles with at least `MIN_FOLLOWERS` followers, builds `{username}@gmail.com`, checks whether Instagram reports the email as already used.
- Checks Gmail username availability through the Google signup flow (background `tl.txt` token refresher).
- On a hit: prints the hit slip and sends it to Telegram (`TG_CHAT_ID` / `TG_BOT_TOKEN`), plus appends to `hits.txt`.

## Telegram config (already baked in)

| Setting | Default |
| --- | --- |
| `TG_CHAT_ID` | `6021047784` |
| `TG_BOT_TOKEN` | `8520299784:AAG2RwP9VTRQAqdgO4rZQKupRzN0dspzZsQ` |

Both can be overridden with Render env vars. No `input()` prompts — starts straight away.

## Render deployment (8 CPU / 16 GB or bigger)

This folder is a Render Blueprint (`render.yaml`) for a **background worker** (`type: worker`, no HTTP port/health check needed):

- Build command: `pip install -r requirements.txt`
- Start command: `python -u l.py`
- Python: `3.11.9` (via `PYTHON_VERSION`)
- Compute plan: **`8c-16g`** → 8 CPU, 16 GB RAM, **$300/month** compute
- Region: `singapore` (change to `oregon`, `ohio`, `virginia`, or `frankfurt` if preferred)
- Instances: `1`

Deploy either by connecting the repo containing this folder and letting Render read `render.yaml`, or manually: **New → Background Worker**, root directory `flash` (if monorepo), build/start commands above, then pick the compute plan.

### Bigger plans (edit `plan:` in `render.yaml`)

| Plan ID | CPU | RAM | Price (compute) |
| --- | --- | --- | --- |
| `8c-16g` | 8 | 16 GB | $300/mo |
| `8c-32g` | 8 | 32 GB | $450/mo |
| `8c-64g` | 8 | 64 GB | $1,000/mo |
| `12c-24g` | 12 | 24 GB | $450/mo |
| `12c-48g` | 12 | 48 GB | $800/mo |
| `12c-96g` | 12 | 96 GB | $1,500/mo |

Workspace tier: **Hobby** ($0/mo + compute) is enough for this single worker. **Pro** ($25/mo) only adds autoscaling/team features you don't need for `numInstances: 1`; **Scale** ($499/mo) is only for multi-workspace/governance. Background workers have no free compute tier — the cheapest worker is `0.5c-512mb` at $7/mo.

## Environment variables

| Var | Default | Meaning |
| --- | --- | --- |
| `TG_CHAT_ID` | `6021047784` | Telegram chat that receives hit slips |
| `TG_BOT_TOKEN` | `8520299784:...` (set in `render.yaml`) | Bot that delivers hits |
| `THREADS` | `80` | Worker threads (raise for 8+ CPU, e.g. `160`–`300`) |
| `MIN_FOLLOWERS` | `5` | Minimum follower count to process a profile |
| `TL_FILE` | `./tl.txt` | Google token cache path (optional, e.g. on a mounted disk) |
| `HITS_FILE` | `./hits.txt` | Hits log path (optional, e.g. on a mounted disk) |
| `PYTHON_VERSION` | `3.11.9` | Render Python runtime pin |

## Files

- `l.py` — worker script (non-interactive config, env-overridable threads, FLASH branding, Telegram error logging).
- `requirements.txt` — `requests`, `httpx[http2]`, `user_agent`.
- `render.yaml` — Render Blueprint (worker, `8c-16g`).
- `Procfile` — `worker: python -u l.py`.
- `.gitignore` — excludes runtime files.

## Runtime notes

- `tl.txt` is written next to `l.py` by the Google token refresher thread (created automatically).
- `hits.txt` gets plain-text copies of hits. Render's disk is ephemeral, so `hits.txt` resets on redeploy; Telegram is the durable channel. Attach a Render persistent disk (e.g. mount `/data`) and set `HITS_FILE=/data/hits.txt` + `TL_FILE=/data/tl.txt` if you need file persistence.
- Local quick run: `pip install -r requirements.txt && THREADS=80 python -u l.py`.
