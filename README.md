# cc-starter-kit (`ccsk`)

> Claude Code Starter Kit — bootstrap a Claude-ready project in one command.

Install once, then run `ccsk init` in any directory (or `ccsk init -g` for global Claude config).

---

## Install

### Option A — From GitHub (invited collaborators)

You must have access to the private repo and an SSH key (or PAT) configured.

```bash
# preferred
bun add -g github:imnortheastt/cc-starter-kit
# or
npm install -g github:imnortheastt/cc-starter-kit
# or
pnpm add -g github:imnortheastt/cc-starter-kit
```

### Option B — Clone & link (contributors)

```bash
git clone git@github.com:imnortheastt/cc-starter-kit.git
cd cc-starter-kit
bun install        # or npm install
bun run build      # or npm run build
bun link           # or npm link
```

Verify:

```bash
ccsk --version
```

---

## Usage

### Initialize a project (current directory)

```bash
ccsk init
```

You'll be guided through the 8-step wizard (each step lets you press `← Back` to revise the previous answer):

1. **Target directory** — pick current dir or enter a path (`ccsk init .` skips this and uses `process.cwd()`)
2. **Existing-project detection** — always `adapt` mode (Claude config only, no scaffold); full scaffold is gated behind `--scaffold` flag
3. **Stack picker** — kit → SEO yes/no → grouped Recommended/Others multiselect with `[ All recommended ]` toggle → optional free-text npm search (`Type something…`) → conditional i18n rendering (SSR/SSG/CSR) when an i18n lib is selected
4. **MCPs** — `[ All MCPs ]` toggle, default = all selected
5. **Claude plugins** — `frontend-design`, `figma`, `skill-creator`, `feature-dev` (written to `.claude/settings.json`)
6. **Agent skills** — `vercel-react-best-practices` (npx-add), `ui-ux-pro-max` (marketplace), `tanstack-query` + `ccsk-mp` (bundle-copy)
7. **SDD framework** — SpecKit / GSD / BMAD (opt-in, default = Skip)
8. **Preview** — full summary; orphan detection vs prior `.ccsk/manifest.json`; Proceed / ← Back / Cancel

After Step 8: write `CLAUDE.md` (section-marker merge for existing files) + `docs/` + `.ccsk/templates/prompts/` + `.claude/settings.json` + install plugins/skills/SDD frameworks + write `.ccsk/manifest.json`.

### Section markers in CLAUDE.md

ccsk wraps the sections it owns inside HTML comment markers:

```md
<!-- ccsk:stacks:start -->
…auto-generated stack list…
<!-- ccsk:stacks:end -->
```

Sections: `stacks`, `responsibilities`, `mcps`, `skills`, `plugins`.

- **Edits BETWEEN markers** are overwritten on every re-run.
- **Edits OUTSIDE markers** are preserved verbatim.
- If a marker block is missing in an existing `CLAUDE.md`, ccsk appends a new marker block under a trailing `<!-- ccsk:appended -->` heading.

### `--scaffold` flag (power-user)

```bash
ccsk init . --scaffold
```

Runs `create-next-app` / Vite + installs deps. Only suggested when this flag is present.

### `.ccsk/manifest.json`

A per-project record of every install decision (kit, stacks, mcps, plugins, skills, sddFrameworks, ccsk version, timestamp). Future `ccsk update` / `ccsk doctor` will compare against this; orphan detection at Step 8 already uses it.

### Initialize global Claude config

```bash
ccsk init -g
```

Installs:

- `~/.claude/CLAUDE.md` — global memory
- `~/.claude/settings.json` — MCP server entries (when fallback path is used)
- `~/.claude/skills/<name>/` — selected skills

### Flags

| Flag | Effect |
|------|--------|
| `-g, --global` | Install globally into `~/.claude/` |
| `--force` | Overwrite existing files without prompting |
| `--no-scaffold` | Skip framework scaffolders (`create-next-app`, `vite`) |
| `--no-mcps` | Skip MCP installation |
| `--no-skills` | Skip skill installation |
| `--no-workflows` | Skip workflow selection step |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

---

## What gets written

### Project mode (`ccsk init`)

```
<target>/
├── CLAUDE.md                       # repo-level Claude memory (tailored to your stack)
├── docs/
│   ├── architecture.md            # five-layer modular architecture overview
│   ├── code-standards.md          # naming, module shape, dependency rules
│   ├── codebase-map.md            # annotated tree + "where does X go?" cheat sheet
│   ├── design-patterns.md         # recurring patterns (delegator, schema-gated, ...)
│   ├── setup-guide.md             # manual scaffold guide (Next.js + Vite paths)
│   ├── onboarding.md
│   └── prd.md
├── .ccsk/
│   ├── README.md
│   └── templates/
│       └── prompts/                # verbatim copies of the kit's prompt templates
│           ├── common/{UI_UX,API_INTEGRATION,BUGFIX}.md
│           ├── ui-ux/UI_UX_PROMPT_TEMPLATE*.md
│           └── api-integration/API_INTEGRATION_PROMPT_TEMPLATE*.md
├── .claude/
│   └── settings.local.json
└── (your framework files: app/, src/, package.json, etc.)
```

