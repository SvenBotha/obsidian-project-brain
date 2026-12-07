# Proposal

## Why

The owner works across many clients and wants one place for everything: his own notes and every client's vault, under his own Obsidian settings, without client notes leaking into his repo or his notes into theirs. Build slice 4. It depends on the nesting check in `add-home-views`.

## What Changes

- A private repo, `Macintux.brain`, made once from the template, with personal folders (`daily/`, `ideas/`, `notes/`).
- Client vaults added as Git submodules under `clients/<client>-brain`, synced by obsidian-git.
- A home page with views across all clients.
- The owner's own Obsidian settings committed in this repo only.
- A personal `AGENTS.md` that tells agents to work inside one client folder at a time.
- Steps for adding a client, for linking `../<client>-brain` next to code repos, and for setting up a new machine.

## Capabilities

### New Capabilities
- `personal-vault`: the owner's single vault holding his notes and every client vault, synced both ways.

### Modified Capabilities

None.

## Impact

- New private repo `Macintux.brain`. It is part of the Macintux family but separate from `Macintux.dotfiles`, which already installs Obsidian.
- Replaces the earlier idea of a `Macintux.obsidian` settings installer ([ADR 0001](../../../docs/adr/0001-one-template-personal-vault-with-client-submodules.md)).
- **Out of scope:**
  - changes to client vaults or the template;
  - Copier;
  - Obsidian Sync;
  - mobile.
