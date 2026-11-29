<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Installing Nimo (for AI agents)

This section is for an AI agent that a human has asked to **install or set up Nimo**. Follow it
as a checklist. Nimo is an experimental research project — see [note.md](note.md) — so prefer the
documented commands over improvisation, and never claim a step succeeded until you have verified it.

## Rules for the installing agent

1. **Never invent a credential.** No API key, MongoDB URI, or `JWT_SECRET` may be guessed, faked, or
   placeholder-substituted. If a required value is missing, stop and ask the human for it.
2. **Never write a secret into a tracked file.** `apps/server/.env` is gitignored; `~/.nimo/server.env`
   is written with mode `0600`. Do not put keys in `AGENTS.md`, `README.md`, a commit, or a chat
   transcript.
3. **Do not paste setup output into a model chat.** `nimo setup --check` and `nimo doctor` print the
   MongoDB URI **in full, including the password** (`apps/cli/src/lib/server-env.ts` →
   `describeEnvValue`). Redact it before it reaches a provider.
4. **Prefer the non-interactive path.** `nimo setup --yes` reads the environment and never prompts,
   so it works from a script or an agent session. `--check` writes nothing and is safe to re-run.
5. **Verify, do not assume.** A step is done only when `nimo doctor` reports `Ready` and
   `GET /health` responds.

## Step 0 — Decide which install the human wants

| Situation | What to do |
| --- | --- |
| The human has a hosted Nimo API | **Nothing to install.** Set `NIMO_API_URL` and run the CLI. The setup wizard is skipped automatically because a hosted API ships its own configuration. |
| The human wants to run the stack locally | Continue with Step 1. This is the only path that needs a clone, a database, and a provider key. |

## Step 1 — Check prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| Node.js | `>=20.9.0` | Everything |
| pnpm | `11.25.0` | Workspace install and scripts |
| Bun | `>=1.3.0` | The CLI (`apps/cli`) only |

The authoritative versions live in the root `package.json` (`engines`, `packageManager`).
`corepack enable` makes pnpm honour the pinned version automatically. Bun: <https://bun.sh>.

If any tool is missing or older, install or upgrade it **before** continuing — do not work around a
version mismatch.

## Step 2 — Clone and install

```bash
git clone https://github.com/Kabirconnects/NIMO.git
cd NIMO
corepack enable
pnpm install
```

`pnpm install` is enough for development; the CLI is TypeScript + JSX and is executed by Bun at
runtime, so no build step is required to start it.

> `pnpm-workspace.yaml` deliberately sets `allowBuilds: better-sqlite3: false`. That is expected —
> `better-sqlite3` ships prebuilt native binaries under `prebuilds/` for every supported platform, so
> skipping the install script is correct. If `pnpm install` reports `ERR_PNPM_IGNORED_BUILDS`, that
> is **not** a failure.

## Step 3 — Configure (non-interactive)

Nimo needs four things before the API can answer a prompt:

| Value | Required | Notes |
| --- | --- | --- |
| `JWT_SECRET` | Yes | ≥ 32 characters. `nimo setup` generates one (48 random bytes, hex) — never hand-write it. |
| `MONGODB_URI` | Yes | MongoDB connection string. **Not validated by the Zod schema**, so a missing value lets the server boot and then fail on the first database call. |
| `AI_MODEL` | Yes | A model ID from `packages/agents/src/models/registry.ts`. |
| One provider key | Yes | Only the key for the provider of `AI_MODEL`. Ollama needs none. |

Ask the human for the missing values, then run:

```bash
export MONGODB_URI="mongodb+srv://…"
export AI_MODEL="anthropic/claude-sonnet-4-5"
export ANTHROPIC_API_KEY="…"

bun apps/cli/src/index.tsx setup --yes
```

Notes:

- In a **source checkout** the `nimo` binary is not on `PATH`. Use `bun apps/cli/src/index.tsx <cmd>`
  (the `bin/nimo.mjs` shim exists but the package is `private` and is not published).
- `setup` writes `~/.nimo/server.env` (mode `0600`) **and** `apps/server/.env`, so both the CLI and a
  directly-run server see the same values. Override the file location with `NIMO_SERVER_ENV`.
- `setup` is safe to re-run and never overwrites a working value by accident. `--check` reports
  without writing; `--force` rotates `JWT_SECRET` (which signs existing users out).
- The interactive wizard is available for a human at a terminal: `bun apps/cli/src/index.tsx setup`.

## Step 4 — Start it and verify

```bash
bun apps/cli/src/index.tsx doctor   # config + API health report
bun apps/cli/src/index.tsx api      # start the API only
```

