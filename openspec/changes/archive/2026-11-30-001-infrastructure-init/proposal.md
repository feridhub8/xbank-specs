# Proposal

## Why

XBank needs an `xbank-infrastructure` repo for the Docker setup of its tools. The repo has to exist, with its base files and tooling, before any tool is added.

## What Changes

- New repo `xbank-infrastructure` (local folder `~/Desktop/XBank/xbank-infrastructure`, public GitHub repo).
- Base files only: `.gitignore`, `README.md` stating the required `xbank_network`, Graphify setup (`CLAUDE.md`, `.claude/settings.json`).
- No Docker files and no tools; those come in their own changes.

## Capabilities

### New Capabilities

None. No system behavior is added (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

- New repo: `xbank-infrastructure`.
