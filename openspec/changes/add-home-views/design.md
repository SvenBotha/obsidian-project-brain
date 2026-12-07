# Design

## Context

See proposal.md for why. Binding: AD-9 and AD-10, [ADR 0003](../../../docs/adr/0003-relative-links-and-folder-scoped-views.md) (relative links, folder-scoped views, `client` property fallback), AD-1 and [ADR 0001](../../../docs/adr/0001-one-template-personal-vault-with-client-submodules.md) (nesting). In Bases, `this` is the note embedding the view, and `file.inFolder(path)` matches a folder and its sub-folders ([Bases syntax](https://github.com/obsidianmd/obsidian-help/blob/master/en/Bases/Bases%20syntax.md), [Functions](https://github.com/obsidianmd/obsidian-help/blob/master/en/Bases/Functions.md)).

## Goals / Non-Goals

**Goals:**
- Three views that work unchanged in both contexts.
- An answer, before `add-personal-vault`, on whether nesting works.

**Non-Goals:**
- Views across clients (`add-personal-vault`).

## Decisions

- **One `.base` file per view** (`views/handoffs.base`, `views/decisions.base`, `views/specs.base`), embedded in `index.md` with `![[views/handoffs.base]]` and the like. *Alternative:* inline `base` code blocks in `index.md`; rejected because separate files can also be opened full-screen and reused.
- **Scope filter:** each view's global filter is `file.inFolder(this.file.folder)` AND `type == "<type>"`. Because `index.md` sits at the vault root, `this.file.folder` is the vault root when opened alone and `clients/<client>-brain` when nested.
- **Root-folder edge case:** opened alone, the root folder's path may be `/` or empty, and `file.inFolder` may not accept it. The nesting check tests this first. If it fails, apply the fallback for the opened-alone case: a `client` property added to every template, with views filtering `client == this.client`. That needs a property added to `note-templates` in a follow-up change.
- **Nesting check as the first task**, using throwaway vaults outside the template repo, so a failure changes the plan before any view is committed.

## Risks / Trade-offs

- [The folder filter fails at the root] → fallback to the `client` property, through a follow-up change to `note-templates`.
- [Links break when nested] → per ADR 0001, `Macintux.brain` becomes a separate vault; client vaults are unaffected.
- [Bases syntax changes in a later Obsidian release] → pin the tested Obsidian version in the README (AD-5).
