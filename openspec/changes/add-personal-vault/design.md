# Design

## Context

See proposal.md for why. Binding:
- AD-1 and [ADR 0001](../../../docs/adr/0001-one-template-personal-vault-with-client-submodules.md);
- AD-8 and [ADR 0002](../../../docs/adr/0002-vault-at-sibling-path.md);
- AD-10 (views);
- the "Macintux.brain keeps the template's keys" rule in architecture §11.

obsidian-git updates submodules on commit-and-sync and pull when the option is on. This needs a checked-out branch with tracking, and adding submodules has to be done on the command line ([docs](https://github.com/Vinzent03/obsidian-git/blob/master/docs/Features.md)).

**Precondition:** `add-home-views` task group 1 (the nesting check) has passed. If it failed, this change is rewritten for a separate personal vault, as ADR 0001 states.

## Goals / Non-Goals

**Goals:**
- One window for everything; edits flow to the right repo.

**Non-Goals:**
- Making `Macintux.brain` usable by anyone but the owner.

## Decisions

- **Location:** `~/Macintux.brain`, outside `~/git`, so it isn't mistaken for a code repo. Client code repos stay wherever they are; each client gets one symlink `../<client>-brain` next to its code repos.
- **Cross-client views:** `Macintux.brain/views/*.base` filter on `type` and on `file.inFolder("clients")`, with a formula column taking the client from the path's second segment. A hard-coded `"clients"` is safe here, because this vault is never nested.
- **Personal note types:** daily notes and ideas use the existing `note` type with `topic/daily` and `topic/idea` tags, added to `Macintux.brain`'s own `tags.md`. No new types (P-2).
- **Settings:** commit the whole `.obsidian/` folder except `workspace*.json`. The template's `.gitignore` rules for hotkeys and appearance are removed in this repo only.
- **Agent rules:** `Macintux.brain/AGENTS.md` starts with "Work inside one client folder at a time", then the personal conventions. When an agent works in a client folder, Claude Code and omp also load the outer `AGENTS.md` ([Claude Code memory](https://code.claude.com/docs/en/memory), [omp context files](https://github.com/can1357/oh-my-pi/blob/main/docs/context-files.md)). Whether Codex stops at the submodule's root is unverified, which is acceptable because the client's own `AGENTS.md` already carries its rules.
- **obsidian-git:** "update submodules" on; the same 10-minute interval as client vaults.

## Risks / Trade-offs

- [obsidian-git pushes the parent pointer before the submodule commit is pushed] ([#581](https://github.com/Vinzent03/obsidian-git/issues/581)) → keep push on, and check the pointer scenario in tasks.
- [Submodules end up detached after a fresh clone] → the new-machine step runs `git submodule foreach 'git switch main && git branch -u origin/main'`.
- [The agent and obsidian-git commit in the same working copy] → handled by the skill's commit order (AD-13).
