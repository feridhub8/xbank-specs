# Proposal

## Why

The stack and architecture of XBank are decided but recorded nowhere in the project. Every later change, starting with the infrastructure and the first service, needs these decisions, and `openspec/config.yaml` is where OpenSpec reads them from.

## What Changes

- Add a `context` block to `openspec/config.yaml` with the XBank decisions: scope, repos, stack, data, messaging, transfer flow, security, and environments.
- Remove the commented `context` example that the block replaces. The commented `rules` and `operations` examples stay.

Out of scope: creating any repo, service, or infrastructure; per-artifact `rules`; and decisions left to later changes (see `design.md`, Open Questions).

## Capabilities

### New Capabilities

None. This change records constraints and adds no system behavior, so `.openspec.yaml` sets `skip_specs: true`. Behavior such as transfers gets its specs in the change that builds it.

### Modified Capabilities

None.

## Impact

- **Changed file**: `openspec/config.yaml`.
- **Effect**: OpenSpec passes the context to every later proposal, design, spec, and task list in this repo.
- **No code affected**: no other XBank repo exists yet.
