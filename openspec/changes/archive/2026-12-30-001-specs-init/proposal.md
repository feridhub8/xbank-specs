# Proposal

## Why

`xbank-specs` has OpenSpec and a `.gitignore`, but nothing explains what the repo is for, and AI sessions have no knowledge graph to consult. Setting both up before the first spec is written means every later change starts from the same documented, queryable base.

## What Changes

- Add a short `README.md`: the purpose of the repo, the OpenSpec flow, and the Graphify steps needed after cloning.
- Add `.graphifyignore` excluding `.agents/` and `.claude/`. Without it, nearly the whole graph would be OpenSpec skill instructions instead of XBank content.
- Set up Graphify for Claude Code: a generated `CLAUDE.md` and `.claude/settings.json`, with no machine-specific paths in either.
- Install the Graphify git hooks (local, not committed) and build the first graph in `graphify-out/` (ignored by git).

Out of scope: project context in `openspec/config.yaml`, any capability spec, and any other XBank repo.

## Capabilities

### New Capabilities

None. This change is tooling and documentation only, so `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- **New committed files**: `README.md`, `.graphifyignore`, `CLAUDE.md`, `.claude/settings.json`.
- **Local only**: hooks in `.git/hooks/`, a merge driver entry in `.git/config`, and `graphify-out/`.
- **Dependency**: contributors need the `graphify` command on their `PATH`.
- **Limitation**: the git hooks refresh the graph for code files only. This repo is mostly Markdown, so spec changes reach the graph only through `/graphify --update`; the README says so.
- **First graph**: it will be very small (`README.md`, `openspec/config.yaml`, and this change's files) and grows as specs are added.
