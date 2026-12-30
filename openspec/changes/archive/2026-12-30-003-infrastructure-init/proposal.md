# Proposal

## Why

Every XBank service depends on PostgreSQL, Kafka, Keycloak, and Vault, so the repo that hosts them comes before any service. This change creates only the empty repo, so that each tool can then be added in its own small change.

## What Changes

- Create the git repo `xbank-infrastructure` next to `xbank-specs`.
- Add `.gitignore` and a short `README.md`.
- Set up Graphify for Claude Code: a generated `CLAUDE.md` and `.claude/settings.json` without machine-specific paths, local git hooks, and a first graph.
- Create the public GitHub repo `feridhub8/xbank-infrastructure` and connect it as `origin`. Nothing is pushed by this change.

Out of scope: Docker Compose files, tool folders, `.env.example` files, and tests. They arrive with the first tool.

## Capabilities

### New Capabilities

None. This change is repository setup only, so `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- **New repo**: `../xbank-infrastructure`, relative to the root of `xbank-specs`.
- **Committed files there**: `.gitignore`, `README.md`, `CLAUDE.md`, `.claude/settings.json`.
- **Local only**: git hooks and `graphify-out/`.
- **No `.graphifyignore`**: unlike `xbank-specs`, this repo has no OpenSpec skill files to keep out of the graph.
- **Visibility**: the GitHub repo is public, so nothing secret may ever be committed to it.
