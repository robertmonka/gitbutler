# GitButler Agent Instructions

GitButler is a Rust/Svelte/React/TypeScript monorepo.

## Repo Map

- `crates/` - Rust crates.
- `crates/but-gpui/` - the GPUI desktop client.
- `apps/desktop/` - Tauri/Svelte desktop app.
- `apps/web/` - Svelte web app.
- `apps/but-ui-pantry/` - the pantry, the design system's site.
- `packages/` - shared TypeScript packages, including the SDK.
- `packages/ui-svelte/` - the components the desktop and web apps use.
- `packages/but-ui/`, `packages/but-ui-react/`, `crates/but-ui-gpui/` - the design system:
  tokens, React components, and their GPUI counterparts.
- `e2e/` - Playwright, WebdriverIO, and blackbox end-to-end tests.

## Commits and PRs

Do not leave agent creditation in PRs or Commit messages. These are disallowed
in GitButler repos.

## The Pantries

- "The pantry" is the design system's site: the design notes and every
  component in its states. Run it with `pnpm -F @gitbutler/but-ui-pantry dev`
  (port 6007). It's hosted at <https://pantry.gitbutler.com> from master, and
  a pull request that changes it gets a Vercel preview.
- "The GPUI pantry" is the GPUI client's window of the shared controls. Drive
  it with the `gpui-screenshots` skill (`drive.sh run --stories`).

## Working Style

- Before declaring shared behavior done, check each applicable surface and contract
  (desktop, the GPUI client, web, CLI/TUI, SDK types, and docs) and update it or
  explicitly determine that it is unaffected.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
