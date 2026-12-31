# AGENTS.md

Instructions for AI coding agents working in this repository.

## What This Is

DEF (Dueling Experts Framework) is a TypeScript (ESM) CLI that orchestrates turn-based conversations between programmatic AI CLIs (Claude Code and Codex) across **plan -> implement -> review** phases. A localhost HTTP server serves a React watcher UI (`src/ui/`) for live observation and human interjection. On completion in `edit` mode, DEF pushes the worktree branch and opens a PR via `gh`.

### Important Disambiguation: "Agents" Means Programmatic Agents

This repo IS a multi-agent orchestrator. Discussions of agents, reviewers, or tool access in this codebase always refer to the child processes spawned by `src/agent.ts` — never to the coding assistant editing this repo. Change agent capabilities in `src/agent.ts` and `src/context.ts`, never in assistant settings files.

## Commands

```sh
npm install                                      # Installs root + UI deps and builds UI (via prepare -> scripts/dev-setup.js)
npm start -- --topic "Your topic"                # Run DEF (supports --mode edit|planning, --impl, --agents, --review-turns, --no-pr, --no-fast, --no-worktree)
npm start -- history [--json]                    # List past sessions
npm start -- show <session-id-or-prefix>         # Show session details
npm start -- explorer                            # Standalone multi-session browser UI
npm test                                         # Run backend tests (node:test via tsx)
npx tsx --test src/__tests__/validate.test.ts    # Run a single backend test file
npm run typecheck                                # Type-check backend (tsc --noEmit)
npm run build                                    # Compile backend to dist/ (tsc -p tsconfig.build.json)
npm run dev:ui                                   # Dev watcher UI (Vite hot reload)
npm run dev:ui:mock                              # Dev watcher UI in mock mode
npm run build:ui                                 # Build watcher UI to src/ui/dist/
cd src/ui && npm run test:e2e                    # Playwright e2e tests (mock mode)
cd src/ui && npm run test:e2e:ui                 # Playwright e2e (interactive UI)
```

## Architecture & Key Boundaries

- **Runtime & packaging:** Node.js 20+ ESM. In dev checkouts, `bin/def` checks UI staleness (auto-rebuilding `src/ui/` if needed) and runs `src/index.ts` via `tsx`; published packages run compiled `dist/index.js` (`prepublishOnly` compiles backend + UI and copies UI assets via `scripts/copy-ui-dist.js`).
- **Minimal runtime dependencies:** Keep root runtime deps minimal — currently five: `gray-matter`, `js-yaml`, `picocolors`, `@clack/prompts`, `gradient-string`.
- **Core modules (`src/`):** `index.ts` / `cli.ts` (CLI & subcommands), `orchestrator.ts` (phase/turn loop & internal recovery helpers), `agent.ts` (provider CLI spawning & model tiers), `context.ts` (phase-aware prompt assembly), `validation.ts` (YAML frontmatter parsing/validation), `session.ts` (session CRUD & SIGINT shutdown), `worktree.ts` (git worktree lifecycle), `pr.ts` (branch push & `gh pr create`), `server.ts` (localhost HTTP API + static UI), `registry.ts` (cross-repo discovery via `~/.def/known-repos`), `util.ts` (`atomicWrite`, `killChildProcess`).
- **Session layout (`.def/sessions/<uuid>/`):** `session.json` (authoritative state), `turns/` (`turn-NNNN-agent.md`), `artifacts/` (`decisions.md`, `diff-NNNN.patch`, `pr-body.md`), `runtime/` (ephemeral `prompt.md` / `output.md`), and `logs/`.
- **Reference docs:** `references/` is committed, versioned knowledge for implementing agents (e.g., `references/playwright-guide.md`). `docs/` is gitignored for local session artifacts. Ground `references/` updates in the tracked main branch with concrete repo paths and endpoints.
- **Design context:** See [`.impeccable.md`](./.impeccable.md) for UI work (mission-control aesthetic, calm/glanceable density, content-first, semantic color only).
- **Releases:** Automated via `release-please` (`.github/release-please-config.json`) driven by conventional commit prefixes.

## Hard Rules

