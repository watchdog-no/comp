# Watchdog's CompAI install

This fork (`watchdog-no/comp`) runs Watchdog's internal compliance platform. Everything
Watchdog-specific lives in this `watchdog/` directory so that pulling upstream is a clean merge.

## Layout

Railway project `compai` in the Watchdog workspace, region EU West.

| Service                  | Hostname                                                | Dockerfile                                                  | Notes                                           |
| ------------------------ | ------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------- |
| `app` (`apps/app`)       | `comp.watchdog.no`                                      | `watchdog/Dockerfile.app`                                   | health `/api/health`, `PORT=3000`               |
| `portal` (`apps/portal`) | `portal.comp.watchdog.no`                               | `watchdog/Dockerfile.portal`                                | health `/`, `PORT=3000`                         |
| `api` (`apps/api`)       | `api.comp.watchdog.no`                                  | `apps/api/Dockerfile.multistage` (upstream, one added line) | health `/v1/health`, pre-deploy runs migrations |
| `backup`                 | –                                                       | `watchdog/Dockerfile.backup`                                | cron, nightly `pg_dump` to R2                   |
| `Postgres`               | private network, plus a TCP proxy for Trigger.dev tasks | Railway Postgres 18                                         | volume in EU West                               |

Service settings (Dockerfile path, watch paths, health check, pre-deploy command, region) are set
on the Railway services, not in the repository: Railway has deprecated `railway.json`.

Background jobs run on Trigger.dev cloud in two projects in the Watchdog org: `CompAI App`
(`proj_hmbcsehxzjnapaottxsu`) and `CompAI API` (`proj_csjyfjqtuiyxbznqaohk`). Files are in
Cloudflare R2 (EU), buckets `watchdog-comp-prod-*`. Secrets are kept in GCP Secret Manager as
`watchdog-comp-prod-*` and copied into Railway and Trigger.dev variables.

The API and portal sit under `comp.watchdog.no` so the session cookie can be scoped to
`comp.watchdog.no` (`AUTH_COOKIE_DOMAIN`) instead of all of `watchdog.no`. `trust.watchdog.no` is
the public trust page (`TRUST_APP_URL`).

## Updating from upstream

1. Sync the fork: GitHub's "Sync fork" button on `main`, or `git fetch upstream && git merge upstream/main && git push`.
   Always merge; never rebase or squash upstream history.
2. Railway builds and deploys the services from `main`. The API's pre-deploy command applies
   database migrations first; if it or a health check fails, the previous version keeps running.
3. Trigger.dev deploys both task projects from the same push. If that ever has to be done by hand,
   deploy both: task code, shared packages, the Trigger config and its build extensions all end up
   in the task image, so there is no safe subset to skip.

If a Railway build fails after a sync, compare `watchdog/Dockerfile.app` and
`watchdog/Dockerfile.portal` with how upstream builds (root `Dockerfile`, `apps/*/package.json`
`build:docker`). GitHub Actions is enabled for the fork's PR security-regression checks.
Upstream deployment, publishing, release, and automatic-PR workflows remain individually disabled;
Railway and Trigger.dev deploy through their own GitHub integrations.

Check that our changes are still separate: `git diff upstream/main --stat` should list only
`watchdog/` and the files under "Changes to upstream files".

## Deploying the Trigger.dev tasks

Each Trigger.dev project is connected to this repository through Trigger.dev's GitHub integration
and deploys on push to `main` (project → Settings → Git):

| Setting             | CompAI API                                       | CompAI App                         |
| ------------------- | ------------------------------------------------ | ---------------------------------- |
| Production branch   | `main`                                           | `main`                             |
| Trigger config file | `apps/api/trigger.config.ts`                     | `apps/app/trigger.config.ts`       |
| Install command     | `bun install --frozen-lockfile --ignore-scripts` | same                               |
| Pre-build command   | `watchdog/trigger-prebuild.sh api`               | `watchdog/trigger-prebuild.sh app` |

