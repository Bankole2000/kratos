# Platform Core

Pilot Cockpit for managing multiple software development projects.

The shared foundation for every app in the portfolio: one Rust server and one API that track projects, serve reference data, collect metrics and issue API keys, with an SDK for each language. Code name kratos. See [docs/platform-core.md](docs/platform-core.md) for the overview and guiding principles.

## Using this template (delete this section after setup)
This repository was created from an idea-to-MVP starter kit for solo developers and teams of 2–5. It assumes a monorepo with one or more apps (e.g. web, API, mobile); a single-app project simply has one app. The kit does not provision GitHub configuration or deployment; the CI and Dependabot files are intentionally disabled (`.example`) until real commands are configured.

1. Complete `docs/PRD.md`, then `docs/DESIGN.md` and `docs/TECHNICAL.md`. TECHNICAL.md decides which apps exist and the monorepo tooling (ADR-001).
2. Complete `docs/TESTING.md` and draft `docs/DEPLOYMENT.md` before planning work.
3. Complete `docs/ROADMAP.md`; customize `AGENTS.md`, `docs/GITHUB.md` and `.github/CODEOWNERS`.
4. Have a human review every document (see [Reviewing documents](#reviewing-documents)) until each one is Approved.
5. Create the repository and GitHub Project. Optionally run `bash scripts/setup-github.sh --apps <app1,app2,…>` to create labels, milestones and Project fields (the project setup review prints the exact command), then finish the manual steps it prints.
6. In milestone M0, create each app from `templates/app/` and each shared package from `templates/package/` (see [Repository layout](#repository-layout)), set up `infra/` if the project uses infrastructure-as-code, and fill in the [Commands](#commands) table. Then rename `.github/workflows/ci.yml.example` to `ci.yml`, `.github/workflows/release.yml.example` to `release.yml` and `.github/dependabot.yml.example` to `dependabot.yml`, adjusting each to your apps.
7. Ask a planning agent to generate issues for the first milestone. Review and approve each issue before execution.
8. Implement, test, review, merge and deploy incrementally.


## Repository layout
Platform Core's layout (created in M0; `apps/mcp` and `sdks/python` come later):

```
apps/
  api/            Rust (Axum) server: all reads and writes
  web/            Nuxt: dashboard on the web (SSR)
  app/            Vue 3 + Vite inside Tauri 2: desktop (Windows/macOS/Linux) and mobile (Android/iOS)
  mcp/            Rust MCP server for AI agents (v2)
packages/
  ui/             Vue + Vuetify screens, components and composables shared by web and app
  api-client-ts/  TypeScript client generated from the OpenAPI spec
  types/          Rust crate of shared domain types
sdks/
  ts/  dart/  rust/  python/   Published SDKs (npm, pub.dev, crates.io, PyPI)
openapi/          Generated openapi.json, committed: the API contract
```

Cargo workspace: `apps/api`, `apps/mcp`, `packages/types`, `sdks/rust`, `apps/app/src-tauri`. pnpm workspace: `apps/web`, `apps/app`, `packages/ui`, `packages/api-client-ts`, `sdks/ts`.

General layout of the starter template:

```
apps/<app>/          Deployable apps, e.g. apps/web, apps/api, apps/android, apps/desktop
  AGENTS.md          App-specific agent instructions (stack, commands, boundaries)
  CLAUDE.md          Imports AGENTS.md for Claude Code
  CHANGELOG.md       The app's release history; each app is versioned separately
  .env.example       The app's configuration variables
packages/<name>/     Shared code, e.g. packages/api-contract, packages/design-tokens
  AGENTS.md          Purpose, consumers and change rules
  CLAUDE.md          Imports AGENTS.md for Claude Code
infra/               Infrastructure-as-code for all environments (optional)
  AGENTS.md          Infrastructure rules: plan, never apply without approval
docs/                Project-wide documents; one set for all apps
templates/app/       Starting files for a new app; copy to apps/<app>/
templates/package/   Starting files for a new package; copy to packages/<name>/
templates/infra/     Starting files for infra/
.github/workflows/   ci.yml (every PR) and release.yml (tagged releases, signed native builds)
tools/, scripts/     Repository tooling
```

App, package and infra folders are created by M0 tasks, not shipped empty. The workspace tool (pnpm/npm workspaces, Turborepo, Nx, uv, Gradle, …) is chosen in `docs/TECHNICAL.md` (ADR-001), and the infrastructure tool in ADR-002.

## Conventions
- **Features:** `docs/FEATURES.md` lists what the product lets each user do, and feeds the PRD. `node scripts/check-features.mjs` checks its references, the PRD's links to it and the milestones (ROADMAP.md lists the journeys each one delivers); `--write` regenerates its generated parts. CI runs it.
- **Agent workflow:** `scripts/agent help` lists the commands (docs/GITHUB.md, Agent workflow). Run agents with `scripts/agent swarm --workers 2 --reviewers 1 --wait 120`; `scripts/agent digest` shows what needs you; `node --test scripts/test/` tests the scripts.
- **Placeholders:** text wrapped in double curly braces marks something to fill in. Run `bash scripts/check-placeholders.sh` to list any that remain (`templates/` and `docs/reviews/` are skipped). Write `TBD` for genuine unknowns; TBD is never an approved decision.
- **Document status:** every document in `docs/` has a header with Status, Owner, Version and Last updated. Status moves Draft → In review → Approved → Superseded. Material changes to an Approved document return it to In review and bump the version.
- **IDs:** requirement and artifact IDs (`OBJ-`, `FR-`, `NFR-`, `BR-`, `FLOW-`, `UI-`, `API-`, `ADR-`, `TC-`, `TASK-`) are stable. Never renumber or reuse an ID; mark removed items as deprecated instead.
- **Apps:** app names (`web`, `api`, `android`, `desktop`, …) are used consistently in folder names, `app:` labels, commit scopes (`feat(web): …`), CI job names and release tags (`web-v1.2.0`). Packages and `infra` use the same names as commit scopes.
- **Configuration:** anything in a web, mobile or desktop app's configuration ships to users and is public. Only server-side apps may hold secrets.
- **Scripts:** run scripts as `bash scripts/<name>.sh`. This works on Windows (Git Bash), macOS and Linux without needing the executable bit, which Git on Windows does not set.
- **Single sources of truth:** commands live in the [Commands](#commands) table below; milestones in `docs/ROADMAP.md`; task status in the GitHub Project.

## Reviewing documents
Documents drafted or changed by an agent are reviewed by a human with `tools/doc-reviewer.html`:

1. Run `node tools/review.mjs`. It opens the doc reviewer in your browser, straight onto the documents: `README.md`, `AGENTS.md`, `docs/*.md` and the saved reviews in `docs/reviews/` (shown read-only). Documents are read fresh every time you press **reload**, and reviews save straight into `docs/reviews/`, in any browser. The groups and folders are set at the top of `tools/build-bundle.mjs`; add more there (e.g. an `experiments/` group). Type your name at the top so your reviews record it. (Without the server: run `node tools/build-bundle.mjs` and open `tools/doc-reviewer.html` from disk; Chrome and Edge then ask once for the project folder when saving.)
2. Fill in **Project setup** first: project name, repository, owners, apps and conventions. These facts are used across many files, including CODEOWNERS, CI and the GitHub setup script; the repository and default branch are detected from `.git` where possible. They answer the matching placeholders in every document.
3. Each document card has **Read** and **Review**. **Read** shows the document rendered, with contents, search, Mermaid diagrams and working links between documents; double-click a paragraph, row or list item (or use its **Review** button) to decide on it. **Review** goes item by item (keys `1` `2` `3` decide, arrows move, `A` adds an item). Only what changed is shown: items you accepted in an earlier review and that are unchanged since are carried forward (the review files in `docs/reviews/` record them), and boilerplate (the document header, introduction, "How this file works", "Approval") is approved with the document. Items that need a decision, and items the agent asks you to look at, come first ("Decisions first"; switch to "Document order" in the review header). Flag or modify what needs to change, fill in short placeholders (commands, names, URLs), add missing items, and give the document a verdict. Open placeholders are highlighted; those answered by setup or filled in turn green. **More options** on a card holds the bulk actions: **✓ Accept rest** accepts everything you haven't decided on (also in the review header, and **✓ All** next to a section heading; the review file notes how many items were accepted that way), **Approve as drafted** accepts everything undecided and sets the verdict to Approved in one step (the agent then records that approval in the document), and **Review everything** shows every item again. In `FEATURES.md`, **+ Add item** builds a feature from the lists with dropdowns ("+ New" adds a user, action, resource, surface or journey) or takes one described in words. Progress is saved in the browser, so you can stop and come back.
4. Open **Export reviews**. The setup and each reviewed document get one file for `docs/reviews/` (e.g. `2026-11-25-project-setup.md`, `2026-11-25-PRD.md`). **Save** writes it there; a document whose review asks for nothing new since its last file is not saved again. **Submit as pull request** (shown once the repository is known) opens GitHub with the file ready in `docs/reviews/`: choose *Create a new branch… and start a pull request*, or *Propose changes* without write access; long reviews are copied to the clipboard to paste in. Or **Download** the files and move them into `docs/reviews/`. Commit them (or merge the pull request).
5. The editor agent in `scripts/agent swarm` applies open reviews (or ask an agent to). It edits the documents, records a resolution for each entry (see AGENTS.md, "Applying doc reviews") and opens a pull request, which you review and merge: document changes are high risk.
6. Repeat until the verdict is Approved. A verdict of Approved with changes counts as approval once the agent has applied every requested change as written; the agent then sets Status to Approved.

To avoid holding up building, the owner may approve a document as drafted and review its sections when the milestone that needs them is planned; the Approval section records which was done.

## Local development
- Prerequisites: [rustup](https://rustup.rs/) (the toolchain, Rust 1.100.0 with rustfmt and clippy, is pinned in `rust-toolchain.toml` and installed automatically), plus `sqlx-cli` (`cargo install sqlx-cli --version 0.9.1 --locked --no-default-features --features rustls,postgres`, the version CI uses); Node.js 26 (`.nvmrc`) with pnpm 12.23.0 (`packageManager` in `package.json`; install with `npm install -g pnpm@12.23.0`, since Node 25 and later no longer bundle Corepack); Docker for local Postgres; the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/) for your OS; Android Studio with the NDK for Android builds; Xcode on macOS for iOS builds; the Dart SDK for `sdks/dart`.
- Configure: for each app, copy `apps/<app>/.env.example` to `apps/<app>/.env` and supply local values. The root `.env.example` covers repository-wide tooling (docker compose, the `sqlx` CLI and macros): `cp .env.example .env`.
- Database: `docker compose up -d` starts Postgres 17 on `127.0.0.1:5432` (data in a named volume; trust auth with no password, for local development only). Then apply migrations with `sqlx migrate run --source apps/api/migrations`. `DATABASE_URL` in `.env` is also used at compile time to check SQLx queries; without a database, build with `SQLX_OFFLINE=true` to use the committed `.sqlx/` data. Stop Postgres with `docker compose stop`.
- Local infrastructure: `docker-compose.yml` (committed) holds only what Platform Core needs, which today is Postgres. Anything else you want locally (Redis, RabbitMQ, Neo4j, MongoDB, EventStoreDB, admin tools) goes in your own `docker-compose.override.yml`, which is gitignored. Docker Compose loads it automatically, so `docker compose up -d` still starts everything. Keep each extra service commented out until a task needs it, publish ports on `127.0.0.1` only, and keep passwords in your untracked `.env`. A service is added to the committed file only when an approved task (with an ADR) makes Platform Core depend on it.

## Commands
This table is the single source of truth for project commands. Other documents and agents refer here. Use the "All apps" row to check everything before a PR; use an app's row when working inside that app. There is one row per app, package with its own checks, and `infra`; add or delete rows to match. Write N/A where a command doesn't apply.

CI (`.github/workflows/ci.yml`, since TASK-010) runs these commands on every PR for the parts it changes, so every row is checked by CI. Start Postgres first with `docker compose up -d` and run the api migrations (see Local development); `cargo test -p api` needs it running and `DATABASE_URL` in the root `.env`.

Install everything (repo root): `pnpm install` (Cargo fetches Rust dependencies on first build). Format everything: `pnpm format`.

Repository scripts:
- Review documents: `node tools/review.mjs` (the doc reviewer, live, saving into `docs/reviews/`)
- Setup status and the next step: `scripts/agent doctor`
- Agent workflow: `scripts/agent <command>` (or `node scripts/agent.mjs`; in cmd or PowerShell, `scripts\agent.cmd`); `scripts/agent help` lists the commands (docs/GITHUB.md, Agent workflow)
- Run agents: `scripts/agent swarm --wait 120` (workers, reviewers, fixers and editors), or one loop: `scripts/agent loop --role work --name worker-1` (docs/GITHUB.md, Running agents)
- What needs you: `scripts/agent digest` (`--watch 300` to keep it open), or the "[Digest] Needs me" issue
- Tidy up and catch stalled work: `scripts/agent cleanup`

| App | Run locally | Test | E2E | Lint | Typecheck | Build | Migrations |
|---|---|---|---|---|---|---|---|
| All apps (repo root) | — | `pnpm test` (`cargo test --workspace`, then each package's `test`) | `pnpm e2e` (none yet: web E2E arrives in M1) | `pnpm lint` (rustfmt, clippy for the whole workspace, each package's lint, Prettier) | `pnpm typecheck` | `pnpm build` | — |
| api | `cargo run -p api` | `cargo test -p api` (includes the OpenAPI spec check) | N/A | `cargo fmt --all --check`, `cargo clippy -p api --all-targets -- -D warnings` | N/A (compiler) | `cargo build -p api --release` | `sqlx migrate run --source apps/api/migrations` |
| web | `pnpm --filter web dev` (http://localhost:13000; api URL from `NUXT_PUBLIC_API_BASE_URL`) | `pnpm --filter web test` | TBD (Playwright, with the first M1 journey) | N/A (Prettier from the root) | `pnpm --filter web typecheck` | `pnpm --filter web build` (run with `pnpm --filter web preview`) | N/A |
| app | `pnpm --filter app tauri dev` (Android: `pnpm --filter app tauri android dev`, needs the variables in apps/app/AGENTS.md; iOS: `tauri ios dev`, macOS only) | `pnpm --filter app test` (and `cargo test -p app`) | TBD (ADR in M0) | `cargo clippy -p app --all-targets -- -D warnings` (front end: Prettier from the root) | `pnpm --filter app typecheck` | `pnpm --filter app tauri build` (unsigned desktop build; Vite only: `pnpm --filter app build`; Android: `pnpm --filter app tauri android build --debug --apk`) | N/A |
| ui | N/A | `pnpm --filter ui test` (Vitest, happy-dom) | N/A | N/A (Prettier from the root) | `pnpm --filter ui typecheck` (vue-tsc) | N/A (consumed as source by web and app) | N/A |
| types | N/A | `cargo test -p types` | N/A | `cargo clippy -p types --all-targets -- -D warnings` | N/A (compiler) | N/A | N/A |
| api-client-ts | N/A | `pnpm --filter api-client-ts test` (includes `check:generated`) | N/A | N/A (Prettier from the root) | `pnpm --filter api-client-ts typecheck` | N/A (consumed as source; regenerate with `pnpm --filter api-client-ts generate`) | N/A |
| sdk-ts (M3) | N/A | `pnpm --filter sdk-ts test` | N/A | `pnpm --filter sdk-ts lint` | `pnpm --filter sdk-ts typecheck` | `pnpm --filter sdk-ts build` | N/A |
| sdk-dart (M4) | N/A | `dart test` (in sdks/dart) | N/A | `dart analyze` | N/A | N/A | N/A |

Generated files: `cargo run -p api -- openapi > openapi/openapi.json` (spec), `pnpm --filter api-client-ts generate` (TypeScript client, from the committed spec), `cargo sqlx prepare --workspace -- --all-targets` (SQLx query data, including queries in tests; needs Postgres running). CI checks it with `cargo sqlx prepare --workspace --check -- --all-targets -p api -p types` (scoped to the crates that use SQLx, so Linux runners don't need the Tauri system packages). `cargo test -p api` fails when the committed spec is out of date (`apps/api/tests/openapi.rs`), and `pnpm --filter api-client-ts check:generated` (run by its `test`) when the client is out of date; run the spec command from the repo root in a POSIX shell such as Git Bash (Windows PowerShell 5.1 `>` writes UTF-16).

Bruno (api): `pnpm bruno:run` runs the collection in `apps/api/bruno/` against a running api (`local` environment, `http://127.0.0.1:18080`); `pnpm bruno:check` fails when an endpoint in `openapi/openapi.json` has no request in the collection. See [Trying the api with Bruno](#trying-the-api-with-bruno).

Infrastructure: none yet (ADR-002, depends on D1).

## Trying the api with Bruno
`apps/api/bruno/` is a [Bruno](https://www.usebruno.com/) collection for the api, in the OpenCollection YAML format that Bruno 4.x uses (one `.yml` file per request). Its requests carry assertions, so they double as smoke tests.

- In the app: Bruno 4.x, **Open Collection**, choose `apps/api/bruno`, select the `local` environment (`baseUrl` = `http://127.0.0.1:18080`) and send a request.
- From the terminal: start the api (`cargo run -p api`), then `pnpm bruno:run`. It runs `bru run --env local` through `pnpm dlx @usebruno/cli@4.1.0`, so nothing is installed. Point it at another port with `pnpm bruno:run --env-var baseUrl=http://127.0.0.1:18081`.
- Keeping it in step with the spec: the collection was generated from `openapi/openapi.json` with `bru import openapi` and then curated. Every new or changed endpoint adds its request (with assertions) in the same PR; `pnpm bruno:check` fails when one is missing. To start a request for a new endpoint, import the spec into a scratch folder (`pnpm dlx @usebruno/cli@4.1.0 import openapi --source openapi/openapi.json --output <scratch dir>`) and copy the generated `.yml` file across.
- Secrets (keys, tokens, the admin password; none yet) never go in committed files: mark the variable **Secret** in the Bruno environment (its value stays on your machine), or put it in an untracked `apps/api/bruno/.env` (gitignored) and refer to it as `{{process.env.NAME}}`.

## Documentation
- [Project overview and guiding principles](docs/platform-core.md)
- [Product requirements](docs/PRD.md)
- [Design](docs/DESIGN.md)
- [Technical specification](docs/TECHNICAL.md)
- [Roadmap](docs/ROADMAP.md)
- [Testing](docs/TESTING.md)
- [Deployment and operations](docs/DEPLOYMENT.md)
- [GitHub protocol](docs/GITHUB.md)
- [Agent instructions](AGENTS.md) (each app, package and `infra/` also has its own AGENTS.md)
- Changelogs: `apps/<app>/CHANGELOG.md`
- [Document reviews](docs/reviews/)

## License
MIT. See [LICENSE](LICENSE). The SDKs are published under the same license.
