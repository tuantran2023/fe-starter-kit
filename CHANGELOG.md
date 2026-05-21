# Changelog

All notable changes to `cc-starter-kit` will be documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-05-20

### Added — `ccsk init` redesign (8-step wizard)

- **Wizard state machine** (`src/wizard/state-machine.ts`). Each step is a pure function returning `next | prev | cancel`. Custom navigation lets users press `← Back` from any step to revise prior answers.
- **Step 1 — target dir** with `ccsk init .` shortcut that pre-seeds `process.cwd()` and skips the prompt.
- **Step 2 — detect existing project**. No more "Run full scaffold?" prompt unless `--scaffold` flag is explicitly passed; scaffold remains a power-user opt-in.
- **Step 3 — stack picker redesign**. SEO yes/no drives Next.js vs Vite. Recommended/Others grouped multiselect with `[ All recommended ]` toggle. Conditional i18n rendering sub-step (`SSR | SSG | CSR`) only fires when an i18n lib is selected. New "Type something…" free-text path queries the npm registry live (`/-/v1/search`) and resolves to `{name, version, description}` — no install, names land in CLAUDE.md.
- **Step 4 — MCPs** with `[ All MCPs ]` toggle (default = all selected).
- **Step 5 — Claude plugins** (`frontend-design`, `figma`, `skill-creator`, `feature-dev`). Installed non-interactively by deep-merging `.claude/settings.json` with `extraKnownMarketplaces` + `enabledPlugins`. If settings schema can't be verified, writes a `NEXT-STEPS.md` with `/plugin marketplace add` + `/plugin install` commands to paste into Claude Code.
- **Step 6 — agent skills** (`vercel-react-best-practices`, `ui-ux-pro-max`, `tanstack-query`, `ccsk-mp`). Per-skill strategy: `npx-add` (Vercel), `marketplace` (ui-ux-pro-max), `bundle-copy` (tanstack-query, ccsk-mp).
- **Step 7 — SDD frameworks** (SpecKit / GSD / BMAD). Opt-in; default = Skip.
- **Step 8 — preview** with orphan detection from prior `.ccsk/manifest.json`. Items previously installed but not in current selection are surfaced and left in place (no auto-removal).
- **`.ccsk/manifest.json`** captures full install state (`schemaVersion`, `ccskVersion`, kit, answers, stacks, mcps, plugins, skills, sddFrameworks) for future `ccsk update` / `ccsk doctor`.
- **CLAUDE.md section-aware merge** (`src/scaffold/claude-md-merge.ts`). Five `<!-- ccsk:<section>:start --> … <!-- ccsk:<section>:end -->` blocks (stacks, responsibilities, mcps, skills, plugins) — re-runs replace only inside markers, preserving user edits outside.
- **`ccsk-mp` skill** bundled from `~/.claude/skills/cphs-prompt`, rewritten to target Claude Code only.

### Changed

- `ccsk init` now defaults to `adapt` mode for empty directories — full scaffold is gated behind `--scaffold`.
- Skill installer rewritten to dispatch on a per-skill `install.yaml` (`templates/skills/<id>/install.yaml`) declaring one of three strategies.
- `tanstack-query` skill content fully bundled (was a 5KB SKILL.md placeholder; now full content with `rules/`).

### Removed

- `src/prompts/select-kit.ts`, `select-stack.ts`, `confirm-directory.ts` (replaced by wizard steps).

## [Unreleased]

### Added

- **Modular architecture docs (frontend kit).** Five framework-aware `docs/*.md` files ship inside every scaffolded project: `architecture.md`, `code-standards.md`, `codebase-map.md`, `design-patterns.md`, `setup-guide.md`. Cover the five-layer (`core/shared/modules/mocks/localization`) layout, dependency direction, provider composition, and a step-by-step manual scaffold recipe for both Next.js (App Router) and Vite + react-router. Conditional on i18n picks (`next-intl` vs `react-i18next`). `buildRenderVars` (`src/scaffold/claude-files.ts`) now derives `useNextJs`, `useVite`, `hasI18n`, `i18nLib` from `ctx.selectedStacks`. A new Handlebars `raw` helper (`src/scaffold/render.ts`) lets TSX code samples with literal `{{` survive compilation.
- **Modern React 2026 stacks (frontend kit).** Appended 10 new optional stacks to `templates/kits/frontend/kit.yaml`: `nuqs`, `jotai`, `ts-pattern`, `@dnd-kit/core`, `react-aria-components`, `@hookform/resolvers`, `swr`, `ky`, `immer`, `valtio`. All default unchecked in the picker; latest versions resolved from npm at install time with baked fallbacks.
- **Vercel React Best Practices workflow.** New recipe `templates/workflows/vercel-react-best-practices.yaml` runs `npx -y skills add vercel-labs/agent-skills` against the user's project (or `~/.claude` for global). Auto-discovered by the workflows loader — no code changes.
- **TanStack Query skill** vendored into the kit as `templates/skills/tanstack-query/` (manifest + SKILL.md). Picker auto-discovers it alongside `ui-ux-pro-max`.
- **Workflows category.** Third installable surface alongside MCPs and skills for workflow frameworks: speckit (GitHub spec-kit), BMAD-METHOD, GSD. Multi-select, all defaults unchecked, step is skippable. Missing prerequisites print an OS-specific install hint and skip — no auto-install of system dependencies. New `--no-workflows` CLI flag mirrors `--no-mcps` / `--no-skills`.
- Reference prompt templates are now copied verbatim into `<project>/.ccsk/templates/prompts/` instead of being run through Handlebars. The kit ships a `.ccsk/README.md` explaining the directory's purpose.
- `LICENSE` (MIT), `CLAUDE.md` (repo-level memory for ccsk itself), `CONTRIBUTING.md`, `.editorconfig`, `.nvmrc` (Node 20 LTS pin).
- GitHub Actions CI: matrix on `ubuntu-latest` / `macos-latest` / `windows-latest` × Node `20` / `22`. Runs `tsc` + smoke invocations of `ccsk --version`, `--help`, `init --help` on every push to `main` and on every PR.
- `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/{bug,feature}.yml`, `.github/dependabot.yml`, `.github/CODEOWNERS`.
- `docs/` directory: long-form architecture, codebase walkthrough, code standards, project roadmap.

