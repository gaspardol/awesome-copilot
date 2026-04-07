Use these instructions for this repository. Keep them concise and link to canonical docs instead of duplicating long guidance.

## Fast start for agents

- Install deps: `npm ci`
- Build generated artifacts: `npm run build`
- Validate plugins: `npm run plugin:validate`
- Validate skills: `npm run skill:validate`
- Normalize line endings before commit: `bash scripts/fix-line-endings.sh`

## Repository map

- `agents/`: custom agent definitions (`*.agent.md`)
- `instructions/`: file-pattern instructions (`*.instructions.md`)
- `skills/`: skill folders with `SKILL.md` and optional assets
- `hooks/`: hook folders with `README.md` and `hooks.json`
- `workflows/`: Agentic Workflows (`*.md` only)
- `plugins/`: plugin folders with `.github/plugin/plugin.json`
- `docs/`: generated indexes (`docs/README.<type>.md`)

## Non-negotiable conventions

- File and folder names are lowercase with hyphens.
- Frontmatter must be valid YAML and include required fields for each resource type.
- Keep line endings as LF. On Windows, run `bash scripts/fix-line-endings.sh`.
- If contribution changes indexed resources, run `npm run build` so generated docs stay in sync.
- PRs should target `staged` (not `main`).

## Common pitfalls

- Invalid frontmatter quoting/formatting causes validation failures.
- Plugin manifests referencing missing files fail validation.
- Skills fail validation when folder name and `name` in `SKILL.md` do not match.
- Checking in CRLF line endings causes CI failures.

## Canonical references

- Project workflow and contribution details: `CONTRIBUTING.md`
- Agent-focused repository guidance: `AGENTS.md`
- Main project overview: `README.md`

## Code review checklist

### README updates

- [ ] New resource appears in the appropriate generated `docs/README.<type>.md` after `npm run build`.

### Prompt files (`*.prompt.md`)

- [ ] Has markdown front matter.
- [ ] Has `agent` field (`agent`, `ask`, or `Plan`).
- [ ] Has non-empty `description`.
- [ ] File name is lowercase with hyphens.
- [ ] `tools` is encouraged.
- [ ] `model` is strongly encouraged.
- [ ] `name` is strongly encouraged.

### Instruction files (`*.instructions.md`)

- [ ] Has markdown front matter.
- [ ] Has non-empty `description`.
- [ ] File name is lowercase with hyphens.
- [ ] Has `applyTo` pattern(s), for example `'**.js, **.ts'`.

### Agent files (`*.agent.md`)

- [ ] Has markdown front matter.
- [ ] Has non-empty `description`.
- [ ] File name is lowercase with hyphens.
- [ ] `tools` is encouraged.
- [ ] `model` is strongly encouraged.
- [ ] `name` is strongly encouraged.

### Skills (`skills/*/SKILL.md`)

- [ ] Folder contains `SKILL.md`.
- [ ] `SKILL.md` has markdown front matter.
- [ ] Has `name` in lowercase with hyphens.
- [ ] `name` matches folder name.
- [ ] Has non-empty `description` (10-1024 chars) wrapped in single quotes.
- [ ] Folder name is lowercase with hyphens.
- [ ] Bundled assets are referenced in `SKILL.md`.
- [ ] Bundled assets are under 5MB each.

### Plugins (`plugins/*`)

- [ ] Directory contains `.github/plugin/plugin.json`.
- [ ] Directory contains `README.md`.
- [ ] `plugin.json` has `name` matching directory name.
- [ ] `plugin.json` has non-empty `description`.
- [ ] `plugin.json` has `version` (semver, e.g. `1.0.0`).
- [ ] Directory name is lowercase with hyphens.
- [ ] If `keywords` exists, entries are lowercase hyphenated strings.
- [ ] If `agents`, `commands`, or `skills` exist, paths are valid relative paths.
- [ ] No references to non-existent files.

### Hooks (`hooks/*`)

- [ ] Folder contains `README.md` with front matter.
- [ ] Has non-empty `description`.
- [ ] Has `hooks.json` with valid hook configuration.
- [ ] Folder name is lowercase with hyphens.
- [ ] Bundled scripts/assets are referenced and usable.

### Workflows (`workflows/*.md`)

- [ ] File has markdown front matter.
- [ ] Has `name` and non-empty `description`.
- [ ] File name is lowercase with hyphens.
- [ ] Includes `on` and `permissions` (and safe outputs where relevant).
- [ ] Only `.md` workflows are contributed (no `.yml`, `.yaml`, `.lock.yml`).
