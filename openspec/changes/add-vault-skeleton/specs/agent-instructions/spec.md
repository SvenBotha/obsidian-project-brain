# Spec Delta

## Purpose

Tells every coding agent, whatever the tool, how to read and write a client vault, so notes from Claude Code, Codex and omp come out the same.

## ADDED Requirements

### Requirement: One instruction file for all agents
A vault SHALL have an `AGENTS.md` at its root holding every rule for agents, and a `CLAUDE.md` whose only content is `@AGENTS.md`.

#### Scenario: Claude Code loads the same rules
- **WHEN** Claude Code starts in the vault
- **THEN** it loads `AGENTS.md` through `CLAUDE.md`'s import

#### Scenario: Codex and omp load the rules
- **WHEN** Codex or omp starts in the vault
- **THEN** it loads `AGENTS.md`

### Requirement: Contents of the instructions
`AGENTS.md` SHALL contain the six note types in one table pointing to their templates, the conventions for file names, properties, authors, dates, links, tags, state changes, secrets, vault commits and diagrams, the "All agents MUST" list, and a client section with the allowed model providers.

#### Scenario: Agent finds every convention
- **WHEN** an agent reads `AGENTS.md`
- **THEN** it finds the types table, each convention, the MUST list and the client section without opening another file

### Requirement: Each rule stated once
Each rule SHALL be stated in exactly one place; `README.md`, `CLAUDE.md` and `index.md` SHALL link to `AGENTS.md` instead of repeating its rules.

#### Scenario: No duplicated rules
- **WHEN** `README.md`, `CLAUDE.md`, `index.md` and `AGENTS.md` are compared
- **THEN** no convention appears in more than one of them

### Requirement: Short instructions
`AGENTS.md` SHALL stay under 200 lines.

#### Scenario: Length limit
- **WHEN** `AGENTS.md` is measured in the template
- **THEN** it has fewer than 200 lines

### Requirement: Agents propose, people accept
`AGENTS.md` SHALL tell agents to write decisions as `proposed` and never to set `accepted`, `rejected` or `superseded`.

#### Scenario: Agent records a decision
- **WHEN** an agent following `AGENTS.md` records a decision
- **THEN** the decision note's `status` is `proposed`

### Requirement: Links stay inside the vault
`AGENTS.md` SHALL tell agents to use relative wikilinks inside the vault, Markdown URLs for code repos and OpenSpec changes, and never to link to another client vault or to `Macintux.brain`.

#### Scenario: Agent links a decision from a handoff
- **WHEN** an agent following `AGENTS.md` links a decision from a handoff
- **THEN** the link is relative, such as `[[../decisions/0007-entra-id-driver-login]]`

### Requirement: No secrets in notes
`AGENTS.md` SHALL forbid passwords, tokens and keys in notes and tell agents to say where a secret lives instead.

#### Scenario: Agent documents a credential
- **WHEN** an agent following `AGENTS.md` needs to mention an API key
- **THEN** the note says where the key is kept and does not contain the key
