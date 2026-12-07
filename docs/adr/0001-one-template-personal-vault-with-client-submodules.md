# 0001. One template; personal vault holds client vaults as submodules

- Status: accepted
- Date: 2026-12-07
- Decided by: owner (proposed by Claude, omp)
- Binds: template repo, client vaults, Macintux.brain · Implements: AD-1

## Context and problem

The owner needs a separate vault per client, shared with his team, and his own vault with "everything in one place". Should these come from one template or two, and how does his vault include the clients?

## Decision drivers

- One note format across every vault (P-2).
- No client notes stored in the owner's personal repo (Q-4, P-5).
- One Obsidian window for the owner.
- Keep it simple (owner, gates 2-3).

## Considered options

1. **One template, and the personal vault holds the client vaults as Git submodules.** Pros: identical formats; one window; client data stays in client repos (the personal repo records only a commit pointer); obsidian-git syncs submodules ([docs](https://github.com/Vinzent03/obsidian-git/blob/master/docs/Features.md)). Cons: nested vaults are discouraged by Obsidian ("Links may not be updated correctly", [docs](https://github.com/obsidianmd/obsidian-help/blob/master/en/Files%20and%20folders/How%20Obsidian%20stores%20data.md)); submodules need a checked-out branch with tracking.
2. **Two templates, client and personal, with no nesting.** Pros: no nested-vault risk. Cons: two formats that drift apart; the owner switches vaults to see a client.
3. **One template, and a separate personal vault without the clients.** Pros: simplest Git setup. Cons: not "one place for everything".

## Decision

Chosen: option 1, because it is the only option that gives one place for everything and keeps one format. The nested-vault risk is contained by relative links and folder-scoped views ([0003](0003-relative-links-and-folder-scoped-views.md)) and checked before `Macintux.brain` is built.

## Consequences

- Good: the owner's edits to a client's notes reach that client's repo and team directly.
- Good: `Macintux.obsidian` (a settings installer) is no longer needed; the owner's settings live in his vault.
- Bad: adding a client takes a `git submodule add` plus setting up tracking.
- Bad: if nesting fails the check, `Macintux.brain` falls back to option 3.

## Confirmation

The nesting check in build slice 2:
- two throwaway client vaults inside a throwaway personal vault;
- each client's home page lists only its own notes;
- relative links resolve both when the client vault is opened alone and when it's nested;
- obsidian-git's Commit-and-sync pushes both submodules.
