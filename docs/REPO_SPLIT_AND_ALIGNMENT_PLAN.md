# Tulivu repo split & AWS production alignment plan

> **Status:** non-destructive planning/scaffolding step completed. **No application code, git history, or live deploys were moved or modified.** This document is the source plan for the split and for aligning backend operations with the `aws-production-deploy` (MenoDAO) pattern.

## 1. Current state (as-is)

- **Location:** `/home/kiragu/Projects/tulivu` (kept as the **workspace root** going forward).
- **Git:** single repo, branch `main` tracking `origin` (`CalebKiragu/tulivu`), plus `feature/merge-nuru-ops`.
- **Workspace/build:** pnpm monorepo (`pnpm-workspace.yaml`: `apps/*`, `packages/*`, `packageManager: pnpm@10.18.0`).
- **Code layout:**
  - `apps/web` (`@tulivu/web`) — **mixed frontend + backend**:
    - Frontend/SPA: `src/`, `index.html`, `vite.config.ts` → `dist/client`.
    - Backend/API: `server/` (Fastify, auth, DB, workflow, providers, services, tools, CLI), `drizzle/`, `drizzle.config.ts`, `tests/`.
    - Scripts: `dev` (server+vite), `build` (Vite client build), `start` (`tsx server/index.ts`, runs migrations at boot).
  - `packages/shared` (`@tulivu/shared`) — schemas/constants/utils/types used by **client and server**.
  - `packages/ad-platforms` (`@tulivu/ad-platforms`) — ad adapters used by **server**.
- **Root artifacts:** `Dockerfile` (API image, builds from monorepo), `amplify.yml` (SPA build → `apps/web/dist/client`), `.env.example`, `docs/`, `render.yaml` (legacy/Render deleted), `tsconfig.base.json`.
- **Live deployment (current):**
  - **Frontend:** AWS Amplify app `d1od9e2r6kgpgt` (us-west-1), custom domain `https://tulivu.app`, static SPA calling API via `VITE_API_BASE_URL=https://api.tulivu.app`.
  - **Backend:** Lightsail `tulivu-prod` (us-west-2, `16.147.139.144`, account `854481201551`) running manually-managed containers on `tulivu` network — `tulivu-api` (`127.0.0.1:8787`, healthy), `tulivu-postgres` (internal), `tulivu-caddy` (80/443, TLS for `api.tulivu.app`). Image built on-host from repo checkout; env in `/home/ubuntu/tulivu.env`; daily S3 backups to `s3://tulivu-backups-854481201551` (cron on host). No compose files on host, no ECR/SSM/OIDC CI pipeline.

## 2. Target layout (confirmed)

`/home/kiragu/Projects/tulivu` remains the **root workspace** (container only, not the app git repo) and contains:

