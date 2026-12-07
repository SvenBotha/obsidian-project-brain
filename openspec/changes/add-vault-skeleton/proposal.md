# Proposal

## Why

Every client engagement needs the same place for meetings, decisions, specs and session handoffs, in a format both people and coding agents follow. This change builds the template repo that a person can already use by hand: build slice 1 of [architecture.md](../../../docs/architecture.md#build-slices). Everything else builds on it.

## What Changes

- A public GitHub template repository, `obsidian-project-brain`, with the vault's folder layout, a home page and a setup README.
- Six note templates (engagement, meeting, decision, handoff, spec, note) that define each note type's properties.
- A controlled tag list, `tags.md`.
- `AGENTS.md` with the note types, conventions and the "All agents MUST" list, plus `CLAUDE.md` pointing to it.
- Shared Obsidian settings: relative links, Templates and Bases on, obsidian-git and Excalidraw (uncompressed) configured, personal settings and plugin code git-ignored.

## Capabilities

### New Capabilities
- `vault-layout`: the folders, home page and setup README every vault made from the template starts with.
- `note-templates`: one template per note type; together they are the note contract.
- `tag-vocabulary`: the list of allowed tags and how a tag is added.
- `agent-instructions`: the rules agents read before writing to a vault.
- `obsidian-settings`: the Obsidian settings shared by everyone who opens a client vault.

### Modified Capabilities

None.

## Impact

- New public repo `obsidian-project-brain` (AD-12); no client data in it.
- Every client vault created afterwards starts from this tree (AD-1).
- **Out of scope:**
  - home-page views (`add-home-views`);
  - the `handoff` skill (`add-handoff-skill`);
  - `Macintux.brain` (`add-personal-vault`);
  - everything in architecture §16: format checks, Copier, extra note types, a notetaker, MCP, qmd, a client site, Sync or Relay.
