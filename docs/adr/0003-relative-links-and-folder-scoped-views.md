# 0003. Relative links and folder-scoped views

- Status: accepted
- Date: 2026-12-07
- Decided by: owner (proposed by Claude, omp)
- Binds: templates, shared settings, handoff skill, views · Implements: AD-9, AD-10

## Context and problem

A client vault is opened in two ways: alone by teammates, and nested under `Macintux.brain/clients/` by the owner. Vault-root paths differ between the two. Links and views must work in both.

## Decision drivers

- Links written in one context resolve in the other.
- A client's home page never lists another client's notes (P-5, Q-1).
- No extra property for people and agents to remember, if avoidable.

## Considered options

1. **Relative links plus folder-scoped views.** `newLinkFormat: "relative"` makes Obsidian write paths relative to the current note ([Settings](https://github.com/obsidianmd/obsidian-help/blob/master/en/User%20interface/Settings.md)); agents follow the same rule. Views filter on `file.inFolder(this.file.folder)`, where `this` is the note embedding the view ([Bases syntax](https://github.com/obsidianmd/obsidian-help/blob/master/en/Bases/Bases%20syntax.md)). Pros: no extra property; context-independent. Cons: `inFolder` with a non-literal argument, and its behaviour at a vault root, are untested.
2. **Shortest-path links and bare `[[name]]`.** Pros: easiest to type. Cons: when names clash, Obsidian writes vault-root paths ([forum, relaying the developers](https://forum.obsidian.md/t/settings-new-link-format-what-is-shortest-path-when-possible/6748)), which break when the vault is opened the other way.
3. **A `client` property on every note, with views filtering on it.** Pros: works in both contexts for certain. Cons: one more property to get right on every note.

## Decision

Chosen: option 1, with option 3 as the fallback for views if the check fails. Dated or numbered filenames make name clashes rare anyway.

## Consequences

- Good: links and views work in both contexts without new properties.
- Bad: relative links (`[[../decisions/0007-…]]`) are slightly harder to type by hand; Obsidian's link autocomplete writes them for people.

## Confirmation

Build slice 2's nesting check:
- links created inside the nested vault resolve when the client vault is opened alone, and the other way round;
- each home page lists only its own client's notes in both contexts.
