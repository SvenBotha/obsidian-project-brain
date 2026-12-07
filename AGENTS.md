# AGENTS.md: building the Obsidian project brain template

One Obsidian template for a private vault per client, where the team and its coding agents keep meetings, decisions, specs and session handoffs in one shared format, and Sven's own vault holds every client in one place.

This repo **is** the template: every file in it is copied into each new client vault by "Use this template". While the template is being built, it also holds the plan. This file holds the build-time rules; change `add-vault-skeleton` (task 4.1) replaces it with the vault's own `AGENTS.md` and moves these rules to `docs/DEVELOPING.md`.

## Where things are

- `docs/pitch.md`: what the product is and why.
- `docs/architecture.md`: decisions `AD-n`, principles `P-n`, conventions (§13), source tree seed (§6), capability map (§14).
- `docs/adr/`: decision records. Accepted ADRs are never edited; a change gets a new ADR.
- `docs/ui.md`, `docs/mockups/`: what the vault looks like.
- `openspec/`: the plan. `openspec/changes/` holds the four build changes; `openspec/specs/` fills as changes are archived.

## Principles (from docs/architecture.md §4)

- **P-1 Plain files are the product.** Nothing lives only in a plugin, service or database.
- **P-2 One contract for note shape.** The `templates/` folder defines each note type's properties; `AGENTS.md` lists the types and `tags.md` the tags. Nothing else redefines them.
- **P-3 Conventions over enforcement.** Templates and instructions set the shape; nothing blocks a commit.
- **P-4 Only people accept decisions.** Agents can write and edit notes, but record decisions as `proposed`.
- **P-5 Nothing crosses client boundaries.** A client vault never refers into another client or into `Macintux.brain`. `Macintux.brain` may refer to clients.
- **P-6 Agent-neutral.** `AGENTS.md` and Agent Skills are the source; tool-specific files only point to them.
- **P-7 Add a part only when its trigger fires** (architecture §16).

## All agents MUST (from docs/architecture.md §13; the vault rules this template implements, and the rules for any scratch vault you test in)

1. At session start, read the vault's `AGENTS.md`, and stop if your model provider isn't allowed for this client.
2. Start every note from its template in `templates/`.
3. Set `type`, `author` and `created` on every note.
4. Use only tags from `tags.md`.
5. Use relative links that stay inside the vault.
6. Write decisions as `proposed`.
7. End every coding session with the `handoff` skill.
8. Never write secrets.
9. In `Macintux.brain`, work inside one client folder at a time and follow that client's `AGENTS.md`, including its allowed model providers.
10. Commit only the files you wrote, never on a detached HEAD.

## Workflow

- Every feature or fix is an OpenSpec change: propose (`/openspec-propose`), apply (`/openspec-apply-change <id>`), archive (`/openspec-archive-change <id>`). Archiving merges the change's specs into `openspec/specs/`.
- Build order: `add-vault-skeleton` → `add-home-views` (starts with the nesting check) → `add-handoff-skill` → `add-personal-vault`.
- Never commit on `main`; one branch and PR per change.
- **Keep the plan out of client vaults.** Don't create a client vault from this template while `openspec/` or `docs/` are in it. `add-personal-vault` task 1.4 deletes them after `Macintux.brain` is created. For later improvements, restore them from Git history, build the change, then delete them again.
