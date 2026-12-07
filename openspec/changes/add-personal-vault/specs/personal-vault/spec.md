# Spec Delta

## Purpose

Gives the owner one Obsidian vault with his own notes and every client vault inside it, so he sees everything in one place while each client's notes stay in that client's repo.

## ADDED Requirements

### Requirement: Same format as client vaults
`Macintux.brain` SHALL be made from the client template and keep its six note templates, its tag rules and its shared settings keys (relative links, Excalidraw compression off) unchanged.

#### Scenario: Personal notes use the same templates
- **WHEN** the owner inserts a template in `Macintux.brain`
- **THEN** the same six templates are offered as in a client vault

#### Scenario: Notes made inside a client folder match the client's format
- **WHEN** the owner creates a decision inside `clients/acme-brain/decisions/` from `Macintux.brain`
- **THEN** it has the same properties and link style as one created in the client vault opened on its own

### Requirement: Personal folders
`Macintux.brain` SHALL have `daily/`, `ideas/` and `notes/` for the owner's own notes, which never appear in any client repo.

#### Scenario: Personal note stays personal
- **WHEN** the owner writes a daily note and syncs
- **THEN** only the `Macintux.brain` repo receives the change

### Requirement: Clients as submodules
Each client vault SHALL be included as a Git submodule at `clients/<client>-brain`, checked out on its main branch with tracking to its remote.

#### Scenario: Adding a client
- **WHEN** the owner follows the "add a client" steps for `acme-brain`
- **THEN** `clients/acme-brain` holds the client vault on its main branch, and the client's notes appear in Obsidian

### Requirement: Edits reach the client's repo
When the owner edits a note inside `clients/<client>-brain` and syncs, the change SHALL be committed and pushed to that client's repo, and `Macintux.brain` SHALL record the new submodule commit.

#### Scenario: Accepting a decision from the owner's vault
- **WHEN** the owner sets a client decision to `accepted` in `Macintux.brain` and obsidian-git commits and syncs
- **THEN** the client's remote has the change, a teammate pulling the client vault sees it, and `Macintux.brain`'s remote points at a client commit that exists on the client's remote

### Requirement: One home page across clients
`Macintux.brain`'s `index.md` SHALL show the latest handoffs and open decisions from all clients together, each labelled with its client.

#### Scenario: Two clients on one page
- **GIVEN** two client vaults each have a proposed decision
- **WHEN** the owner opens `Macintux.brain/index.md`
- **THEN** both decisions are listed, each showing which client it belongs to

### Requirement: Owner's settings only here
The owner's hotkeys, theme and personal plugins SHALL be committed in `Macintux.brain` and SHALL never appear in a client repo.

#### Scenario: Settings change
- **WHEN** the owner changes his theme while working in a client folder
- **THEN** only `Macintux.brain`'s settings change, and no client repo shows a change

### Requirement: Agents work in one client at a time
`Macintux.brain`'s `AGENTS.md` SHALL tell agents to work inside one client folder at a time, follow that client's `AGENTS.md` including its allowed providers, and never copy notes between clients.

#### Scenario: Agent asked about one client
- **WHEN** an agent in `Macintux.brain` is asked about Acme
- **THEN** it reads and writes only under `clients/acme-brain/` and follows that vault's `AGENTS.md`

### Requirement: Code repos find the client vault
For each client, the owner's machine SHALL have `../<client>-brain` next to that client's code repos, pointing to `Macintux.brain/clients/<client>-brain`, so the `handoff` skill writes into the same working copy Obsidian shows.

#### Scenario: Handoff appears in the owner's vault
- **WHEN** an agent runs `handoff` in an Acme code repo on the owner's machine
- **THEN** the new handoff appears under `clients/acme-brain/sessions/` in Obsidian without a separate pull

### Requirement: New machine setup
The `Macintux.brain` README SHALL give the steps to clone it with its submodules, put every submodule on its main branch with tracking, recreate the `../<client>-brain` links and install the `handoff` skill.

#### Scenario: Second Mac
- **WHEN** the owner follows the README on a new Mac
- **THEN** every client folder is on its main branch, obsidian-git syncs all of them, and the `handoff` skill works from a client code repo