By hand, from a checkout with `bun install` done and `TRIGGER_ACCESS_TOKEN` set
(`--project-ref` overrides the project hard-coded in upstream's `trigger.config.ts`):

```bash
watchdog/trigger-prebuild.sh api && (cd apps/api && bunx trigger.dev@4.7.7 deploy --project-ref proj_csjyfjqtuiyxbznqaohk)
watchdog/trigger-prebuild.sh app && (cd apps/app && bunx trigger.dev@4.7.7 deploy --project-ref proj_hmbcsehxzjnapaottxsu)
```

Use the `trigger.dev` version pinned in `apps/*/package.json`. Each project has its own
environment variables in Trigger.dev (same values as the matching Railway service, with the
database's public proxy URL). The app project cannot be indexed without them.

Each Trigger.dev CLI version pins the base image of its runtimes: with 4.7.7, `runtime: 'node-22'`
runs Node 22.23.4. A Node security release therefore means bumping `trigger.dev` and every
`@trigger.dev/*` package together, then redeploying both projects. Existing deployments keep their
old image until then.

Database TLS from the tasks: Railway Postgres presents a certificate signed by its own root CA
(`watchdog/railway-postgres-root-ca.crt`, valid until 2028-12-30). The API task project has
`DATABASE_CA_CERT` set to that certificate, so API tasks verify the server against exactly that
CA. Relying on `NODE_EXTRA_CA_CERTS` (what upstream's CA-bundle build extension sets) does not
work: Trigger.dev task processes do not pick it up, and every task that touched the database
failed with "self-signed certificate in certificate chain". The app task project still runs with
`PRISMA_ALLOW_INSECURE_TLS=1` (encrypted, server not verified). If Railway regenerates the
certificate, fetch the new root, update the file and the variable.

## Changes to upstream files

Each is one commit of its own. The two auth changes are inert unless their variable is set.

| Change                                                                                                                                | Files                                                                             | Variable                     | Upstream PR                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------- |
| Restrict sign-up to allowed email domains or invited emails                                                                           | `apps/api/src/auth/auth.server.ts`, `apps/api/src/auth/signup-policy.ts` (+ spec) | `AUTH_ALLOWED_EMAIL_DOMAINS` | not opened yet                                                |
| Configurable session cookie domain                                                                                                    | `apps/api/src/auth/auth.server.ts`                                                | `AUTH_COOKIE_DOMAIN`         | not opened yet                                                |
| Verify the database against an explicit CA                                                                                            | `apps/api/prisma/client.ts`                                                       | `DATABASE_CA_CERT`           | not opened yet                                                |
| Ship the SoA seed config in the API image (Statement of Applicability setup 500s without it)                                          | `apps/api/Dockerfile.multistage`                                                  | –                            | not opened yet                                                |
| Current AI models, no `temperature` (Sonnet 5.5, Opus 5.5, Gemini 3.8 flash, gpt-6.1-sol, gpt-6-luna; Groq calls moved to gpt-6-luna) | 27 files under `apps/app/src` and `apps/api/src`                                  | –                            | not for upstream; re-apply after syncs that touch these lines |
| October 2026 security releases (below)                                                                                                | `package.json` files, `bun.lock`, `.github/`, the API Dockerfile, one test        | –                            | Node pin is upstream #3599; keep the higher versions on syncs |
| Hash stored magic-link tokens (defense in depth)                                                                                      | `apps/api/src/auth/auth.server.ts`                                                | –                            | retained with upstream 1.7.7                                  |
| November 2026 MCP server advisories (below)                                                                                           | `apps/mcp-server/package.json`, `apps/mcp-server/package-lock.json`               | –                            | keep the higher versions on syncs                             |

The October 2026 security releases (Node, Bun and undici CVEs, Next.js remote code execution
advisories) moved runtimes and dependencies to patched versions: Node 22.23.4 in every image,
Bun 1.4.4 (`packageManager`, CI and the build images), Trigger.dev 4.7.7, Next.js 16.4.2, Sentry
10.76.2, sharp 0.35.5 and patched transitive versions in `bun.lock`. The API Dockerfile now copies
`bunfig.toml` so Bun 1.4 keeps the hoisted `node_modules` layout its later stages rely on, and
`apps/app/src/lib/image-security.test.ts` stubs the preview props that Next 16.4 reads separately.
When a sync conflicts in `bun.lock` or these versions, keep the higher version and run
`bun audit --prod` before merging.

The same change moved every direct dependency in every workspace to the newest release of its
current major (0.x: same minor), with these compatibility constraints:

- `better-auth` and its MCP/OAuth plugins now use upstream 1.7.7. Additive OAuth
  tables and Microsoft account aliases preserve existing clients and linked users;
  outstanding hashed 1.6 magic links are adopted at verification. Keep token hashing
  as defense in depth and preserve Watchdog's sign-up and cookie-domain settings.
- `@browserbasehq/sdk` stays on 2.6.0: later 2.x versions drop `browserSettings.fingerprint`, which
  the API and app session code pass.
- `@tiptap/*` now uses upstream 3.30.5 in lockstep. Upstream forwards the suggestion
  callback's `AbortSignal`, removing the previous compatibility hold.

The November 2026 MCP server advisories moved `apps/mcp-server` (its own npm lockfile, outside the
Bun workspace) to `@modelcontextprotocol/sdk` 1.32.2, which brings `@hono/node-server` 2.x through
the SDK's own range, and to patched transitive versions. Its `hono` and `fast-uri` overrides are
caret ranges so npm cannot jump to a new major, and a `tmp` override replaces the 0.0.x copy under
`external-editor`.

`bun.lock` must stay `"lockfileVersion": 1` and install with Bun 1.3.3, which Trigger.dev's build
uses. Keep `overrides` flat (a nested override switches the lockfile to version 3), and after
changing dependencies with a newer Bun run `npx -y bun@1.3.3 install --lockfile-only` and check
`npx -y bun@1.3.3 install --frozen-lockfile --dry-run`. The Prisma `version` in both
`trigger.config.ts` files must match the `prisma` package version.

## Access

Sign-up is limited to `@watchdog.no` addresses and to emails with a pending invitation. Staff are
added under People with the employee role, which sends no email unless the portal invite is ticked. To let an
auditor in, invite their email under People with the auditor role; nobody else at their firm can
create an account.

## Build notes

- `next build` inlines `NEXT_PUBLIC_*` values, so they are Docker build args. Railway passes a
  service variable to the build for each `ARG` the Dockerfile declares. Changing one needs a rebuild.
- Our Dockerfiles switch off the type check inside `next build` (it needs more than 8 GB). Upstream
  CI type-checks the same commits.
- Migrations: the API service's pre-deploy command, run inside the API image:
  `sh -c "cd /app/packages/db && node /app/node_modules/prisma/build/index.js migrate deploy 2>&1"`.
  Without the explicit `sh -c` it fails with no log output.
- Seeding (frameworks and controls) is a one-off, run from a checkout:
  `cd packages/db && DATABASE_URL=<public url> bun prisma/seed/seed.ts`.

## Variables that are easy to get wrong

- `NODE_EXTRA_CA_CERTS=` (empty) and `PRISMA_ALLOW_INSECURE_TLS=1` on the API: the image ships an
  AWS RDS CA bundle and would otherwise reject Railway Postgres' self-signed certificate.
  `PRISMA_ALLOW_INSECURE_TLS=1` is also needed on the app and portal.
- `ENCRYPTION_KEY` encrypts stored integration credentials. Losing it makes them unreadable.
- `AUTH_TRUSTED_ORIGINS` replaces the built-in list; it must name the app, portal and trust page origins.
- `MACED_API_KEY=mc_dev_disabled`: the API refuses to start without a key of that shape, although
  we do not use the pentest module.
- `TRUST_APP_URL` must be set in production or the API does not start.
- `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` (Upstash database `compai-prod`,
  eu-central-1) are required in practice: the setup flow keeps its session in Redis and returns 500
  without it. `MOCK_REDIS=true` is not a substitute; it causes a redirect loop on `/setup`.
- `UPSTASH_VECTOR_REST_URL` / `UPSTASH_VECTOR_REST_TOKEN` (Upstash Vector index `compai-prod`,
  eu-west-1, 1536 dimensions, cosine): onboarding's step that links risks and vendors to controls
  fails without it. Needed on the app, the API and both Trigger.dev projects.
- `GOOGLE_GENERATIVE_AI_API_KEY` (Google Gemini API): onboarding and suggestion ranking
- `ANTHROPIC_API_KEY` (Anthropic API): policy refinement and existing Claude features
- `FIRECRAWL_API_KEY`: vendor website research and auditor content generation.
- `PORT=3000` on the app and portal: Railway otherwise injects its own port and the domain returns 502.

## Integrations

The open-source code ships nine integrations: AWS, Azure, GCP, GitHub, GitHub App, Google
Workspace, Vercel, Rippling and Aikido. The several hundred others in Comp's hosted product are
definitions in their database and are not in this repository.

An OAuth integration shows "Coming Soon" until its OAuth app credentials are registered under
Admin -> Integrations, which needs a platform admin (`User.role = 'admin'` in the database). The
callback URL for every provider is `https://api.comp.watchdog.no/v1/integrations/oauth/callback`.

| Integration           | OAuth app                                                                                                         | Notes                                                                                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub                | OAuth App "Watchdog CompAI" in the `watchdog-no` org                                                              | "Expire user access tokens" off: the integration does not refresh tokens. Use the GitHub card, not GitHub App (its install link is hard-coded to Comp's own app). |
| Google Workspace, GCP | One web OAuth client "Watchdog CompAI" in the Watchdog Google Cloud project                                       | Workspace must be connected by a Workspace admin. User filter: include only `@watchdog.no`.                                                                       |
| Vercel                | Integration `watchdog-compai` in the Vercel Integrations Console, unlisted, read-only on deployments and projects | Must be a classic integration. A "Sign in with Vercel" app (Settings -> Apps) only offers identity scopes and its install URL 404s.                               |

## Backups and monitoring

The `backup` service runs at 02:00 UTC, writes `postgres/compai-<timestamp>.dump` (custom format)
to `watchdog-comp-prod-backups` and pings a Better Stack heartbeat. A lifecycle rule on the bucket
deletes dumps after 30 days. Restore with `pg_restore --no-owner --dbname=<url> <file>`.
Better Stack has uptime monitors for the three health endpoints.

## Deliberately off

Unset, and what enables each: Stripe billing (`STRIPE_*`), PostHog, Novu, Dub, Browserbase, Fleet device agent
(its per-organization label task fails on every new organization, which is harmless),
background checks, hosted MCP (`GRAM_*`), pentests (real `MACED_API_KEY`), custom trust-page
domains (`VERCEL_*`, `TRUST_PORTAL_PROJECT_ID`).

Known gaps on R2: a few API paths build their S3 client without `APP_AWS_ENDPOINT`
(knowledge-base and questionnaire processing, policy PDF handling in `policies.controller.ts`,
the device agent download). They will fail until fixed upstream; core evidence uploads use the
shared client and work.

### Direct AI provider rollout

The app calls Google Gemini and Anthropic directly through the AI SDK. Vercel AI
Gateway credentials and `AI_GATEWAY_BASE_URL` are no longer used.

Before deploying this change, store `GOOGLE_GENERATIVE_AI_API_KEY` in Google Secret
Manager and provision it on the Railway app service and the CompAI App Trigger.dev
production environment. Keep `ANTHROPIC_API_KEY` configured in both environments.
The Google key must have access to `gemini-3.8-flash` (onboarding) and
`gemini-3.5-flash-lite` (ranking); policy refinement uses `claude-sonnet-5-5`.

Deploy both the Railway app and the CompAI App Trigger.dev tasks. Verify onboarding
extraction, mitigation comments, link ranking, and policy refinement before removing
the old gateway secrets from runtime environments and Secret Manager. Existing
Trigger workers keep their previous code until a new task deployment is promoted.
Missing Google credentials can cause onboarding failures or similarity-only ranking.

### December 2026 upstream migrations

The sync adds OAuth tables, platform audit logs, organization feature flags, vendor
research fields, and trust-domain ownership tracking. It removes invalid cross-company
policy links and organization logos and bounds old audit payloads. Published policy PDFs
are backfilled onto their current version. External trust-portal questionnaires now require
explicit opt-in: the migration turns the previous default off for every organization.
An administrator can re-enable them in portal settings when needed.
