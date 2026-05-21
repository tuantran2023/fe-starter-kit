# Contributing to cc-starter-kit

Thanks for helping evolve `ccsk`. This file shows how to set up locally and how to extend the three authorable surfaces: **kits**, **MCP recipes**, and **skills**.

## Local setup

Prereqs: Node ≥ 20, Bun preferred (npm / pnpm also work).

```bash
git clone git@github.com:imnortheastt/cc-starter-kit.git
cd cc-starter-kit
bun install
bun run build         # tsc → dist/
bun link              # makes `ccsk` available on your PATH
ccsk --version
```

Watch mode while iterating:

```bash
bun run dev           # tsc --watch
```

Smoke-test changes against a throwaway directory:

```bash
mkdir /tmp/ccsk-test && cd /tmp/ccsk-test && ccsk init
```

For verbose error stack traces:

```bash
CCSK_DEBUG=1 ccsk init
```

## Repo layout

See [`CLAUDE.md`](./CLAUDE.md) for the source-tree map and conventions. TL;DR: code lives under `src/`, authorable templates live under `templates/`, the CLI entry is `bin/ccsk.js`.

## Adding a new kit

1. Duplicate an existing kit:
   ```bash
   cp -r templates/kits/frontend templates/kits/<new-id>
   ```
2. Edit `templates/kits/<new-id>/kit.yaml`:
   - Set `id`, `name`, `description`.
   - Set `enabled: true` to make it appear in the kit picker.
   - Edit the `stacks:` list (see existing entries for the schema).
3. Edit `CLAUDE.md.hbs`, `docs/*.md.hbs`, `prompts/*.md` to fit the domain.
4. Rebuild + smoke-test:
   ```bash
   bun run build
   ccsk init
   ```

Available Handlebars variables (see `src/scaffold/claude-files.ts`):

| Variable | Description |
|---|---|
| `projectName` | Basename of the resolved target path |
| `packageManager` | Detected package manager (`bun` / `pnpm` / `npm` / `yarn`) |
| `stacks` | Array of `{ name, package, version }` for selected stacks |
| `detectedVersions` | Map of `package → version` for adapt-mode installs |
| `framework` | `nextjs` / `vite-react` / `cra` / `react-bare` / `none` |
| `mode` | `scaffold` / `adapt` / `global` |
| `date` | ISO date of the init run |
| `i18n_rendering` | `csr` / `ssr` / `ssg` / `mixed` (only when i18n picked) |

Built-in Handlebars helpers: `json`, `joinStacks`, `eq`. Add more in `src/scaffold/render.ts`.

## Adding an MCP recipe

Drop a new file at `templates/mcps/<name>.yaml`:

```yaml
name: <name>
description: <one-line summary>
docs_url: <https://...>

install:
  preferred:            # tried first if the `claude` CLI is on PATH
    cmd: claude
    args: [mcp, add, <name>, "--", <command>, <args...>]
  fallback:             # used if preferred fails or `claude` is missing
    settings_merge:
      mcpServers:
        <name>:
          command: <command>
          args: [<args...>]
  post_install:         # Unix-only; Windows shows a manual-hint warning
    - "echo '<name> installed. Restart Claude Code to activate.'"

requires:
  bin: [<binaries that must be on PATH>]

scope: [global, project]  # which init modes can offer this MCP
```

Rules:

- **Never** put secrets in a recipe.
- **Never** rely on `sh -c` semantics on Windows — keep `post_install` to messages or use commands that run cleanly under both shells.
- `requires.bin` is enforced as a pre-flight check; the installer skips the recipe if any required binary is missing.

## Adding a workflow

Workflow recipes live under `templates/workflows/<name>.yaml` and drive the
third installable category (alongside MCPs and skills) — speckit, BMAD, GSD
out of the box.

Process:

1. Capture the install command verbatim from the tool's README — do not
   paraphrase from memory. Pin the date / commit you sourced it from.
2. Author `templates/workflows/<name>.yaml`:

   ```yaml
   name: <name>
   description: <one-line summary>
   docs_url: https://github.com/<owner>/<repo>
   install:
     cmd: <binary>
     args: [<arg1>, <arg2>, ...]
     cwd: project          # or `global` (runs in ~/.claude)
   requires:
     bin: [<required binaries>]
   prereq_hint:
     macos: "brew install <pkg>"
     linux: "<install hint>"
     windows: "<install hint>"
   options:
     - id: <option-id>
       name: <human label>
       description: <one-line>
       flag: --<flag>       # appended to args when selected
       default_selected: false
   post_install: []
   scope: [project]         # which init modes can offer this workflow
   ```

3. Smoke-test:
   ```bash
   bun run build
   mkdir /tmp/ccsk-wf-test && cd /tmp/ccsk-wf-test && ccsk init
   ```
4. Document the new tool in the README's Workflows section.

Rules:

- `default_selected` is always `false` (locked user decision).
- Never set `shell: true` — `args` must be an array, never a single string.
- If the upstream installer is interactive, the installer runs with
  `stdio: 'inherit'` so the user can answer prompts.
- No auto-install of system dependencies. If a required binary is missing,
  print the `prereq_hint` and skip.

## CLAUDE.md base + overlay (frontend kit)

The frontend kit's `templates/kits/frontend/CLAUDE_TEMPLATE.md` IS the base
block — registered directly as the Handlebars partial `claudeBase` by
`src/scaffold/render.ts:registerClaudeBasePartial`. There is no separate
`.hbs` base file to keep in sync.

- `templates/kits/frontend/CLAUDE.md.hbs` includes the partial via
  `{{> claudeBase}}` right after its title block.
- Keep `CLAUDE_TEMPLATE.md`'s first line as `# CLAUDE.md` so the
  partial-registration strip regex keeps working. If you deliberately
  change the leading shape, update the regex.
- Author-side files (`CLAUDE_TEMPLATE.md`, `kit.yaml`) are baked into
  `renderDirectory`'s excludes (`KIT_AUTHOR_FILES`) so they never leak into
  user projects.
- Future kits (backend / mobile) ship their own kit-specific
  source-of-truth. They opt into `{{> claudeBase}}` only if they want the
  frontend kit's base — typically they won't.

## Adding a skill

1. Create the directory `templates/skills/<name>/`.
2. Add a manifest at `templates/skills/<name>/skill.yaml`:
   ```yaml
   name: <name>
   description: <when to invoke this skill>
   scope: [global, project]
   ```
3. Add the skill body at `templates/skills/<name>/SKILL.md` (Claude Code skill format).
4. The whole directory is copied verbatim into `~/.claude/skills/<name>/` during `ccsk init`.

## Commit conventions

- Conventional commits: `feat`, `fix`, `docs`, `refactor`, `chore`, `ci`, `perf`, `test`.
- One logical change per commit; split unrelated work.
- No AI references in commit messages.
- Use `--force` / `--force-with-lease` only on personal branches.

## Pull requests

- Branch from `main`.
- Run `bun run build` and smoke-test before opening the PR.
- Fill in the PR template — it asks for the change summary, manual test plan, and whether the change is breaking.
- Tag breaking changes with `BREAKING CHANGE:` in the commit body so the changelog reflects them.

## Reporting bugs

Use the bug-report template in `.github/ISSUE_TEMPLATE/bug.yml`. Include:

- `ccsk --version`
- OS + arch + Node version + package manager
- Exact command that failed
- Expected vs actual

## Code of conduct

Be respectful, terse, and useful. Direct disagreement is welcome; personal jabs are not.
