# Spec Delta

## Purpose

Keeps tags normalised across people and agents by listing every allowed tag in one place, with a simple rule for adding new ones.

## ADDED Requirements

### Requirement: Tag list
A vault SHALL have a `tags.md` at its root that lists every allowed tag, one per line, each with a one-line meaning. The template SHALL start with `topic/architecture`, `topic/code`, `topic/testing`, `topic/meeting` and `topic/security`.

#### Scenario: Starting list
- **WHEN** `tags.md` is opened in a vault freshly made from the template
- **THEN** it lists exactly the five starting `topic/…` tags, each with a meaning

### Requirement: Namespaced tags only
Every tag in `tags.md` SHALL start with `topic/` or `repo/`.

#### Scenario: No bare tags
- **WHEN** every entry in `tags.md` is checked
- **THEN** each one starts with `topic/` or `repo/`

### Requirement: Adding a tag
`tags.md` SHALL state that a new tag is added to the list before it is used, and that a vault adds one `repo/<name>` tag per client code repo when it is set up.

#### Scenario: Repo tags at setup
- **WHEN** a person sets up a client vault with two code repos, following the README
- **THEN** `tags.md` gains one `repo/<name>` entry for each repo

### Requirement: Template uses only listed tags
Every tag used in the template's own notes and templates SHALL appear in `tags.md`.

#### Scenario: Template self-consistency
- **WHEN** every note and template in the template repo is scanned for tags
- **THEN** each tag found is listed in `tags.md`, apart from the `topic/…` placeholder in the note template
