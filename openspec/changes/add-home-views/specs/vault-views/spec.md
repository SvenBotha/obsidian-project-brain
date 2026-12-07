# Spec Delta

## Purpose

Shows a client's latest handoffs, open decisions and active specs on its home page, without ever mixing in another client's notes.

## ADDED Requirements

### Requirement: Recent handoffs view
A vault SHALL have a view listing its `handoff` notes, newest `created` first, showing the note, `author`, `repo` and `created`.

#### Scenario: Newest handoff on top
- **GIVEN** a vault with handoffs created on 2026-12-05 and 2026-12-07
- **WHEN** the home page is opened
- **THEN** the handoffs view lists the 2026-12-07 handoff first, with its author and repo

### Requirement: Open decisions view
A vault SHALL have a view listing its `decision` notes whose `status` is `proposed`, showing `number`, the note, where it was raised (`related`) and `status`.

#### Scenario: Accepted decision leaves the list
- **GIVEN** decision 0007 is listed as open
- **WHEN** a person sets its `status` to `accepted`
- **THEN** decision 0007 no longer appears in the open decisions view

#### Scenario: Rejected decision leaves the list
- **WHEN** a person sets a proposed decision's `status` to `rejected`
- **THEN** it no longer appears in the open decisions view

### Requirement: Active specs view
A vault SHALL have a view listing its `spec` notes whose `stage` is not `archived`, showing the note, `repo`, `change` and `stage`.

#### Scenario: Archived spec hidden
- **WHEN** a spec note's `stage` is set to `archived`
- **THEN** it no longer appears in the specs view

### Requirement: Views on the home page
The vault's `index.md` SHALL embed the three views.

#### Scenario: Home page shows all three
- **WHEN** `index.md` is opened in Obsidian
- **THEN** the handoffs, open decisions and specs views appear in it

### Requirement: One client per home page
Each view SHALL list only notes inside the vault that the home page belongs to, whether the vault is opened on its own or nested inside another vault.

#### Scenario: Opened on its own
- **WHEN** a client vault is opened directly in Obsidian
- **THEN** its home page lists only that vault's notes

#### Scenario: Nested inside Macintux.brain
- **GIVEN** two client vaults nested under `clients/` in another vault, each with a proposed decision
- **WHEN** one client's `index.md` is opened in the outer vault
- **THEN** its open decisions view lists only that client's decision

### Requirement: Links work in both contexts
A relative link created inside a client vault SHALL resolve to the same note whether the vault is opened on its own or nested.

#### Scenario: Link made while nested, opened alone
- **WHEN** a link from a handoff to a decision is created while the client vault is nested, and the client vault is then opened on its own
- **THEN** the link opens the same decision
