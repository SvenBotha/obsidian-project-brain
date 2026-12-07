# Spec Delta

## Purpose

Defines the six note types through one template each, so every note written by a person or an agent carries the same properties and can be found by type.

## ADDED Requirements

### Requirement: One template per note type
The `templates/` folder SHALL contain exactly one template for each of the six note types: `engagement`, `meeting`, `decision`, `handoff`, `spec` and `note`.

#### Scenario: Insert template offers six types
- **WHEN** a person runs Obsidian's "Insert template" command in a vault
- **THEN** exactly six templates are offered, one per note type

### Requirement: Common properties
Every template SHALL start with the properties `type`, `author` and `created`, in that order, and SHALL also offer `updated`, `tags`, `related` and `model`. `type` SHALL be the template's own note type and `created` SHALL fill in as today's date in `YYYY-MM-DD` form.

#### Scenario: Note created from any template
- **GIVEN** any of the six templates
- **WHEN** a person inserts it into a new note
- **THEN** the note's `type` is that template's type, `created` is today's date in `YYYY-MM-DD` form, and `author` is present for the person to fill in

#### Scenario: Valid type on every templated note
- **WHEN** any note is created from any template
- **THEN** its `type` is one of `engagement`, `meeting`, `decision`, `handoff`, `spec`, `note`

### Requirement: Placeholders agents can fill
Templates SHALL use no placeholders other than `{{title}}`, `{{date}}` and `{{time}}`, so an agent copying a template by hand produces the same note as Obsidian does.

#### Scenario: No plugin-only syntax
- **WHEN** every template is searched for template syntax
- **THEN** only `{{title}}`, `{{date}}` and `{{time}}` appear

### Requirement: Decision template
The decision template SHALL add `number`, `status`, `supersedes` and `decided-by`, with `status` defaulting to `proposed` and allowed values `proposed`, `accepted`, `rejected` and `superseded`, and SHALL contain the body sections Context, Options, Outcome and Consequences.

#### Scenario: New decision starts as proposed
- **WHEN** a decision note is created from its template
- **THEN** its `status` is `proposed` and its body has Context, Options, Outcome and Consequences sections

### Requirement: Handoff template
The handoff template SHALL add `repo` (the repo's name) and `branch`, and SHALL contain the body sections What changed, Decisions, Open questions and Next.

#### Scenario: Handoff structure
- **WHEN** a handoff note is created from its template
- **THEN** it has `repo` and `branch` properties and the four body sections in that order

### Requirement: Engagement, meeting, spec and note templates
The engagement template SHALL add `name`, `status` (`active` or `closed`), `repos` and `start`; the meeting template `date`, `attendees`, `decisions` and `actions`; the spec template `repo`, `change`, `url` and `stage` (`proposed`, `applied` or `archived`); the note template a `topic/…` tag.

#### Scenario: Spec note links an OpenSpec change
- **WHEN** a spec note is created from its template
- **THEN** it has `repo`, `change`, `url` and `stage` properties, with `stage` defaulting to `proposed`

#### Scenario: General note carries a topic
- **WHEN** a note is created from the `note` template
- **THEN** its `tags` contains a `topic/…` placeholder to replace

### Requirement: Plain Markdown notes
Notes made from the templates SHALL be plain Markdown with YAML frontmatter, using no syntax that only an Obsidian plugin can read.

#### Scenario: Read outside Obsidian
- **WHEN** a note made from any template is opened in a plain text editor or on GitHub
- **THEN** its properties and every body section are readable as written