- `tulivu.code-workspace` — VS Code multi-root workspace (added in this step).
- `tulivu-web/` — **separate git repo**: SPA/frontend (Amplify-hosted).
- `tulivu-backend/` — **separate git repo**: API/server + production infra & deploy (Lightsail-hosted, aligned to `aws-production-deploy`).
- `tulivu-packages/` — **shared code location** (see Open Decision #3; name/shape may change): code consumed by both web and backend (at minimum `shared`; likely `ad-platforms` with backend unless intentionally shared).

> Until the split is executed, the current monorepo remains in place under the workspace root as `legacy-monorepo (current)` (see workspace file). **Do not delete or rewrite it until cutover is complete and verified.**

## 3. Proposed file/repo mapping (from current tree)

| Current path | Target | Notes |
| --- | --- | --- |
| `apps/web/src/**`, `apps/web/index.html`, `apps/web/vite.config.ts` | `tulivu-web/` | SPA source/build. Requires its own `package.json`, `tsconfig`, Vite/Tailwind config, and dependency wiring to shared code. |
| `apps/web/dist/client/**` | (build artifact) | Not committed; produced by web CI/Amplify build. |
| `apps/web/server/**`, `apps/web/drizzle/**`, `apps/web/drizzle.config.ts`, `apps/web/tests/**` | `tulivu-backend/` | API, DB schema/migrations, server tests, CLI/reset. Requires its own `package.json`, `tsconfig`, server build/start/test scripts. |
| `packages/shared/**` | `tulivu-packages/shared/` (or equivalent per Decision #3) | Used by web + backend; must be consumable across repos (submodule/subtree/versioned package). |
| `packages/ad-platforms/**` | `tulivu-packages/ad-platforms/` or `tulivu-backend/` (per Decision #3) | Primarily server-side today. |
| `Dockerfile`, `.dockerignore` | `tulivu-backend/` | Rewritten for backend-only context; add `GIT_SHA` build arg, align with CI/ECR and deploy flow. |
| `amplify.yml` | `tulivu-web/` | Rewritten for web-only repo/build context and branch/env strategy. |
| `infra/` (to be created: compose, Caddy, scripts, systemd units per skill) | `tulivu-backend/` | New: deploy, SSM sync, backups/restore, bootstrap, compose stacks. |
| `.github/workflows/` (to be created) | `tulivu-backend/` and `tulivu-web/` (separately) | Backend: CI + ECR build/push + deploy, secrets sync (OIDC). Web: CI + Amplify/hosting deploy strategy per Decision #2. |
| `.env.example`, `docs/deployment.md`, `docs/provider-configuration.md`, `docs/security.md`, `docs/architecture.md` | split/duplicate by ownership | Backend owns runtime/secrets/infra/deploy docs; web owns SPA build/env/Amplify docs; keep a top-level workspace README/plan. |
| `render.yaml` | remove or archive | Legacy (Render deleted). |
| `pnpm-workspace.yaml`, root `package.json`, `pnpm-lock.yaml`, `tsconfig.base.json`, `.npmrc` | per-repo as needed | Each repo becomes independently installable/buildable; shared base config may be duplicated or published. |
| `var/**`, `apps/web/var/**`, `node_modules/**`, `dist/**` | do not migrate as source | Runtime/local artifacts; keep ignored. PGlite/local data not part of split.

## 4. Open decisions (must be clarified before executing the split)

1. **History & remotes**
   - Preserve history into split repos (`git filter-repo`/subtree) or start fresh repos and archive the current repo?
   - What happens to `CalebKiragu/tulivu` and current Amplify/Lightsail git wiring? (rename/repurpose vs new repos e.g. `CalebKiragu/tulivu-web`, `CalebKiragu/tulivu-backend`).
2. **Execution mode**
   - **Refactor now:** fully extract mixed `apps/web` into independently buildable web/backend projects as part of the split.
   - **Skeleton/transition:** create target repos/workspace structure first, migrate code in stages with a verified cutover (lower risk).
3. **Shared packages strategy & location** (critical)
   - Where do `shared` and `ad-platforms` live (`tulivu-packages/` repo, submodules in each repo, or published packages)?
   - How are they consumed across repos (git submodule/subtree, `git+` dependency, or registry)? Who owns versioning?
4. **Deploy/infra ownership & frontend hosting**
   - Confirm: `tulivu-web` = Amplify SPA only; `tulivu-backend` = API + Lightsail infra/deploy/CI (ECR, Compose, Caddy, SSM, backups) per `aws-production-deploy`.
   - Keep Amplify for frontend (recommended variance) and align its branch/build strategy, or move SPA serving to host/Caddy?
   - Environment topology: full `dev`+`prod` now, or staged (CI/branch discipline now, prod runtime deploy on `main` until dev target exists)?
5. **GitHub & cutover scope**
   - Local-only repos first vs create/configure GitHub remotes now?
   - In-place cutover on `tulivu-prod` (preserve Postgres data/volumes/Caddy certs) vs blue/green? Acceptable downtime window and rollback plan for cutover.

## 5. What you need to do, in order

> Items marked **(needs decision)** depend on the open decisions above. Items marked **(requires your access)** need your GitHub/AWS/host access. I can assist with or automate the repo-side parts once decisions are made.

### Phase 0 — Non-destructive prep (done now)
- [x] Add `tulivu.code-workspace` at workspace root.
- [x] Create this plan/mapping document. No code moved; live system unchanged.

### Phase 1 — Decide and freeze the split contract (**you**)
1. **Confirm decisions #1–#5** (history/remotes, refactor vs skeleton, shared-packages strategy, hosting/env topology, GitHub/cutover). Record them in this doc (add a “Decisions” section) so implementation is unambiguous.
2. **Choose names & remotes:** final GitHub repo names/owner (e.g. `tulivu-web`, `tulivu-backend`, optional `tulivu-packages`) and whether to rename/retire `CalebKiragu/tulivu`.
3. **Inventory live wiring (requires your access):** confirm Amplify’s connected repo/branch/build settings and the exact production deploy flow on `tulivu-prod` (so cutover preserves them). Take/verify a fresh DB backup/restore point before any host changes.

### Phase 2 — Create target repos and shared-code mechanism (**you** + repo work)
4. **Create repositories (requires your access):** create the GitHub repos (and/or local bare remotes) per Decision #1/#5. Set default branches and (later) branch protection.
5. **Scaffold workspace folders:** create `tulivu-web/`, `tulivu-backend/`, and the agreed shared-packages location inside `/home/kiragu/Projects/tulivu` as git repos with `README`, `.gitignore`, license, and baseline configs. (I can generate these once #1–#3 are decided.)
6. **Establish shared packages consumption (needs decision #3):** implement the chosen mechanism (submodule/subtree/registry) so web and backend can depend on `@tulivu/shared` (and `ad-platforms` placement) reproducibly with pinned refs/versions.

### Phase 3 — Extract and make each repo independently buildable/testable
7. **Split/refactor `apps/web` (needs decision #2):**
   - Move/adapt SPA (`src`, Vite, `index.html`, client assets/build) into `tulivu-web` with its own `package.json`/lockfile/tsconfig and working `install/build/test` (and Amplify build).
   - Move/adapt API (`server`, `drizzle`, migrations, server tests, CLI) into `tulivu-backend` with its own `package.json`/lockfile/tsconfig and working `install/build/test/start`.
   - Rewire imports to the shared-packages mechanism; ensure env handling and API base URL/CORS remain correct across split origins.
8. **Move deployment artifacts by ownership:** place `amplify.yml` in `tulivu-web` (rewritten for that repo); place `Dockerfile`/`.dockerignore` in `tulivu-backend` (rewritten for backend-only build context). Retire/archive `render.yaml`.
9. **Parity verification:** achieve green `typecheck`/`test`/`build` in each repo against the same behavior as current `main` before any production cutover.

### Phase 4 — Align backend to `aws-production-deploy` (repo-side, then infra) — in `tulivu-backend`
10. **Branching & CI foundations:** create `dev`/`main` flow (per Decision #4), add GitHub Actions for PR checks (lint/test/build/audit), `deploy.yml` (build → ECR `sha-*` → deploy), and `secrets.yml` (SSM sync, env-scoped, skip-unset) with OIDC permissions/concurrency rules. (I can author workflows/scripts; enabling in GitHub requires your access.)
11. **Infra-as-code in repo:** add `infra/` (shared compose: Postgres/Redis-as-needed/Caddy; per-env app compose), Caddy config, `deploy.sh` (flock, ECR pull, prune, **migrate-before-swap** additive, `up -d`, health-gated, rollback to `sha-*`), `ssm-sync.sh` + systemd timer/installer (managed block, hash/no-op, recreate `api` only pinned to running tag, rollback on unhealthy), backup/restore scripts, host bootstrap.
12. **Harden runtime artifacts:** align Dockerfile (immutable build, `GIT_SHA` arg, no secrets, production start), env/config templates (`.env.example`, managed vs host-owned key set, `/tulivu/<env>/<KEY>` mapping), and resolve `tsx`-runtime vs compiled start and boot-migrations vs pre-swap migrations (record decision).

### Phase 5 — AWS & GitHub provisioning (**requires your access**)
13. **AWS bootstrap (idempotent, us-west-2 / account `854481201551`):** OIDC provider, `ci-dev`/`ci-prod` roles (ECR push, branch-scoped trust), `secrets-sync-dev`/`secrets-sync-prod` roles (SSM `PutParameter` scoped to `/tulivu/dev/*|/tulivu/prod/*`), split host-runtime vs secrets-read IAM users (secrets-read never in app container), ECR repo (scan-on-push, lifecycle), confirm/align backup S3 bucket policies. (I can provide scripts/runbook.)
14. **GitHub config:** repo variables/secrets (role ARNs, ECR registry, deploy host/user/SSH key, env-scoped secret keys, `DEPLOY_ENABLED` gate), environments/branch protection with required checks, connect Amplify to `tulivu-web` per branch strategy.
15. **DNS/TLS (if adding dev):** `dev-api`/dev frontend records (DNS-only for initial issuance) as needed.

### Phase 6 — Secret migration & host cutover (**requires your access**, production-impacting)
16. **Seed SSM & host sync:** push current (and pending Google/Gemini) secrets to SSM per env, install secrets-sync on host with secrets-read creds, verify managed-block merge, healthy recreate, and that no secrets are logged/inspectable.
17. **Cutover `tulivu-prod` (needs decision #5):** take verified backup; migrate existing containers/volumes/certs into compose-managed stacks on the same host/network without data loss; switch to CI-built ECR images and `deploy.sh`; validate `/api/health`, CORS/auth/SPA flows, backups, and rollback (`deploy.sh prod sha-<previous>`). Keep Amplify/frontend serving uninterrupted or cut over in a coordinated step.
18. **Post-cutover hardening:** enforce least-privilege IAM (re-scope/rotate old host keys), remove ad-hoc deploy paths/env-file secrets, enable alerts on health/deploy/sync failures, run an S3 restore drill, and document run/rollback/rotation procedures.

### Phase 7 — Steady-state operations
19. **Adopt the flow:** `feature/* → PR → dev → PR → main` with CI gates; deploy by immutable `sha-*`; changes to secrets via `secrets.yml`/SSM (auto-applied by sync); periodic key rotation, dependency updates, and restore drills. Extend to a dev runtime target when ready (per Decision #4).

## 6. Notes & constraints to preserve
- Keep **prod safety defaults** (`AUTH_MODE=demo` until owner verified, then `required`; mock/simulated adapters clearly labelled) and additive/expand-contract DB migrations.
- Do **not** put secrets in git, images, build args, or logs; prefer SSM Standard SecureString (`aws/ssm`) for zero extra secret-storage cost.
- Preserve existing **Postgres data, Caddy certs, CORS/cookie behavior, and S3 backup continuity** through cutover.
- Current single-instance, in-process workflow/SSE model and “no RDS for now” remain unless explicitly changed (note scaling limits in docs).

---

**Next action for you:** reply with your decisions for **Open Decisions #1–#5** (and any constraints on cost/downtime/naming/regions). Once I have those, I can generate the exact, ordered implementation (repo scaffolds, refactor/mapping scripts, workflows, `infra/` manifests, and AWS/GitHub/host runbooks) tailored to your choices.
## 7. Decisions assumed on "proceed" (2026-11-22) — override any of these

> You said "proceed" before explicitly answering #1–#5. I proceeded with **non-destructive, repo-side scaffolding** using the defaults below. **No live prod, GitHub wiring, or AWS resources were changed.** Confirm or override these before cutover.

1. **History/remotes (#1):** keep legacy monorepo intact as `legacy-monorepo (current)` for reference/rollback; create fresh local repos (`tulivu-web`, `tulivu-backend`, `tulivu-packages`) with extracted code. GitHub repo creation/renaming/remote wiring and Amplify/Lightsail repo repointing deferred to you (Phase 1/2/5).
2. **Execution mode (#2):** staged refactor-in-new-repos. I extracted SPA into `tulivu-web`, API/server into `tulivu-backend`, shared packages into `tulivu-packages`, with vendored shared copies for immediate local buildability; legacy repo untouched. Submodule/registry wiring and parity verification still required.
3. **Shared packages (#3):** `tulivu-packages` is the canonical location; web/backend currently carry vendored copies under `packages/` and include TODOs. Target: consume as git submodule (pinned ref) or versioned package before production cutover. `ad-platforms` kept in packages (server-primary, but web currently imports `PLATFORM_SPECS`).
4. **Ownership/topology (#4):** `tulivu-web` = Amplify SPA; `tulivu-backend` = API + Lightsail infra/deploy/CI per `aws-production-deploy`. Keep Amplify (variance). Staged env topology: `feature/* → dev → main` CI/branch discipline, **prod deploy only on `main`** until a dev runtime is provisioned (dev compose/workflow scaffolded but optional).
5. **GitHub/cutover (#5):** local-only repos first; no GitHub/AWS/host cutover performed. Recommended cutover: in-place on `tulivu-prod`, preserving Postgres data/volumes/Caddy certs, with verified backup + rollback to prior `sha-*`.

## 8. Scaffold created in this pass

- `tulivu.code-workspace` (workspace marker)
- `tulivu-packages/` repo: `shared/`, `ad-platforms/`, workspace config
- `tulivu-web/` repo: SPA source (`src/`, `index.html`, `vite.config.ts`), Amplify config, web CI, vendored shared packages
- `tulivu-backend/` repo: API/server, drizzle, tests, backend Dockerfile, backend CI/deploy/secrets workflows, `infra/` (compose, Caddy, deploy/ssm-sync/push/backup/restore/init/install scripts, systemd units, env examples), vendored shared packages

**Not done (requires your decisions/access):** GitHub repo creation/remotes/branch protection, AWS bootstrap (OIDC/IAM/ECR/SSM), SSM seeding, host secrets-sync install, compose/ECR cutover on `tulivu-prod`, Amplify repoint to `tulivu-web`, shared-package submodule/registry wiring, full parity CI green on split repos, and removal/retirement of legacy monorepo after verified cutover.

## 9. Dev environment implementation status (2026-11-22)

### Repo-side (done locally)
- **Branches:** `dev` created and synced with `main` in `tulivu-web`, `tulivu-backend`, and `tulivu-packages`.
- **Web (`tulivu-web`, dev branch):** `amplify.yml` uses `VITE_API_BASE_URL` from Amplify branch env (default fallback `https://api.tulivu.app`); `.env.development.example` points to `https://dev-api.tulivu.app`; README documents `main` (prod) and `dev` (staging) branch mapping. CI workflow runs on `dev` and `main`.
- **Backend (`tulivu-backend`, dev branch):** CI/deploy/secrets workflows support `dev` and `main`; `infra/compose.dev.yml`, `.env.dev.example`, Caddy dev-host template, and infra README dev provisioning checklist added. Deploy target: `./scripts/deploy.sh dev sha-<commit>`; SSM prefix `/tulivu/dev/<KEY>`.
- **Verification:** `tulivu-packages` typecheck pass; `tulivu-backend` typecheck pass + 40/40 tests pass; `tulivu-web` typecheck pass + production build pass.

### Still required (your access/actions)
- **GitHub:** create/push repos (or configure remotes), protect `dev`/`main`, set repo vars/secrets (OIDC role ARNs, ECR registry, deploy SSH/host, `DEPLOY_ENABLED` per env when ready), connect Amplify app to `tulivu-web` with `main` and `dev` branches.
- **Amplify dev branch:** set branch env var `VITE_API_BASE_URL=https://dev-api.tulivu.app` (or chosen dev API host); keep SPA rewrite to `/index.html` (200).
- **AWS/dev infra:** provision dev API DNS (`dev-api.tulivu.app`), dev DB/role, SSM `/tulivu/dev/*` secrets, ECR/OIDC/IAM per skill, host env files, enable Caddy dev host, run secrets-sync + deploy for dev. Can share `tulivu-prod` host as separate compose project (`tulivu-dev`) if capacity allows, or use a separate host.
- **Prod remains unchanged** until Phase 6 cutover with verified backup/rollback.

## 10. Remote setup status (2026-11-23)

- **GitHub remotes configured and pushed (main+dev):**
  - `tulivu-web` → https://github.com/CalebKiragu/tulivu-web.git
  - `tulivu-backend` → https://github.com/CalebKiragu/tulivu-backend.git
  - `tulivu-packages` → https://github.com/CalebKiragu/tulivu-packages.git
- **Shared packages wiring:** `packages/` in `tulivu-web` and `tulivu-backend` is now a git submodule pinned to `tulivu-packages` (`main` commit at time of wiring). CI/deploy checkouts updated with `submodules: recursive`; READMEs updated. Vendored copies removed.
- **Sanity check after wiring:** web and backend typechecks pass.
- **Still requires your access:** branch protection/required checks, GitHub repo vars/secrets + OIDC/AWS bootstrap, Amplify connection (main+dev, branch env vars), dev DNS/DB/SSM/host provisioning, and prod compose/ECR/SSM cutover with backup+rollback.

## 11. Physical rename + shared-host dev/prod (2026-11-28)

- **Lightsail physical rename completed:** `tulivu-prod` (snapshot `tulivu-prod-to-systems-2026-11-28`, available) → deleted after static IP detach → recreated as **`tulivu-systems`** (`small_3_0`, `us-west-2a`, key pair `tulivu-ssh`, dualstack). Static IP `tulivu-prod-ip` (`16.147.139.144`) reattached. Firewall ports 22/80/443 tcp + 443 udp restored. SSH verified with `tulivu-ssh.pem`.
- **Prod restored:** `tulivu-caddy`, `tulivu-postgres`, `tulivu-api` healthy on same host after recreate.
- **Dev/prod split on same host:** `tulivu_dev` DB/user created; `/home/ubuntu/tulivu.env.dev` created (isolated SESSION_SECRET, dev URLs/CORS/DB); Caddy dev host `dev-api.tulivu.app` enabled; `tulivu-dev-api` running on `127.0.0.1:8788` (384m/0.5cpu) with healthcheck. Prod remains on `127.0.0.1:8787`.
- **DNS:** `dev-api.tulivu.app` A → `16.147.139.144`; `dev.tulivu.app` CNAME → `dev.d1od9e2r6kgpgt.amplifyapp.com`.
- **Amplify:** `dev` branch created (DEVELOPMENT, auto-build, `VITE_API_BASE_URL=https://dev-api.tulivu.app`). Caveat: Amplify app still connected to old `CalebKiragu/tulivu` repo; repoint to `tulivu-web` and configure dev custom domain association as needed.
- **Verification:** prod and dev local/public `/api/health` return 200.
