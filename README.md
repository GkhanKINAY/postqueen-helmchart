<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
    <img src=".github/assets/banner-light.png" width="100%" alt="PostQueen Helm chart. Run PostQueen on Kubernetes, with PostgreSQL and Redis inside the release or your own, pointed at a Temporal server.">
  </picture>
</p>

<p align="center">
  Helm chart for self-hosting PostQueen on Kubernetes. It needs a Temporal server; PostgreSQL and Redis can run inside the release or come from your own services.
</p>

<p align="center">
  <a href="https://postqueen.ai"><b>Website</b></a> ·
  <a href="https://docs.postqueen.ai/installation/kubernetes-helm"><b>Docs</b></a> ·
  <a href="https://postqueen.ai/pricing"><b>Pricing</b></a> ·
  <a href="https://github.com/GkhanKINAY/postqueen-helmchart/pkgs/container/postqueen-helmchart%2Fcharts%2Fpostqueen-app"><b>Chart package</b></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2563EB?labelColor=15131C" alt="License: Apache-2.0"></a>
  <a href="charts/postqueen/Chart.yaml"><img src="https://img.shields.io/badge/chart-1.1.17-0EA5E9?labelColor=15131C&logo=helm&logoColor=white" alt="Chart version 1.1.17"></a>
</p>

<p align="center">
  <a href="https://docs.postqueen.ai/agents/grok-bot"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/announce-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/announce-light.png" width="100%" alt="Connect Grok Bot, Muse, ChatGPT, Claude or any AI agent to your socials."></picture></a>
</p>

<p align="center">
  <a href="https://app.postqueen.ai/auth?utm_source=github&utm_medium=readme&utm_campaign=postqueen-helmchart&utm_content=hero-button"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/btn-trial-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/btn-trial-light.png" width="323" alt="Start 7-day trial for $0"></picture></a><a href="https://docs.postqueen.ai/agents/overview"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/btn-agent-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/btn-agent-light.png" width="297" alt="Connect your AI agent"></picture></a>
</p>

<p align="center">
  <sub><b>$0 due today.</b> A card is required, and you pay nothing if you cancel within 7 days.</sub>
</p>

<p align="center">
  <a href="https://github.com/GkhanKINAY/postqueen-helmchart"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/star-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/star-light.png" width="380" alt="Like PostQueen? Star the repo. It helps others find it."></picture></a>
</p>

<p align="center">
  <a href="https://docs.postqueen.ai/agents/overview"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/works-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/works-light.png" width="100%" alt="Use the agent you already have: Grok Bot, Muse, OpenClaw, Hermes, Claude, ChatGPT, Grok, Perplexity, Claude Code, Codex, Cursor, Gemini CLI, VS Code, Devin Desktop, Zed, NanoClaw, Paperclip and any MCP app. Posts to 30+ networks."></picture></a>
</p>



<p align="center"><b>Run it on your cluster, or skip the servers?</b> PostQueen Cloud is the same app, run for you, so you can post today instead of waiting weeks for each network to approve an app of your own.</p>

<p align="center">
  <a href="https://app.postqueen.ai/auth?utm_source=github&utm_medium=readme&utm_campaign=postqueen-helmchart&utm_content=choose-cloud"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/choose-cloud-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/choose-cloud-light.png" width="49%" alt="PostQueen Cloud, recommended: post today, not after the API reviews. PostQueen's own network apps, the hosted MCP server, AI included, updates and support handled. Start 7-day trial for $0, $0 due today."></picture></a>
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/choose-self-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/choose-self-light.png" width="49%" alt="Self-hosted, AGPL-3.0: run it on your own servers with PostgreSQL, Redis and Temporal, create a developer app on every network and wait for its review, bring your own AI keys, and handle updates yourself."></picture></a>
</p>

## What it does

- Deploys the all-in-one PostQueen image, `ghcr.io/gkhankinay/postqueen-app`: the web app, the API and the publishing workers in one pod, on container port 5000 behind a Service on port 80.
- Renders `env` into a ConfigMap and `secrets` into a Secret, and loads both into the app as environment variables.
- Deploys the Bitnami PostgreSQL and Redis subcharts by default, with their images from `bitnamilegacy/` on Docker Hub. Turn either off to use your own.
- Adds an Ingress when you enable it.
- Does not include Temporal. You point the app at your own Temporal server.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/architecture-dark.png">
  <img src=".github/assets/architecture-light.png" width="100%" alt="Diagram of the Helm release. The browser reaches an optional Ingress, then the Service on port 80, then the postqueen-app pod on port 5000, which holds the web app, the API, the workers and its settings. The pod uses the optional PostgreSQL and Redis subcharts or your own, and reaches a Temporal server outside the chart through env.TEMPORAL_ADDRESS.">
