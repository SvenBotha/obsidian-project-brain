# Design

## Context

See proposal.md for why. Binding decisions: AD-1 (one template), AD-2 (`AGENTS.md` canonical), AD-5 (minimum versions), AD-6 (templates are the contract, `tags.md`), AD-9 (relative links), AD-11 (no format check, [ADR 0004](../../../docs/adr/0004-conventions-over-enforcement.md)), AD-12 (public template). Conventions are in architecture §13; the tree is in architecture §6 "Source tree seed".

## Goals / Non-Goals

**Goals:**
- A template a person can use by hand today.
- The same templates and rules serve agents in later changes.

**Non-Goals:**
- Views on the home page (`add-home-views`).
- Anything that runs: no scripts, hooks or CI (AD-11).

## Decisions

- **Keeping empty folders:** each folder holds a `.gitkeep`. Obsidian hides dot-files, so it doesn't appear as a note. *Alternative:* a `README.md` per folder; rejected because it would be a note without a `type`, appearing in searches.
- **Template placeholders:** client-specific values in `index.md` and `AGENTS.md` are written as `CLIENT`, `ENGAGEMENT`, `REPOS` and `PROVIDERS` in capitals, replaced by hand at setup. *Alternative:* Copier questions; deferred (architecture §16).
- **`created` from `{{date}}`:** Obsidian's default `{{date}}` format is `YYYY-MM-DD` ([Templates help](https://raw.githubusercontent.com/obsidianmd/obsidian-help/master/en/Plugins/Templates.md)), so no format string is needed.
- **`author` left for the writer:** templates leave `author:` empty. People fill `human/<github-username>`; agents fill `agent/<tool>`. A fixed default would be wrong for half the writers.
- **obsidian-git interval:** commit-and-sync every 10 minutes, pull on startup, push after commit. Short enough that handoffs reach teammates within a coffee break; long enough not to commit every keystroke.
- **Excalidraw settings file:** commit only the plugin's `data.json`, with compression off. Whether the plugin accepts a `data.json` carrying only some keys is unverified, so the task below tests it, and the full file is committed if not.
- **`.gitignore` shape:** ignore `.obsidian/plugins/*` and then re-include `!.obsidian/plugins/obsidian-git/data.json` and `!.obsidian/plugins/obsidian-excalidraw-plugin/data.json` (with the directory re-includes Git needs).

## Risks / Trade-offs

- [Partial plugin settings files are rejected or overwritten] → verify in a scratch vault; commit the full `data.json` if needed.
- [Placeholders are left unreplaced] → the README's setup checklist ends with "search for CLIENT, ENGAGEMENT, REPOS, PROVIDERS".
- [`AGENTS.md` grows past 200 lines] → conventions stay one line each; examples live in the templates.
