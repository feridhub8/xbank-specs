# xbank-specs

Central specification repo of the XBank project. It holds the OpenSpec specs, changes, and configuration for every XBank repo. Application code lives in the other repos, not here.

## Layout

| Path | Content |
|---|---|
| `openspec/specs/` | Current specs, one folder per capability |
| `openspec/changes/` | Changes in progress |
| `openspec/changes/archive/` | Completed changes |
| `openspec/config.yaml` | Project context and rules for OpenSpec |

## Workflow

Every change goes through four steps in Claude Code, in this order:

1. `/openspec-explore`: think the change through
2. `/openspec-propose`: write the proposal, specs, design, and tasks
3. `/openspec-apply-change`: implement the tasks
4. `/openspec-archive-change`: merge the specs and archive the change

## Graphify

[Graphify](https://pypi.org/project/graphifyy/) builds a knowledge graph of this repo in `graphify-out/`, which is not committed. The `graphify` command must be on your `PATH`.

After cloning the repo:

1. Run `graphify hook install`.
2. Remove the `graphify-out/graph.json` rule it adds to `.gitattributes`, and delete the file if nothing else is left in it.
3. Run `/graphify` in Claude Code to build the graph.

The git hooks skip Markdown files. After changing specs, run `/graphify --update`.
