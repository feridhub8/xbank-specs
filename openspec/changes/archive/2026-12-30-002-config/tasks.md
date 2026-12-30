# Tasks

## 1. Project context

- [x] 1.1 In `openspec/config.yaml`, replace the commented `context` section (its description and example) with the `context` block from `design.md`, "Exact context"; verify that the parsed `context` value equals the one in `design.md` and that `schema`, `skillsScope`, and the commented `rules` and `operations` examples are unchanged
- [x] 1.2 Verify that `openspec instructions proposal --change 002-config --json` returns the new text in its `context` field

## 2. Integration check

- [x] 2.1 Verify that `openspec validate 002-config --strict` passes and that `git status --short -uall` lists only `openspec/config.yaml` and files under `openspec/changes/002-config/`

## Workflow follow-up

- Review the result, then archive the change with `/openspec-archive-change`.
- Commit `xbank-specs` once, after the archive and with approval.
- Run `/graphify --update` after the commit.
