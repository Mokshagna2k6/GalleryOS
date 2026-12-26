# Deploying

Every merge to `main` deploys to **staging** from GitHub Actions (`.github/workflows/ci.yml`), once the
tests pass, in this order:

1. `migrate`: `supabase db push` applies new migrations to the staging database.
2. `api`: `railway up` builds `apps/api/Dockerfile` and deploys it to Railway (Singapore).
3. `web`: Vercel builds `apps/web` and deploys it (functions in `bom1`, Mumbai).

The database goes first, so new code never runs against an old schema. Migrations must still be safe for the
version of the code already running (bible §36: expand, then contract). Production comes later, from a tagged
release, when the first pilot gallery is ready.

Deploys run from Actions, not from the platforms' own GitHub apps, so the order above holds and the platforms
need no access to the repository.

## One-time setup for an environment

### Supabase (Mumbai)

1. Create the project in region `ap-south-1`, for example `galleryos-staging`.
2. In the SQL editor, create the API's login role (`docs/runbooks/database-roles.md`).
3. Settings, Data API: turn it off, or remove `public` from the exposed schemas (ADR 0002).
4. Authentication, Sign In / Providers: keep anonymous sign-ins off. URL configuration: set the site URL to
   the web app's address.
5. Check that `https://<ref>.supabase.co/auth/v1/.well-known/jwks.json` lists a key. The API only accepts
   tokens it can check against this list. If it is empty, switch the project to asymmetric JWT signing keys
   (Settings, JWT Keys).

### Railway (Singapore)

Project `galleryos`, environment `staging`, an empty service `api`, with these settings:

| Setting | Value |
|---|---|
| Region | `asia-southeast1-eqsg3a`, 1 replica |
| Dockerfile path | `apps/api/Dockerfile` |
| Healthcheck path | `/health` |
| Public domain | generate one |

Variables on `api`:

| Variable | Value |
|---|---|
| `DATABASE_URL` | transaction pooler, port 6543, user `gallery_api.<ref>` |
| `SUPABASE_URL` | `https://<ref>.supabase.co` |
| `PUBLIC_WEB_URL` | the web app's address |
| `NFC_MASTER_KEY` | 64 hex characters, made for this environment only |

Railway sets `PORT`; the API listens on it.

### Vercel

Project with root directory `apps/web`. Variables for the Production target (which is staging until production
exists):

| Variable | Value |
|---|---|
| `API_URL` | the Railway domain of `api`, with `https://` |
| `SITE_URL` | the web app's own address; tags are written with it |

### GitHub

In repository settings, Environments, create `staging` with:

| Kind | Name | Value |
|---|---|---|
| secret | `SUPABASE_DB_URL` | session pooler URL, port 5432, user `postgres.<ref>`, for migrations |
| secret | `RAILWAY_TOKEN` | a Railway project token for `staging` |
| secret | `VERCEL_TOKEN` | a Vercel access token |
| variable | `VERCEL_ORG_ID` | from `.vercel/project.json` after `vercel link` |
| variable | `VERCEL_PROJECT_ID` | the same file |

## Checking a deploy

- `https://<api domain>/health` answers `{"status":"ok"}`.
- `https://<web domain>/s/ZZZZ9999` shows the not-found page, which means the web app reached the API.
- The Actions run for the merge shows `migrate`, `api` and `web` green.

## Rolling back

- Web: Vercel, Deployments, promote the previous deployment.
- API: Railway, Deployments, redeploy the previous one.
- Database: migrations are not rolled back. Write a new migration that undoes the change. To restore data, use
  point-in-time recovery (runbook to follow).
