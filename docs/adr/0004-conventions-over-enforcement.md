# 0004. Conventions over enforcement: no format check

- Status: accepted
- Date: 2026-12-07
- Decided by: owner (proposed by Claude, omp)
- Binds: template, handoff skill · Implements: AD-11 (withdraws AD-4, AD-7)

## Context and problem

Notes need a correct `type`, `author` and `created` for the home-page views to work. Exploration proposed a checker; refinement narrowed it to a blocking pre-commit hook. In the Architect stage the owner found that too restrictive.

## Decision drivers

- Keep the basic version simple and unrestrictive (owner, gates 2-3).
- The views (Q-1) rely on correct properties.
- Codex already needs an approval for every vault commit, so a hook would add friction on top.

## Considered options

1. **A blocking pre-commit hook.** Pros: no bad note gets in. Cons: blocks people and agents; a hook to install per clone.
2. **A warn-only hook, or an optional script.** Pros: visible feedback, never blocks. Cons: still a script and a runtime to maintain.
3. **No check: templates, `AGENTS.md`, `tags.md` and the `handoff` skill set the shape.** Pros: nothing to install or maintain. Cons: a wrong property makes a note silently disappear from views.

## Decision

Chosen: option 3, because the owner asked for the simplest version and the deferred-items table records when to add a check.

## Consequences

- Good: nothing to install per clone; nothing blocks a commit.
- Bad: mistakes surface only when someone notices a missing note on the home page.

## Confirmation

Revisit when notes regularly go missing from views because of wrong properties or tags (trigger in architecture §16).
