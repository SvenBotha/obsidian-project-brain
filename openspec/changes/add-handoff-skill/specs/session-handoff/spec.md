# Spec Delta

## Purpose

Ends every coding session with a handoff note and any proposed decisions in the client's vault, committed and pushed safely, the same way from every supported agent.

## ADDED Requirements

### Requirement: One handoff per session
When run at the end of a coding session, the skill SHALL write exactly one `handoff` note in the vault's `sessions/` folder, named `YYYY-MM-DD-<repo>-<topic>.md`, from the handoff template, with `author` set to `agent/<tool>` and `model` set.

#### Scenario: Normal session end
- **GIVEN** an agent worked in the `route-api` repo on driver authentication on 2026-12-07
- **WHEN** it runs the `handoff` skill
- **THEN** exactly one note `sessions/2026-12-07-route-api-driver-auth.md` exists with `type: handoff`, `repo: route-api`, its branch, the four body sections, and `author: agent/<tool>`

#### Scenario: Second session with the same topic on the same day
- **GIVEN** `sessions/2026-12-07-route-api-driver-auth.md` already exists
- **WHEN** another session on the same topic runs the skill that day
- **THEN** the new handoff is written as `sessions/2026-12-07-route-api-driver-auth-2.md` and the existing note is unchanged

### Requirement: Decisions are proposed
For each decision made in the session, the skill SHALL write a `decision` note with `status: proposed`, link it from the handoff with a relative link, and never set `accepted`, `rejected` or `superseded`.

#### Scenario: Session made two decisions
- **WHEN** the session made two decisions
- **THEN** two decision notes exist with `status: proposed`, and the handoff's Decisions section links both with `[[../decisions/…]]` links

### Requirement: Unique decision numbers
A decision's number SHALL be the next free number after pulling the vault, and if a pull brings in a decision with the same number, the skill SHALL renumber its own decision and the links to it before pushing.

#### Scenario: Number clash after pull
- **GIVEN** the agent wrote decision 0008, and a teammate pushed a different decision 0008 meanwhile
- **WHEN** the skill pulls before pushing
- **THEN** the agent's decision becomes 0009, its links are updated, and the pushed vault has no two decisions with the same number

### Requirement: Only the agent's files in one commit
The skill SHALL commit only the files it wrote, in one commit with the message `handoff(<repo>): <topic>`, then pull with rebase, then push.

#### Scenario: A person has an unsaved edit in the vault
- **GIVEN** a person's edited note in the same working copy is not yet committed
- **WHEN** the skill commits
- **THEN** the commit contains only the handoff and decision notes, and the person's edit stays uncommitted

### Requirement: Client's allowed providers respected
The skill SHALL read the vault's `AGENTS.md` and stop without writing when the agent's model provider is not on the client's allowed list.

#### Scenario: Provider not allowed
- **GIVEN** the client allows only Anthropic
- **WHEN** an agent using another provider runs the skill
- **THEN** nothing is written to the vault and the agent says the provider isn't allowed for this client

### Requirement: Safe failure
The skill SHALL write nothing when the vault is not found or its working copy is on a detached HEAD, SHALL retry a rejected push or a held Git lock once, and SHALL otherwise leave its commit in place and report the problem with the command or setting that fixes it.

#### Scenario: Vault missing
- **WHEN** the path named in the code repo's `AGENTS.md` doesn't exist
- **THEN** nothing is written, and the agent says how to clone or link the vault there

#### Scenario: Detached HEAD
- **WHEN** the vault's working copy is not on a branch
- **THEN** nothing is written, and the agent says how to switch to the branch

#### Scenario: Push rejected twice
- **WHEN** the push is rejected, and rejected again after one pull and retry
- **THEN** the commit stays local, and the agent reports that it couldn't push

#### Scenario: No write permission
- **WHEN** the agent's tool refuses to write outside the code repo
- **THEN** the agent names the flag or setting for its tool that grants access to the vault

### Requirement: Works from any code repo with any supported agent
After a one-time install per machine, the skill SHALL be available to Claude Code, Codex and omp in any code repo whose `AGENTS.md` has the three-line snippet.

#### Scenario: Same handoff from each tool
- **WHEN** the same short session is ended with the skill in Claude Code, Codex and omp
- **THEN** each produces a handoff with the same properties and sections, differing only in `author` and `model`

### Requirement: Quick handoff
Writing a handoff SHALL take the agent no more than a few minutes and one vault commit.

#### Scenario: Timed handoff
- **WHEN** a typical session is ended with the skill
- **THEN** the handoff is written, committed and pushed within about five minutes

### Requirement: Notes follow the vault's rules
Notes written by the skill SHALL use only tags listed in the vault's `tags.md`, only relative links inside the vault, and no secrets.

#### Scenario: Tags and links checked
- **WHEN** a handoff and its decisions are written
- **THEN** every tag is in `tags.md`, every wikilink is relative and resolves inside the vault, and no password, token or key appears
