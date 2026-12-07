# Spec Delta

## Purpose

Gives every client vault the same folders, home page and setup instructions, so people and agents always know where each kind of note lives.

## ADDED Requirements

### Requirement: Folder per kind of note
A vault created from the template SHALL contain the folders `engagement/`, `meetings/`, `decisions/`, `specs/`, `sessions/`, `architecture/`, `code/`, `testing/`, `notes/`, `inbox/`, `views/` and `templates/` at its root, even before any note exists.

#### Scenario: Fresh vault has every folder
- **WHEN** a person creates a repo with "Use this template" and clones it
- **THEN** all twelve folders exist at the vault root

#### Scenario: Empty folders survive Git
- **WHEN** the template repo is cloned with plain `git clone`
- **THEN** every folder in the layout is present even though it holds no notes

### Requirement: Home page
A vault SHALL have an `index.md` at its root that names the client, the current engagement, the client's code repos and the model providers the client allows, with placeholders in the template that the person creating the vault replaces once.

#### Scenario: Template home page shows placeholders
- **WHEN** `index.md` is opened in the template repo
- **THEN** it shows clearly marked placeholders for client, engagement, code repos and allowed providers

#### Scenario: Home page links the rules
- **WHEN** `index.md` is opened in Obsidian
- **THEN** it links to `AGENTS.md` and `tags.md`

### Requirement: Setup instructions
The template SHALL include a `README.md` that describes creating a client vault (private repo, clone next to the code repos, Obsidian and obsidian-git, filling in `index.md` and the client section of `AGENTS.md`, adding `repo/…` tags) and setting up a new machine, including the minimum Obsidian and obsidian-git versions.

#### Scenario: New client vault in about 30 minutes
- **WHEN** a teammate who has not seen the template follows the README to create a client vault
- **THEN** the vault opens in Obsidian with its home page filled in after about 30 minutes or less

#### Scenario: Visibility instruction
- **WHEN** the README's "new client" steps are followed
- **THEN** they tell the person to make the new repo private

### Requirement: Template holds no client data
The template repository SHALL contain no client names, client notes or personal settings; every client-specific value SHALL be a placeholder.

#### Scenario: Public template scan
- **WHEN** every file in the template repo is searched for client names and personal settings files
- **THEN** none are found
