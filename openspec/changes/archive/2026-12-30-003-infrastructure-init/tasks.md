# Tasks

All paths are relative to `xbank-infrastructure`, which sits next to `xbank-specs`.

## 1. Repository

- [x] 1.1 Create the folder and run `git init -b main`; verify `git branch --show-current` prints `main`
- [x] 1.2 Create `.gitignore` covering OS files, IDE and editor files, build output, secrets and local config (`.env`, `.env.*`, with `!.env.example`), logs, and `graphify-out/`; verify with `git check-ignore` that `.env`, `postgres/.env`, `.DS_Store`, and `graphify-out/graph.json` are ignored and `.env.example` is not
- [x] 1.3 Create `README.md` in English stating the repo's purpose, that its specs and changes live in `xbank-specs`, that every machine running the containers needs the `xbank_network` Docker network (`docker network create xbank_network`), and the Graphify steps after cloning; verify all four are present

## 2. Graphify setup

- [x] 2.1 Run `graphify claude install` and replace the absolute path to the executable in `.claude/settings.json` with the bare `graphify` command; verify the file is valid JSON, both hook commands start with `graphify hook-guard`, and `grep -n "/Users/" CLAUDE.md .claude/settings.json` finds nothing
- [x] 2.2 Run `graphify hook install`, then remove the `graphify-out/graph.json` rule from `.gitattributes` and delete the file if it is then empty; verify `graphify hook status` reports the four git hooks as installed and `.gitattributes` does not exist
- [x] 2.3 Run `/graphify` on the repo; verify `graphify-out/` contains `graph.json` and `GRAPH_REPORT.md`

## 3. GitHub

- [x] 3.1 Create the empty public repo `feridhub8/xbank-infrastructure` with `gh` and add it as `origin`; verify `gh repo view` reports it as public and `git remote -v` shows its URL

## 4. Integration check

- [x] 4.1 Verify that `git status --short -uall` lists exactly `.gitignore`, `README.md`, `CLAUDE.md`, and `.claude/settings.json`

## Workflow follow-up

- After review and approval, commit `xbank-infrastructure`; push it after a separate approval.
- Archive the change with `/openspec-archive-change`, then commit `xbank-specs` with approval.