</picture>

[PostQueen](https://github.com/GkhanKINAY/postqueen-app) is a social media scheduler with an AI copilot that posts to 30+ networks. It is open source under AGPL-3.0, and this chart runs it on your own cluster.

## Before you install

- **Temporal is required.** PostQueen schedules and publishes through [Temporal](https://temporal.io). Set `env.TEMPORAL_ADDRESS` to your Temporal server's `host:port`. Without it, the app falls back to `localhost:7233`, the UI loads, and scheduled posts never go out. For Temporal Cloud, or any Temporal server behind TLS, also set `env.TEMPORAL_TLS: "true"` and `secrets.TEMPORAL_API_KEY`. The namespace in `env.TEMPORAL_NAMESPACE` must exist; the app adds the search attributes it needs when it starts. PostQueen Cloud runs Temporal 1.32 with its visibility store in PostgreSQL.
- **Real accounts need a public HTTPS domain.** Social networks send their sign-in callbacks there, so expose the release through an Ingress with TLS.
- **Uploads need a location.** The chart sets `env.UPLOAD_DIRECTORY` to `/uploads`, where it mounts a volume. With local storage the app does not start without it.
- **Ports differ from Docker Compose.** The Service is port 80 to container port 5000. Leave `env.FRONTEND_URL` and `env.NEXT_PUBLIC_BACKEND_URL` empty until you have that domain, then set them to it. Do not copy Compose's `localhost:4007`.

## Quick start

The chart is published as an OCI artifact on the GitHub Container Registry, so there is no `helm repo add` step. Its name is `postqueen-app`; in this repository it lives in `charts/postqueen/`.

Write a `my-values.yaml`:

```yaml
env:
  TEMPORAL_ADDRESS: "temporal-frontend.temporal.svc:7233"   # your Temporal server
  FRONTEND_URL: "https://social.example.com"
  NEXT_PUBLIC_BACKEND_URL: "https://social.example.com/api"
  STORAGE_PROVIDER: "local"
  UPLOAD_DIRECTORY: "/uploads"
  NEXT_PUBLIC_UPLOAD_STATIC_DIRECTORY: "uploads"
  PRISMA_MIGRATE: "true"   # new installs: apply the schema with migrations
secrets:
  JWT_SECRET: "a-long-random-string"
  ENCRYPTION_KEY: "another-long-random-string"   # keep a copy: losing it disconnects every channel
  DATABASE_URL: "postgresql://postqueen:postqueen-password@postqueen-postgresql:5432/postqueen"
  REDIS_URL: "redis://:postqueen-redis-password@postqueen-redis-master:6379"
```

Then install it:

```bash
helm install postqueen oci://ghcr.io/gkhankinay/postqueen-helmchart/charts/postqueen-app \
  --version 1.1.17 -f my-values.yaml
```

`PRISMA_MIGRATE: "true"` is for a new, empty database. On a release that already has data, leave it out until you have followed [Switching to migrations](#switching-to-migrations).

The app always reads `secrets.DATABASE_URL` and `secrets.REDIS_URL`; the chart does not derive them from the subcharts. The values above match a release named `postqueen` with the bundled databases and their default passwords. Change those passwords in `postgresql.auth` and `redis.auth` for a real install.

## Configuration

Every key under `env` and `secrets` becomes an environment variable in the app, so you can add any setting from the [configuration reference](https://docs.postqueen.ai/configuration/reference), such as each network's client ID and secret.

| Value | Default | What it does |
| --- | --- | --- |
| `env.TEMPORAL_ADDRESS` | `""` | Your Temporal server's `host:port`. Required. |
| `env.TEMPORAL_NAMESPACE` | `default` | Temporal namespace |
| `env.RUN_CRON` | `"true"` | Starts the recurring workflows when the app boots: the sweep that picks up posts that failed to schedule, the analytics sync and the billing checks, which do nothing without Stripe. Any value turns it on, `"false"` included; `""` turns it off. |
| `env.FRONTEND_URL` | `""` | Public address of the app |
| `env.NEXT_PUBLIC_BACKEND_URL` | `""` | Public API address, the same host plus `/api` |
| `env.STORAGE_PROVIDER` | `local` | Where uploaded media is kept: `local` or `cloudflare` |
| `env.UPLOAD_DIRECTORY` | `/uploads` | Folder for uploads with local storage. Required for `local`. |
| `env.NEXT_PUBLIC_UPLOAD_STATIC_DIRECTORY` | `uploads` | Path the web app serves uploads from |
| `env.BACKEND_INTERNAL_URL` | `http://localhost:3000` | How the web app reaches the API inside the same container. Leave it as it is. |
| `env.PRISMA_MIGRATE` | `""`, so `db push` | How the schema is applied at start. `"true"` runs `prisma migrate deploy` and is recommended. A database built by `db push` needs the one-time baseline in [Switching to migrations](#switching-to-migrations) first. |
| `env.ENCRYPT_INTEGRATION_TOKENS` | `"true"` | Keeps channel OAuth tokens encrypted in the database, the app's default. Set `"false"` only to roll back below `v3.6.102`; see [Rolling back](#rolling-back). |
| `secrets.JWT_SECRET` | `""` | Signs login sessions. Set a long random value. |
| `secrets.ENCRYPTION_KEY` | not set | Encrypts channel OAuth tokens and other stored credentials, such as the app passwords and keys typed in when a channel is connected. Falls back to `JWT_SECRET` when unset. Give it its own long random value and keep a copy: losing it disconnects every channel. |
| `secrets.PREVIOUS_ENCRYPTION_KEY` | not set | The old key after you change `ENCRYPTION_KEY`, or after you change `JWT_SECRET` on an install that never set `ENCRYPTION_KEY`. Leave it set: some tokens are only re-encrypted when they are next written. |
| `secrets.DATABASE_URL` | `""` | PostgreSQL connection string |
| `secrets.REDIS_URL` | `""` | Redis connection string |
| `image.repository` | `ghcr.io/gkhankinay/postqueen-app` | App image |
| `image.tag` | `latest` | App version. Pin one of the app's [release tags](https://github.com/GkhanKINAY/postqueen-app/tags), such as `v3.6.197`. |
| `postgresql.enabled` | `true` | Deploy the bundled PostgreSQL |
| `postgresql.image.repository` | `bitnamilegacy/postgresql` | Bundled PostgreSQL image, tag `16.4.0-debian-12-r7` |
| `redis.enabled` | `true` | Deploy the bundled Redis |
| `redis.image.repository` | `bitnamilegacy/redis` | Bundled Redis image, tag `7.4.0-debian-12-r2` |
| `ingress.enabled` | `false` | Create an Ingress; set `ingress.hosts` and `ingress.tls` with it |
| `extraVolumes`, `extraVolumeMounts` | `[]` | The chart mounts an `emptyDir` at `/uploads` unless you mount your own volume there |
| `terminationGracePeriodSeconds` | `60` | How long the pod may take to stop. From app `v3.6.184` the container finishes a publish or an upload in progress before it exits, about 40 seconds at most. |

[`values.yaml`](charts/postqueen/values.yaml) lists every value with its default.

**Your own databases.** Set `postgresql.enabled: false` or `redis.enabled: false`, and point `secrets.DATABASE_URL` or `secrets.REDIS_URL` at your service.

**Uploads.** The default `emptyDir` is lost when the pod restarts. Mount a persistent volume at `/uploads`, or store media in Cloudflare R2: set `env.STORAGE_PROVIDER` to `cloudflare` and add the `CLOUDFLARE_*` keys from the [configuration reference](https://docs.postqueen.ai/configuration/reference).

### Upgrading

```bash
helm upgrade postqueen oci://ghcr.io/gkhankinay/postqueen-helmchart/charts/postqueen-app \
  --version 1.1.17 -f my-values.yaml
```

- **1.1.17:** `appVersion` names the current app release, `v3.6.197`, which also carries `v3.6.184` to `v3.6.196`, and two defaults change. `env.RUN_CRON` is now `"true"`, as in the Docker Compose stack, so the app starts its recurring workflows when it boots: the hourly sweep that picks up posts of the last two days that failed to schedule, the hourly analytics sync, and the billing checks, which do nothing without Stripe. Before, none of them ran unless you set it. To keep it off, set `RUN_CRON: ""`, because `"false"` also turns it on. The pod gets `terminationGracePeriodSeconds: 60`: from app `v3.6.184` the container finishes what it is doing (a publish, an upload) for up to about 40 seconds when it is stopped, and Kubernetes' default of 30 cut that short. 1.1.17 also carries 1.1.16's metadata. The app adds four database migrations, all additive and none of them rewriting a table: `Media.aiGenerated` and `AutomationRun.claimedAt`, both nullable, `User.emailVerifiedAt`, which marks every existing account's email as confirmed, and `User.sendInfoEmails`, the new Channel Status Emails switch, on for everyone. `db push` installs pick them up at start, and `PRISMA_MIGRATE` installs apply `20261209120000_media_ai_generated`, `20261209140000_automation_run_claim`, `20261209170000_user_email_verified_at` and `20261210120000_user_send_info_emails`. Changes you may notice: `FRONTEND_URL` must be the address the app is opened at, because from `v3.6.184` a change made in the browser from any other origin (another host name, or `http` for `https`) is refused with a 403. Nobody is signed out, the public API, MCP and webhooks are not affected, and the log names the origin it got beside `FRONTEND_URL`. With billing off, team roles now apply as well: what is marked for admins, such as the API key, the OAuth apps in Settings → Developers and inviting team members, needs an admin. With an email provider set up (`EMAIL_PROVIDER` with `EMAIL_FROM_ADDRESS` and `EMAIL_FROM_NAME`), a new email-and-password sign-up confirms its address through an emailed link before it can sign in; existing accounts are not affected, and `REQUIRE_EMAIL_ACTIVATION: "false"` turns this off. The backend warns at start, and still starts, when `JWT_SECRET` is the shipped example or shorter than 32 characters, and, when `FRONTEND_URL` is not on localhost, when `ENCRYPTION_KEY` is unset or registration is open with billing off: set `DISABLE_REGISTRATION: "true"` once your own account exists. The image runs on Node.js 26 from `v3.6.188`, instead of 22. The MCP server has 29 tools with an API key and 28 with sign-in; the new one, `postAnalyticsTool`, reads one post's numbers. Token renewal for Threads and for Instagram connected without Facebook moved to a new Temporal workflow, `refreshTokenWorkflowV2`, which a connect or a reconnect starts; runs of `refreshTokenWorkflow` carry on until they end. With `RUN_CRON` on, the app also starts one more singleton, `refreshTokenSweepWorkflowV1` (id `refresh-token-sweep-v1`), which every six hours starts the renewal again for each of those channels whose own has ended. If you go back below `v3.6.195`, terminate `refresh-token-sweep-v1` afterwards: older images know neither it nor `refreshTokenWorkflowV2`, so those channels' renewals wait until you upgrade again or reconnect the channel. New optional settings go under `env` or `secrets` like any other, and each keeps its default while unset. `X_CLIENT_ID` and `X_CLIENT_SECRET`, the OAuth 2.0 keys of your X app, go under `secrets`: with both set, new X channels connect with OAuth 2.0 and the orchestrator exchanges the stored OAuth 1.0a tokens at every start (`X token exchange:` in the log), so read [Rolling back](#rolling-back) first. `MCP_POST_LIMIT` (300 posts an hour per workspace through MCP), `OAUTH_REGISTER_LIMIT` and `OAUTH_TOKEN_LIMIT` (60 and 120 an hour per client address), `GUARD_OTP_VERIFY_EMAIL_IP_DAILY`, `GUARD_RESEND_ACTIVATION_EMAIL`, `GUARD_RESEND_ACTIVATION_IP`, `GUARD_SIGN_OUT_ALL_EMAIL` and `GUARD_SIGN_OUT_ALL_IP` change rate limits that apply without them. `SHORT_IO_SHORT_LINK_DOMAIN` names your Short.io domain. With Stripe, a trial now uses every feature on its credits, and `TRIAL_FEATURE_LOCKS: "true"` holds connecting X, Seedance video and the AI Copilot back until the first payment, as before. `ONE_TARIFF_FROM`, an ISO date, moves the day, 2027-01-15 while unset, from which subscriptions sold before the current credit prices get the current list too. The app now calls Stripe at API version `2026-11-18.endive`, so keep its webhook endpoint on the same version; the app's `scripts/stripe-setup.mjs` creates it so and warns about one on another. The ads settings `NEXT_PUBLIC_TRACKING_SUBSCRIBE`, `NEXT_PUBLIC_TRACKING_PURCHASE`, `FACEBOOK_PIXEL_TEST_EVENT_CODE`, `NEXT_PUBLIC_TIKTOK_PIXEL`, `TIKTOK_PIXEL_ID`, `TIKTOK_PIXEL_ACCESS_TOKEN` (under `secrets`) and `TIKTOK_PIXEL_TEST_EVENT_CODE` load nothing while unset; the app's [`.env.example`](https://github.com/GkhanKINAY/postqueen-app/blob/v3.6.197/.env.example) describes each value and the consent rules the ads tags now follow. If you mount your own copy of the image's nginx config, proxy to `127.0.0.1` instead of `localhost`, as the image does from `v3.6.190`. No other value changed. The ConfigMap and the pod spec change, so the upgrade restarts the pod once. Pin `image.tag: v3.6.197` when you upgrade.
- **1.1.16:** chart metadata only. `Chart.yaml` gains a description and the PostQueen icon, which Artifact Hub and `helm search` show. `appVersion` stays `v3.6.183`, the templates and values are unchanged, and an upgrade from 1.1.15 restarts nothing. Keep `image.tag: v3.6.183`.
- **1.1.15:** `appVersion` named the app release `v3.6.183`, which also carries `v3.6.178` to `v3.6.182`. The app adds three database migrations, all additive and none of them rewriting a table: `Post.publishedAt`, the comment automation tables with two nullable columns on `Integration` and `Post`, and five review-ask columns on `User`. `db push` installs pick them up at start, and `PRISMA_MIGRATE` installs apply `20261208120000_post_published_at`, `20261208130000_comment_automations` and `20261208180000_user_review_ask`. The AI text features now call OpenAI's `gpt-6.2-sol` with your `OPENAI_API_KEY`, because OpenAI shuts down the models they used on 2027-01-14. Security changes you may notice: `NOT_SECURED: "false"` now also turns on the state check of social sign-in, as it already did for cookies, so only `"true"` turns protection off; OAuth apps in Settings → Developers accept only `https://` and `http://` redirects, checked again when a client authorizes, so an app registered with another scheme is refused until its redirect is changed; app pages and post previews (`/p/:id`) can no longer be shown inside another site, so link to them instead; a new channel is checked against the plan's channel limit when it connects, and with billing off (no Stripe) nothing is limited; reset and activation links are checked more strictly, and an activation link sent before `v3.6.0` no longer opens a session. Nobody is signed out and no channel needs reconnecting. New optional settings go under `env` or `secrets` like any other, and each stays off while unset. `AUTOMATIONS_VERIFY_TOKEN` switches on comment automations for Facebook and Instagram and is the verify token of the Meta webhooks at `<NEXT_PUBLIC_BACKEND_URL>/public/automations/facebook` and `/instagram`; `AUTOMATIONS_WEBHOOKS_ONLY: "true"` answers only the webhooks while Meta's App Review is pending. `REVIEW_ASK_URL`, an `https://` page, asks your users for a review in a banner above the calendar and at the bottom of the hourly digest email. `NEXT_PUBLIC_X_PIXEL` with `NEXT_PUBLIC_X_PIXEL_EVENTS`, and `NEXT_PUBLIC_LINKEDIN_PIXEL` with `NEXT_PUBLIC_LINKEDIN_PIXEL_EVENTS`, load the X pixel and the LinkedIn Insight Tag next to the Meta pixel; `X_PIXEL_ACCESS_TOKEN`, and `LINKEDIN_PIXEL_ACCESS_TOKEN` with `LINKEDIN_PIXEL_API_EVENTS`, send the same events from the server. Put the three tokens under `secrets`; the app's [`.env.example`](https://github.com/GkhanKINAY/postqueen-app/blob/v3.6.183/.env.example) describes each value. `SENTRY_ENVIRONMENT` now also names the environment the web app reports to Sentry under. The hourly digest email moved to a new Temporal workflow, `digestEmailWorkflowV3`. Each `digestEmailWorkflowV2` run sends what it holds at the end of its hour, then waits, empty, for a signal nothing sends. At least a day after the upgrade, once no pod runs an older image, you can end them (optional): `temporal workflow terminate --query "WorkflowType='digestEmailWorkflowV2' AND ExecutionStatus='Running'" --reason "replaced by digestEmailWorkflowV3"`, with `--namespace` set to your `TEMPORAL_NAMESPACE`. No chart value changed. Pin `image.tag: v3.6.183` when you upgrade.
- **1.1.14:** `appVersion` named the app release `v3.6.177`, which also carries `v3.6.173` to `v3.6.176`. The app adds seven database indexes for the calendar, the media library, notifications, sign-in and the error list, and drops eight that the new ones replace or no query uses: `db push` installs pick this up at start, and `PRISMA_MIGRATE` installs apply migration `20261125150000_post_media_notification_indexes`, which runs as one transaction. On very large `Post` or `Media` tables, create the new indexes `CONCURRENTLY` under the names in that file before you upgrade, and the migration then skips them. The MCP server has 28 tools with an API key and 27 with sign-in, among them a link to connect a new channel, a channel's own analytics and replacing the media of a post that has not gone out. When the media storage does not answer in time, `v3.6.177` waits and reads the file once more before a post fails, and a media file that is gone fails the post with its own message. New optional settings go under `env` or `secrets` like any other. `EMAIL_PROVIDER: "ses"` with `SES_REGION` sends email through Amazon SES; add `SES_ACCESS_KEY` and `SES_SECRET_ACCESS_KEY`, or leave both out and the default AWS credential chain is used (`AWS_*` variables, or a role the pod or its node runs with). `SLACK_ALERT_WEBHOOK_URL` posts a Slack warning, once a day, when the TikTok accounts that posted through the install in the last 24 hours reach half of TikTok's daily cap of 300; unset, nothing is sent. No chart value changed. Pin `image.tag: v3.6.177` when you upgrade.
- **1.1.13:** `appVersion` named the app release `v3.6.172`. Stripe.js now loads only on signed-in pages and when a payment runs, so the login page and public post previews set no Stripe cookies, and the public post preview shows the platform icon when a channel has no photo. No database change and no value changed. Pin `image.tag: v3.6.172` when you upgrade.
- **1.1.12:** `appVersion` named the app release `v3.6.171`. A self-hosted database that still has channels of the removed network now has them removed at start, with their posts, the way removing a channel in the app does: they no longer come back on with a plan upgrade, wait on a queue nothing serves, or send reconnect emails. This cannot be undone by rolling back. No database change and no value changed. Pin `image.tag: v3.6.171` when you upgrade.
- **1.1.11:** `appVersion` named the app release `v3.6.170`. The app lists 30 networks: one that stops taking API access requests and closes its public API was removed, and `values.yaml` drops its two empty `secrets` keys. A release that sets them still passes them to the app, which ignores them. A self-hosted database that had channels of that network keeps them switched off and out of the channel list. No database change. Pin `image.tag: v3.6.170` when you upgrade.
- **1.1.10:** `appVersion` named the app release `v3.6.169`, a security release: the dashboard checks a post as it will be saved, so a very long post of short tags no longer holds the API, and a thread finisher is cleaned like every other part. No database change and no value changed. Pin `image.tag: v3.6.169` when you upgrade.
- **1.1.9:** `appVersion` named the app release `v3.6.168`, a security release: the post sanitizer's cost guard now reads markup the way the HTML parser does, posts an agent creates over MCP are sanitized like API posts, and deleting an account warns that a shared organization's plan keeps renewing. No database change and no value changed. Pin `image.tag: v3.6.168` when you upgrade.
- **1.1.8:** `appVersion` named the app release `v3.6.167`. The app adds one database column (`User.timezoneName`, nullable, for the timezone a person picks in Account settings): `db push` installs pick it up at start, and `PRISMA_MIGRATE` installs apply migration `20261027120000_user_timezone_name`. No value changed. PostHog is gone from the app, so `NEXT_PUBLIC_POSTHOG_KEY` and `NEXT_PUBLIC_POSTHOG_HOST` can be dropped from `env` if you set them. Pin `image.tag: v3.6.167` when you upgrade.
- **1.1.7:** `appVersion` named the app release `v3.6.122`. Two values are new, both set to what the app already did: `env.PRISMA_MIGRATE: ""` (keep `db push`) and `env.ENCRYPT_INTEGRATION_TOKENS: "true"`. Releases that set either key keep their value. The pod now restarts whenever `env` or `secrets` change (a `checksum/config` and `checksum/secret` annotation), so upgrading to 1.1.7 restarts it once. On the default `image.tag: latest` that restart starts whatever `latest` the node already holds, so pin `image.tag: v3.6.122` when you upgrade. If a pod is restarting on app `v3.6.121`, see [db push and app v3.6.121](#db-push-and-app-v36121).
- **1.1.6:** `appVersion` named `v3.6.84`.
- **1.1.5:** `appVersion` named `v3.6.81`.
- **1.1.4:** local uploads work out of the box: `STORAGE_PROVIDER`, `UPLOAD_DIRECTORY` and `NEXT_PUBLIC_UPLOAD_STATIC_DIRECTORY` now default to the same values as the Docker Compose stack (`local`, `/uploads`, `uploads`), so the app no longer stops at start when they are left unset.
- **1.1.3:** the bundled PostgreSQL and Redis images come from `bitnamilegacy/` with the same tags, because Docker Hub no longer serves them under `bitnami/`. Releases that set their own `postgresql.image` or `redis.image` are not affected.
- **1.1.2:** `env.FRONTEND_URL` and `env.NEXT_PUBLIC_BACKEND_URL` default to empty, and `env.BACKEND_INTERNAL_URL` to `http://localhost:3000`. Releases that already set these keys keep their values.
- **1.1.1:** `appVersion` names a published app tag, `v3.6.0`. `image.tag` still defaults to `latest`.
- **1.1.0:** the chart moved to `oci://ghcr.io/gkhankinay/postqueen-helmchart/charts/postqueen-app`, and the bundled database credentials were renamed to `postqueen*`. From 1.0.x, install under the release name `postqueen`, or set `postgresql.auth.*` and `redis.auth.*` to keep your old credentials.

#### db push and app v3.6.121

Releases on `db push` upgrade normally: the app applies the schema at start, as before.

App `v3.6.121` is the exception. Its `db push` stopped at start on a database last updated by an app older than `v3.6.107`, which includes chart 1.1.6's `v3.6.84`, with this in the log:

```
Error: Use the --accept-data-loss flag to ignore the data loss warnings like prisma db push --accept-data-loss
```

The failed start changes nothing in the database. `v3.6.122` fixes it. If your pod is restarting on `v3.6.121`, upgrade with `--set image.tag=v3.6.122` (or pin it in `my-values.yaml`), and it starts. Staying on `latest` is not enough with the default `pullPolicy: IfNotPresent`: a node that already holds `latest` keeps starting the `v3.6.121` it has.

Two of the changes waiting for such a database are the top plan's enum value `AGENCY` becoming `ULTIMATE` and a unique index on the credits table. `db push` can only rebuild that enum, and the rebuild fails if a subscription still holds `AGENCY`. Migrations rename it in place, so if any workspace is on the top plan, switch to migrations first.

#### Switching to migrations

`PRISMA_MIGRATE: "true"` runs `prisma migrate deploy`, which refuses a database that has tables but no migration history (`Error: P3005`). A database built by `db push` therefore needs its history recorded once: mark every migration that ships in the image it was last pushed with as applied. Marking only `0_init` is not enough: the next migration then fails with `already exists`.

1. **While the pod still runs the image it was last pushed with**, before upgrading, record the migrations that image contains:

   ```bash
   kubectl exec deploy/postqueen-postqueen-app -- sh -c '
     for m in $(ls libraries/nestjs-libraries/src/database/prisma/migrations | grep -v migration_lock); do
       pnpm exec prisma migrate resolve --applied "$m"
     done'
   ```

   Use your release's Deployment name if it is not `postqueen`. This works on app images from `v3.5.0`.

2. Upgrade with migrations on:

   ```bash
   helm upgrade postqueen oci://ghcr.io/gkhankinay/postqueen-helmchart/charts/postqueen-app \
     --version 1.1.17 -f my-values.yaml \
     --set env.PRISMA_MIGRATE=true --set image.tag=v3.6.197
   ```

   Then keep `PRISMA_MIGRATE: "true"` and `image.tag: v3.6.197` in `my-values.yaml`. Pin the tag: on `latest` with `pullPolicy: IfNotPresent`, the new pod would start the copy of `latest` its node already has, which may be older. Chart versions before 1.1.7 also do not restart the pod when only `env` changes, so a chart upgrade alone on `latest` restarts nothing there. The log shows the newer migrations being applied, then `All migrations have been successfully applied.`

#### Rolling back

Some app releases change stored data in a way older images cannot read. After your release has run them, do not set `image.tag` below:

- `v3.6.89`: the plan enum rename above. Older images read and write `AGENCY`, which no longer exists.
- `v3.6.102`: channel tokens are encrypted. Start once on your current image with `env.ENCRYPT_INTEGRATION_TOKENS: "false"`, wait for `Decrypted N stored channel token row(s)` in the log, then change the image.
- `v3.6.109`: the post workflow `v1.0.12` starts here. Do not go below it while posts are scheduled.
- `v3.6.186`, only once you set `X_CLIENT_ID` and `X_CLIENT_SECRET`: at start, X channels move to OAuth 2.0 tokens, which older images cannot use. Below it, every X channel has to be connected again.

On `db push` (`PRISMA_MIGRATE` unset), an older image also drops, when it starts, the tables and columns that only newer releases have, with their data.

`helm rollback` to an older chart revision also restores that revision's `image.tag` if you set one, so check it first. Take a database backup before every upgrade.

`helm uninstall postqueen` removes the release. The volumes of the bundled PostgreSQL and Redis stay until you delete their PVCs.

Prefer a single host? [postqueen-docker-compose](https://github.com/GkhanKINAY/postqueen-docker-compose) runs the same image with Temporal included. Prefer not to run a server at all? The hosted service at [postqueen.ai](https://postqueen.ai) does it for you: [start a 7-day trial, $0 due today](https://app.postqueen.ai/auth?utm_source=github&utm_medium=readme&utm_campaign=postqueen-helmchart&utm_content=quick-start).

## Privacy and security

- Channels connect through each network's official OAuth sign-in where the network offers one. On your own cluster, that is the developer app you create for each network.
- Some networks, such as Bluesky, Lemmy, WordPress and Nostr, need an app password, an account password or a key that you paste in.
- Your instance stores these credentials in its database so it can post for you, encrypted with `ENCRYPTION_KEY`, and replaces them when you remove the channel.
- For the hosted service, read the [privacy policy](https://postqueen.ai/privacy-policy), or [delete your account](https://postqueen.ai/delete-my-account).

**Rather not run a cluster?** PostQueen Cloud is the same app, run for you: PostQueen's own network apps (no developer app reviews on your side), the hosted MCP server, AI credits and automatic updates.

<p align="center">
  <a href="https://app.postqueen.ai/auth?utm_source=github&utm_medium=readme&utm_campaign=postqueen-helmchart&utm_content=closing-band"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/cta-dark.png"><img src="https://raw.githubusercontent.com/GkhanKINAY/postqueen-app/main/.github/assets/showcase/cta-light.png" width="100%" alt="Ready when you are: hand your next post to your agent. Start 7-day trial for $0. $0 due today, cancel in one click."></picture></a>
</p>

## Links

| | |
| --- | --- |
| Docs | [Kubernetes guide](https://docs.postqueen.ai/installation/kubernetes-helm) · [configuration reference](https://docs.postqueen.ai/configuration/reference) |
| Chart | `oci://ghcr.io/gkhankinay/postqueen-helmchart/charts/postqueen-app` |
| Repositories | [app](https://github.com/GkhanKINAY/postqueen-app) · [CLI and skill](https://github.com/GkhanKINAY/postqueen-agent) · [n8n node](https://github.com/GkhanKINAY/postqueen-n8n) · [docs](https://github.com/GkhanKINAY/postqueen-docs) · [Docker Compose](https://github.com/GkhanKINAY/postqueen-docker-compose) · [Helm chart](https://github.com/GkhanKINAY/postqueen-helmchart) |
| Help | support@postqueen.ai · [GitHub issues](https://github.com/GkhanKINAY/postqueen-helmchart/issues) |

## License

This chart is open source under the [Apache-2.0 license](LICENSE). PostQueen started as a fork of [Postiz](https://github.com/gitroomhq/postiz-app) by Nevo David, and this chart started from [postiz-helmchart](https://github.com/gitroomhq/postiz-helmchart).