`doctor` must end with `Ready.` Then confirm the API directly:

```bash
curl http://localhost:5000/health
```

Run a first prompt through the API:

```bash
curl -X POST http://localhost:5000/agent \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Say hello","mode":"Chat"}'
```

### Command surface

| Command | What it does |
| --- | --- |
| `nimo` | Starts the API if needed, then opens the chat |
| `nimo api` | API only |
| `nimo dashboard` (`nimo dash`, `nimo web`) | API + web dashboard |
| `nimo doctor` (`nimo check`) | Runtime, configuration, and API health |
| `nimo setup` (`nimo init`) | Configure; `--check` / `--yes` / `--force` |
| `nimo help`, `nimo version` | Usage and version |

Inside the chat: `/setup`, `/models`, `/doctor`.

### Running the pieces directly

```bash
pnpm --filter @workspace/server dev   # API on its own  (tsx watch)
pnpm --filter @workspace/cli dev      # CLI on its own  (Bun, watch mode)
pnpm --filter web dev                 # Web UI (Vite) — needs apps/web/.env
```

## Step 5 — Point Nimo at the user's code (important)

**Nimo's file tools are confined to a single workspace root.** By default that root is `~/.nimo`,
which means the agent can read and write **nothing** in the user's actual project — it will say the
path is outside its workspace. To make Nimo operate on a real repository, set the root explicitly and
keep the database somewhere else:

```bash
export AGENT_WORKSPACE="/abs/path/to/project-root"   # NIMO_WORKSPACE is an accepted alias
export PAME_DB_PATH="$HOME/.nimo/pame.db"             # otherwise the DB lands inside the project
```

`AGENT_WORKSPACE` is the only thing that widens the sandbox; `PAME_DB_PATH`, `PAME_DATA_DIR`, and
`PAME_OWNER_ID` only move or scope the database. Tell the human this explicitly — it is the single
most common reason a Nimo install "cannot see my project".

## Step 6 — Verify the install end to end

```bash
pnpm typecheck
pnpm --filter @workspace/memory test:all   # must never touch the real ~/.nimo/pame.db
pnpm --filter @workspace/server test
```

Memory suites use isolated temporary databases. If you need to run the server against a disposable
store instead of the real one:

```bash
AGENT_WORKSPACE=.tmp/nimo-test \
PAME_DB_PATH=.tmp/nimo-test/pame.db \
pnpm --filter @workspace/server dev
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `MONGODB_URI is not configured` | Thrown by `packages/db/src/client.ts` at first use; it is **not** in the Zod env schema, so boot succeeds and the failure appears later | Set `MONGODB_URI` in `~/.nimo/server.env` or `apps/server/.env`, then restart the API |
| `Invalid environment variables` / `JWT_SECRET must be at least 32 characters` | Zod validation at import (`apps/server/src/lib/env.ts`) | Run `nimo setup` — it generates a valid secret |
| `AI_MODEL is required` | Same Zod gate | Set `AI_MODEL` to an ID from `packages/agents/src/models/registry.ts` |
| CLI cannot reach the API | Port mismatch: the CLI and `setup` default to **5000**, but the bare server defaults to **4000** when `apps/server/.env` has no `PORT` | Set `PORT` in the env file, or point `NIMO_API_URL` at the right port |
| `nimo: Bun is required but was not found on PATH` | The CLI is TypeScript + JSX | Install Bun, or set `NIMO_BUN` to its path |
| `bun: command not found` / no `nimo` command | The CLI package is `private` and not published | Use `bun apps/cli/src/index.tsx <cmd>` from the checkout |
| Agent says a path is "outside my workspace" | Sandbox root is `~/.nimo` | Set `AGENT_WORKSPACE` (Step 5) |
| Provider errors such as `429 free-models-per-day` | The free tier's daily cap | Use a different model or a funded key; Nimo has no automatic provider fallback |

## Where things live after setup

| Path | Contents |
| --- | --- |
| `~/.nimo/server.env` | Server configuration and secrets (mode `0600`); override with `NIMO_SERVER_ENV` |
| `~/.nimo/cli.json` | CLI preferences: API URL, model, effort, mode, session cookie; override with `NIMO_CLI_CONFIG` |
| `~/.nimo/pame.db` | The PAME memory store (SQLite + `-wal`/`-shm` sidecars) |
| `~/.nimo/logs/` | Server and agent logs |
| `~/.nimo/projects/` | Where Nimo's own workspace projects live |

## If the human asks for changes to Nimo itself

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [note.md](note.md) first. Preserve the project's stated
invariants — read-only recall, host-supplied identity, governed deletion, secret blocking — and
never weaken an existing assertion to make a change pass.