### Changed

- README's compatibility section now reflects native Windows support (CI-verified) instead of the v0.1.0-only "best on WSL" caveat.
- **BREAKING:** Minimum Node version raised from `18.17` to `20`. The shipped `execa@9` (and other deps) import `node:events.addAbortListener` which was added in Node 20.5, so Node 18 + 19 never actually worked at runtime despite the previous `engines` field claiming support. CI matrix simplified to Node 20 + 22.
- GitHub username renamed `Bacdong` → `imnortheastt`. All in-repo references (`package.json` `repository.url`, install commands in `README.md` / `CONTRIBUTING.md` / `docs/`, `.github/CODEOWNERS`, CHANGELOG link footers) updated. Local git remote moved to `git@github.com:imnortheastt/cc-starter-kit.git`. Commit author identity (Crystal D. &lt;duongdong2203@gmail.com&gt;) is unaffected by the rename.
- `package.json` `author` field changed from `Bacdong` to `Crystal D.` for consistency with the commit identity.
- Frontend kit's `CLAUDE.md` is now assembled from a Handlebars partial sourced directly from `templates/kits/frontend/CLAUDE_TEMPLATE.md` (registered as `claudeBase`). No separate `.hbs` base file to keep in sync. Author-side files (`CLAUDE_TEMPLATE.md`, `kit.yaml`) are excluded from the renderer so they no longer leak into user projects as `<project>/CLAUDE_TEMPLATE.md`.
- Grammar / wording pass on `CLAUDE_TEMPLATE.md` and the UI/API prompt templates — fixes typos (`sematic`, `line-claim-2`, `Your are`, `BY PASS ON AUTO MODE`, `Push back then warranted`) and normalises casing (`shadcn/ui`).

## [0.1.0] - 2026-05-20

### Added

- `ccsk init` — interactive scaffold for a new or existing project (Hybrid mode: detects existing project → adapt; empty dir → confirm full scaffold).
- `ccsk init -g` — global mode writes `~/.claude/CLAUDE.md` and installs selected MCPs / skills.
- **Frontend kit** with 21 stacks: Next.js / Vite + React, shadcn-ui, Tailwind, TanStack Query + Table, Zustand, Zod, React Hook Form, Framer Motion, Lucide React, Next View Transitions, Husky, lint-staged, commitlint, Prettier, next-intl / react-i18next, Axios.
- Conditional flows: Next.js SEO Y/N (swaps to Vite + React if N), i18n rendering strategy (CSR / SSR / SSG / mixed).
- Free-text custom package input — validates against npm registry and surfaces the package description before adding.
- npm version resolution with 24h cache in `~/.ccsk/cache/versions.json`, atomic writes, offline fallback to baked versions.
- Existing-project detection: framework (Next.js / Vite-React / CRA / bare React), package-manager (bun > pnpm > yarn > npm), installed-version extraction from `node_modules/<pkg>/package.json`.
- MCP installer: tries `claude mcp add` first, falls back to deep-merge into `~/.claude/settings.json` (with prototype-pollution guard).
- Skill installer: copies `templates/skills/<name>/` into `~/.claude/skills/<name>/`.
- Per-MCP YAML recipes (`templates/mcps/*.yaml`) and per-skill content folders — author-editable overlay, no CLI code changes needed to update install behavior.
- Handlebars template rendering with `_dot_X` rename convention for hidden directories (npm strips top-level dotfiles from `files:` globs).
- Bulk overwrite gate (Yes / No / Yes-to-all / No-to-all) for repeat re-init.
- Cross-platform support: macOS (Apple Silicon + Intel), Linux, Windows. Uses `fileURLToPath`, `os.tmpdir()`, `where`/`which` per platform, never invokes `sh -c` on Windows.

### Templates shipped (skeletons)

- `kits/frontend/CLAUDE.md.hbs` + `docs/{architecture,codebase-map,onboarding,prd}.md.hbs` + `prompts/{ui-ux,api-integration,bugfix}.md`
- `mcps/{serena,context7}.yaml` fully wired
- `mcps/{rtk,context-mode,frontend-design,skill-creator}.yaml` ship with TODO install commands
- `skills/ui-ux-pro-max/` placeholder
- `global/CLAUDE.md.hbs`

### Distribution

- Installable via `bun add -g github:imnortheastt/cc-starter-kit` (or `npm` / `pnpm` equivalents) for invited collaborators.
- Installable via clone + `bun link` for contributors.

### Known limitations (deferred)

- No automated tests yet.
- `post_install` shell strings in MCP recipes are Unix-only; Windows users see a warning + manual hint.
- Re-init in adapt mode re-prompts everything (no idempotency cache).
- Framework detection covers Next.js / Vite-React / CRA / bare React — Astro / Remix / Nuxt not yet detected.

[Unreleased]: https://github.com/imnortheastt/cc-starter-kit/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/imnortheastt/cc-starter-kit/releases/tag/v0.1.0
