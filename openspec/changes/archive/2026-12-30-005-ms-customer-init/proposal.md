# Proposal

## Why

`xbank-ms-customer` is the first XBank service, because a customer must exist before accounts and transfers can. This change creates only the empty repo, so that the Java project can then be added as its own reviewable step.

## What Changes

- Create the git repo `xbank-ms-customer` next to `xbank-specs`.
- Add `.gitignore` and a short `README.md`.
- Set up Graphify for Claude Code: a generated `CLAUDE.md` and `.claude/settings.json` without machine-specific paths, local git hooks, and a first graph.
- Create the public GitHub repo `feridhub8/xbank-ms-customer` and connect it as `origin`. Nothing is pushed by this change.

Out of scope: the Gradle and Spring Boot project, Docker files, the customer databases, and any feature. Each arrives in a later change.

## Capabilities

### New Capabilities

None. This change is repository setup only, so `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- **New repo**: `../xbank-ms-customer`, relative to the root of `xbank-specs`.
- **Committed files there**: `.gitignore`, `README.md`, `CLAUDE.md`, `.claude/settings.json`.
- **Local only**: git hooks and `graphify-out/`.
- **Visibility**: the GitHub repo is public, so nothing secret may ever be committed to it.
