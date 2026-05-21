# cc-starter-kit — CLAUDE.md

> Repo-level memory for working on **ccsk itself** (not for projects ccsk scaffolds).

## What this project is

A cross-platform Node + TypeScript CLI (`ccsk`) that scaffolds Claude-ready frontend projects in one command: writes `CLAUDE.md`, `docs/`, `prompts/`, `.claude/`; optionally runs framework scaffolders (`create-next-app`, `create-vite`, `shadcn init`, `husky init`); installs selected MCPs and skills.

## Architecture

```
src/
├── cli.ts                      # commander entry, reads version from package.json
├── commands/init.ts            # main orchestrator (directory + global modes)
├── prompts/                    # @clack/prompts wrappers (kit/stack/mcp/skill/dir)
├── detect/                     # existing-project + stack-version detection
├── resolve/                    # npm registry (24h cache) + free-text validation
├── scaffold/                   # full-scaffold (execa) + render (Handlebars)
├── installers/                 # mcp recipe runner + skill copy + settings.json deep-merge
├── kits/load-kit.ts            # discovers templates/kits/<id>/kit.yaml
├── util/                       # platform, log, pkg-manager helpers
└── types.ts                    # shared types

templates/                      # AUTHOR-EDITABLE OVERLAY (shipped in npm package)
├── kits/<id>/                  # kit.yaml + CLAUDE.md.hbs + docs/ + prompts/ + _dot_claude/
├── mcps/<name>.yaml            # one YAML recipe per MCP
├── skills/<name>/              # skill content copied verbatim into ~/.claude/skills/
└── global/CLAUDE.md.hbs        # template used by `ccsk init -g`
```

## Conventions

- **File naming:** kebab-case for `.ts` / `.js` / shell. PascalCase only for the conventional `SKILL.md`. Markdown filenames are kebab-case too.
- **Module style:** ESM throughout. Imports use the **`.js` extension** (NodeNext resolution requires it for compiled output).
- **Strict TS.** No `any` in public surfaces. `unknown` + narrowing instead.
- **No `shell: true` in `execa`.** Always pass args as an array.
- **Paths:** never concat with `+` — always `node:path`. Resolve file URLs with `fileURLToPath`, never `url.pathname` (Windows breaks otherwise).
- **Files ≤ ~200 lines.** Split when growing past it.
- **No tests yet.** v0.1 explicitly skipped them — manual smoke tests in `README.md`'s verification section.

## Templates

- `*.hbs` — rendered with Handlebars; the `.hbs` suffix is stripped on write.
- `_dot_X` directories and files — renamed to `.X` on write (npm strips top-level dotfiles from `files:` globs).
- `kit.yaml` + `stacks/` under a kit — skipped during render (they describe the kit, not output).

## How to add a new kit / MCP / skill

See `CONTRIBUTING.md` for the full recipes.

## Build + verify locally

```bash
bun install
bun run build           # tsc → dist/
bun link                # makes `ccsk` available globally
ccsk --version          # should print the version from package.json
ccsk init --help        # smoke-test the surface
```

For a real end-to-end run, point ccsk at a throwaway directory:

```bash
mkdir /tmp/ccsk-test && cd /tmp/ccsk-test && ccsk init
```

## How Claude should help on ccsk

1. **Don't add tests** until the user explicitly opts in.
2. **Match existing module shape.** New files mirror the layout already in `src/`.
3. **Preserve the cross-platform invariants** above — they're load-bearing.
4. **Templates are author-controlled** — when changing rendering or recipe parsing, document the contract change in `README.md`.
5. **Plans live in `.claude/plans/`** — read the latest plan before making non-trivial changes.

## Related docs

- `README.md` — user-facing install + usage
- `CONTRIBUTING.md` — how to extend ccsk
- `CHANGELOG.md` — release notes
- `.claude/plans/` — implementation plans