- **Use `atomicWrite()` (`src/util.ts`)** for `session.json`, turn files, and artifacts (crash-safety boundary). Ephemeral/debug files use plain `writeFile`.
- **Update session state via `session.update()`**, never by writing `session.json` directly.
- **Never bypass frontmatter security:** `gray-matter`'s JS/CoffeeScript engines are disabled in `src/validation.ts`. Write frontmatter manually via `yaml.dump()`, never `matter.stringify()`, to prevent injection via embedded `---` blocks.
- **Never hand-author canonical turn metadata or emit `status: error`:** The orchestrator overwrites `id`, `turn`, `from`, and `timestamp` and is the sole writer of `error` turns.
- **Use `killChildProcess()` (`src/util.ts`)** to terminate agent child processes (handles Windows tree cleanup via `taskkill /T /F`).
- **List new backend test files explicitly in `package.json`'s `test` script** (no shell globs) for Windows compatibility. Tests use `node:test` via `tsx` with no mocking framework.
- **All DEF sessions are equal:** The session that launches the explorer is not special.
- **Do not assume a clean git tree:** Never revert, discard, or commit unrelated changes.

## Session Lifecycle & Protocol

- **Single-use CLI runs:** Each `def` invocation creates a new session (there is no CLI resume command). `SIGINT` marks the session `completed`, commits uncommitted worktree changes, removes the worktree, and preserves the branch. (`orchestrator.ts` retains internal state/usage recovery helpers covered by `recovery*.test.ts`.)
- **Plan phase:** Agents alternate debating the topic. Emitting `status: decided` signals consensus; both agents must emit `decided` to advance (a `complete` contests and continues debate without resetting turn count). `decided` and `done` are downgraded to `complete` if `turnCount < 2`.
- **Implement phase (`edit` mode):** At plan -> implement transition, an isolated worktree is created at `.def/worktrees/<sessionId>` on branch `def/<short-id>-<slugified-topic>` (unless `--no-worktree`), and `session.target_repo` swaps to it. The `--impl` agent (default: `claude`) edits with full tool access; the orchestrator captures `artifacts/diff-NNNN.patch` and commits changes after each implement turn.
- **Review phase:** The non-implementing agent reviews the diff and emits `status: decided` with `verdict: approve` or `verdict: fix` (or `status: done` to approve). `fix` cycles back to implement until approved or `--review-turns` (default: 6) is reached.
- **Automatic PR creation:** On `edit`-mode completion with commits beyond `base_ref`, `src/pr.ts` pushes the branch and opens a PR via `gh pr create` (unless `--no-pr`).
- **Human pause & retries:** `needs_human` pauses for UI interjection (same agent resumes) or exits headless. Agent invocation and frontmatter validation each get one automatic retry (skipped if end-session is pending) before writing an `error` turn.
- **Context budget:** `src/context.ts` enforces a 400K-character budget (~100K tokens), keeping newest turns first; only `decisions` arrays survive truncation. Review diffs are capped at 50K characters.

## Agent Invocation (`src/agent.ts`)

- **Claude:** Plan/review uses `-p ... --allowedTools Read Glob Grep "Bash(gh:*)" "Bash(git log *)" "Bash(git diff *)" "Bash(git show *)" "Bash(ls *)" --dangerously-skip-permissions` (read-only). Implement uses `--allowedTools "*"`. Prompt piped via stdin.
- **Codex:** Plan/review uses `codex exec --sandbox read-only --ephemeral --skip-git-repo-check -o <path>`. Implement uses `--full-auto`. Prompt via stdin, output read from `-o` file.
- **Tiers & limits:** Full (`opus` / `gpt-5.4`), mid (`sonnet`), fast (`haiku` / `gpt-5.1-codex-mini`). `--no-fast` forces full tier. 900s timeout (SIGTERM -> 5s -> SIGKILL), 5MB stdout cap, `shell: true` on Windows for `.cmd` shims.

## Localhost API & Security (`src/server.ts`)

Endpoints: `GET /api/sessions`, `GET /api/sessions/:id/turns`, `GET /api/turns`, `GET /api/events`, `GET /api/attempts`, `POST /api/interject` (10K char limit), `POST /api/end-session`.

Server binds strictly to `127.0.0.1`, validates `Host` and `Origin` headers (DNS rebinding / CORS defense), guards static files against directory traversal, and requires JSON `Content-Type` on `POST` (CSRF defense).
