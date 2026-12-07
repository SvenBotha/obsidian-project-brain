# Proposal

## Why

The home page is where people and agents see what happened since they last looked: the latest handoffs, the decisions waiting for a person, and the specs in flight (Q-1). The views must also stay inside one client when the vault is nested in `Macintux.brain`. That is the riskiest assumption in the architecture ([ADR 0003](../../../docs/adr/0003-relative-links-and-folder-scoped-views.md)), so this change settles it before `add-personal-vault`. Build slice 2.

## What Changes

- Three views (handoffs, decisions, specs), each limited to the vault's own folder.
- The home page `index.md` embeds the three views.
- A one-off nesting check, which confirms that views and relative links work both when a client vault is opened alone and when it's nested. If the folder filter fails, the documented fallback applies.

## Capabilities

### New Capabilities
- `vault-views`: the home-page views of handoffs, open decisions and specs, limited to one client.

### Modified Capabilities

None. (`vault-layout` is still an open change; this change adds the views without changing its requirements.)

## Impact

- Adds files in `views/` and an embed block in `index.md` of the template repo.
- Unblocks `add-personal-vault` (AD-1 needs AD-10 verified).
- **Out of scope:**
  - cross-client views in `Macintux.brain` (`add-personal-vault`);
  - charts and dashboards beyond the three views;
  - a format check (AD-11).