### Workflows

In addition to MCPs and skills, `ccsk init` can install workflow frameworks
into your project:

- **speckit** — GitHub spec-kit, spec-driven development.
- **BMAD-METHOD** — agent team workflow framework.
- **GSD** — phase-based planning workflow.

All defaults are unchecked; selecting one opens a sub-prompt for per-tool
options. Missing prerequisites (e.g. `uvx` for speckit, `npx` for BMAD/GSD)
print an OS-specific install hint and skip — nothing is auto-installed
system-wide.

### Global mode (`ccsk init -g`)

```
~/.claude/
├── CLAUDE.md                  # global memory
├── settings.json              # MCP entries (when fallback path is used)
└── skills/<name>/             # selected skills
```

---

## Authoring kits, MCPs, and skills

All authorable content lives under `templates/`:

```
templates/
├── kits/<id>/                 # one folder per kit
│   ├── kit.yaml               # metadata + stack list
│   ├── CLAUDE.md.hbs          # Handlebars template (vars: projectName, stacks, ...)
│   ├── docs/*.md.hbs
│   ├── prompts/*.md
│   └── _dot_claude/           # renamed to `.claude/` on write
├── mcps/<name>.yaml           # per-MCP install recipe
├── skills/<name>/             # skill directory (copied to ~/.claude/skills/)
├── workflows/<name>.yaml      # per-workflow install recipe (speckit / bmad / gsd)
└── global/CLAUDE.md.hbs       # global mode template
```

### Filename conventions

- **`*.hbs`** — Handlebars template, rendered with the kit vars then written without the `.hbs` suffix.
- **`_dot_X/`** or **`_dot_X.hbs`** — npm strips dotfiles from the `files:` glob during publish, so template directories like `.claude/` are stored as `_dot_claude/` and renamed on write.
- **`kit.yaml`** and the `stacks/` directory under a kit are skipped during rendering — they describe the kit, they aren't copied into the user's project.

### MCP recipe format

```yaml
name: <name>
description: <one-line>
docs_url: <url>
install:
  preferred:                   # tried first if `claude` CLI is on PATH
    cmd: claude
    args: [...]
  fallback:                    # used if preferred fails or claude is missing
    settings_merge:
      mcpServers:
        <name>:
          command: ...
          args: [...]
  post_install:                # shell commands to run after install
    - "echo ..."
requires:
  bin: [uvx, npx]              # pre-flight check; warn if missing
scope: [global, project]       # which init modes can offer this MCP
```

Edit any `templates/mcps/*.yaml` to change install behavior without touching CLI code.

### Adding a new kit

1. Copy `templates/kits/frontend/` to `templates/kits/<new-id>/`
2. Edit `kit.yaml` — `id`, `name`, `enabled: true`, and the `stacks:` list
3. Update `CLAUDE.md.hbs` and `docs/*.md.hbs` for the new domain
4. Rebuild (`bun run build`) and re-link

The CLI auto-discovers any kit folder with a valid `kit.yaml`.

---

## State the CLI manages

- `~/.ccsk/cache/versions.json` — 24h TTL cache of npm `latest` versions. Delete this file to force a re-fetch on the next `ccsk init`.
- `~/.claude/CLAUDE.md`, `~/.claude/skills/*`, `~/.claude/settings.json` — written only by `ccsk init -g` or when a project-mode MCP install falls back from the `claude` CLI to settings.json deep-merge.

## Compatibility

- **OS:** macOS (Apple Silicon + Intel), Linux, Windows — CI matrix runs against `ubuntu-latest`, `macos-latest`, `windows-latest`.
- **Runtime:** Node ≥ 20 (Node 20 and 22 are CI-verified). Works under Bun / pnpm / npm / yarn.
- **Package managers:** auto-detects `bun > pnpm > yarn > npm` for both detection and execution.
- **`post_install` shell steps in MCP recipes:** Unix-only. Windows shows a warning + manual hint instead of executing `sh -c`.

---

## Project documentation

For maintainers and contributors:

- [`CLAUDE.md`](./CLAUDE.md) — repo-level memory for working on ccsk itself
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — how to add kits / MCP recipes / skills
- [`CHANGELOG.md`](./CHANGELOG.md) — release notes
- [`docs/`](./docs/) — long-form architecture, codebase, standards, and roadmap docs
- [`.claude/plans/`](./.claude/plans/) — implementation plans (current and historical)

---

## License

MIT — see [`LICENSE`](./LICENSE)
