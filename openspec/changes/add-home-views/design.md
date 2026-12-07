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
- **Root-folder edge case:** a vault's root folder reports `file.folder == "/"` (as seen in published `.base` files, e.g. [vaultcms](https://github.com/davidvkimball/vaultcms/blob/main/_bases/Home.base)). Rather than depend on `file.inFolder("/")`, each view's scope is `this.file.folder == "/"` OR `file.inFolder(this.file.folder)`: everything when the home page sits at a vault root, only the client folder when nested. If even this fails, apply the fallback: a `client` property added to every template, with views filtering `client == this.client`, through a follow-up change to `note-templates`.
- **Embeds must resolve inside the client folder:** `![[views/handoffs.base]]` written in `clients/acme-brain/index.md` must resolve to `clients/acme-brain/views/…`, not the outer vault's `views/`. The nesting check confirms it; if it doesn't, the fallback is inline `base` code blocks in `index.md` (no path to resolve).
- **Nesting check after the views are written:** the views are written first so the check exercises the real files. The scratch setup is built outside the repo and nothing here depends on the result except `add-personal-vault`.

## Risks / Trade-offs

- [The folder filter fails at the root] → fallback to the `client` property, through a follow-up change to `note-templates`.
- [Links break when nested] → per ADR 0001, `Macintux.brain` becomes a separate vault; client vaults are unaffected.
- [Bases syntax changes in a later Obsidian release] → pin the tested Obsidian version in the README (AD-5).
- [Opening a `.base` file on its own (not embedded) scopes it to `views/`, so it shows nothing] → the views are meant to be embedded; `index.md` is the way in.
