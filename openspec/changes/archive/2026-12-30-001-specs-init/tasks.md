# Tasks

## 1. Repository files

- [x] 1.1 Create `.graphifyignore` with `.agents/` and `.claude/`; verify the file contains exactly these two entries
- [x] 1.2 Create `README.md` in English with the repo's purpose, the OpenSpec flow (`/openspec-explore`, `/openspec-propose`, `/openspec-apply-change`, `/openspec-archive-change`), and a Graphify section: after cloning run `graphify hook install`, remove the `.gitattributes` rule it adds, and build the graph with `/graphify`; after spec changes run `/graphify --update`, because the hooks skip Markdown. Verify all of these are present

## 2. Graphify setup

- [x] 2.1 Run `graphify claude install`; verify `CLAUDE.md` has a `## graphify` section and `.claude/settings.json` has the two `PreToolUse` hooks
- [x] 2.2 Replace the absolute path to the executable in `.claude/settings.json` with the bare `graphify` command; verify the file is valid JSON, both commands start with `graphify hook-guard`, and `grep -n "/Users/" CLAUDE.md .claude/settings.json` finds nothing
- [x] 2.3 Run `graphify hook install`; verify `graphify hook status` reports the hooks as installed
- [x] 2.4 Remove the `graphify-out/graph.json` rule from `.gitattributes` and delete the file if it is then empty; verify `git status` does not list `.gitattributes`

## 3. First graph

- [x] 3.1 Run `/graphify` on the repo; verify `graphify-out/` contains `graph.json` and `GRAPH_REPORT.md`, and that no node in `graph.json` has a source file under `.agents/` or `.claude/`

## 4. Integration check

- [x] 4.1 Verify `git status --short -uall` lists only `README.md`, `.graphifyignore`, `CLAUDE.md`, `.claude/settings.json`, and files under `openspec/changes/001-specs-init/`

## Workflow follow-up

- Review the result, then archive the change with `/openspec-archive-change`.
- Commit `xbank-specs` once, after the archive and with approval.
