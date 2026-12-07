# Spec Delta

## Purpose

Shares the Obsidian settings that keep notes consistent (link format, templates, sync, diagrams) while keeping each person's own settings out of client repos.

## ADDED Requirements

### Requirement: Relative links
A vault SHALL be set so that links Obsidian creates use paths relative to the current note.

#### Scenario: Autocomplete writes a relative link
- **WHEN** a person in `sessions/` links to a note in `decisions/` using link autocomplete
- **THEN** the inserted link starts with `../decisions/`

### Requirement: Templates and Bases on
A vault SHALL have the Templates core plugin enabled with `templates/` as its folder, and the Bases core plugin enabled.

#### Scenario: Fresh vault settings
- **WHEN** a freshly cloned vault is opened in Obsidian 1.15.1 or later
- **THEN** "Insert template" reads from `templates/` and `.base` files open as views

### Requirement: Sync settings
A vault SHALL list obsidian-git as a community plugin, with automatic commit-and-sync on a timer and push after commit turned on.

#### Scenario: Edits reach GitHub without manual Git
- **GIVEN** obsidian-git 2.44.0 or later is installed
- **WHEN** a person edits a note and waits for the sync interval
- **THEN** the edit is committed and pushed to the vault's remote

### Requirement: Diagrams readable as text
A vault SHALL list the Excalidraw plugin with "Compress Excalidraw JSON in Markdown" turned off.

#### Scenario: Drawing saved as plain JSON
- **WHEN** a person saves an Excalidraw drawing in the vault
- **THEN** the `.excalidraw.md` file contains the scene as a plain `json` block, not `compressed-json`

### Requirement: Personal settings never tracked
A vault SHALL git-ignore workspace state, hotkeys, appearance and all plugin files except the settings files of obsidian-git and Excalidraw.

#### Scenario: Personal changes stay local
- **WHEN** a person changes their hotkeys, theme or pane layout in a client vault
- **THEN** `git status` shows no change

#### Scenario: Plugin code not committed
- **WHEN** a person installs obsidian-git and Excalidraw from Community plugins
- **THEN** `git status` shows no plugin code files
