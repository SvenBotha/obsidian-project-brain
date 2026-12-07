# AGENTS.md: rules for this vault

This is a client vault: the team's and its coding agents' shared notes for one client. Notes are plain Markdown with YAML properties, read in Obsidian and synced with Git. These rules apply to every agent that reads or writes here.

## Client

- Client: CLIENT
- Allowed model providers: PROVIDERS. If your provider isn't listed, stop and don't read or write anything else in this vault.

## Note types

Start every note from its template in `templates/`. The template is the contract: keep its properties, add no others.

| Type | Folder | File name | Template |
|---|---|---|---|
| `engagement` | `engagement/` | `<name>.md` | `templates/engagement.md` |
| `meeting` | `meetings/` | `YYYY-MM-DD-<topic>.md` | `templates/meeting.md` |
| `decision` | `decisions/` | `NNNN-<title>.md` | `templates/decision.md` |
| `handoff` | `sessions/` | `YYYY-MM-DD-<repo>-<topic>.md` | `templates/handoff.md` |
| `spec` | `specs/` | `<openspec-change-id>.md` | `templates/spec.md` |
| `note` | `architecture/`, `code/`, `testing/`, `notes/`, `engagement/` | `<title>.md` | `templates/note.md` |

`inbox/` is for unsorted captures; move them into a folder and a type when you can.

## Conventions

- **File names:** kebab-case. A topic or title is 2–5 words. Decision numbers are four digits, the next free number *after pulling*, and the decision's `number` property repeats them (`0007`). If a handoff file name exists, add `-2`.
- **Properties:** YAML, lowercase keys, `type`, `author`, `created` first, exactly as in the template.
- **Authors:** `human/<github-username>` or `agent/<tool>` (`claude-code`, `codex`, `omp`). Agents also set `model`.
- **Dates:** `YYYY-MM-DD`. Set `updated` when you edit a note.
- **Links:** relative wikilinks inside this vault, e.g. `[[../decisions/0007-entra-id-driver-login]]`. Use Markdown URLs for code repos and OpenSpec changes. Never link to another client's vault or to a personal vault.
- **Tags:** only tags listed in [tags.md](tags.md). To use a new one, add it there first.
- **Decisions:** write them as `status: proposed`. Only a person sets `accepted` or `rejected`, and fills `decided-by`. A replacement is a new decision with `supersedes: [[../decisions/NNNN-…]]`; the old one becomes `superseded` only when a person accepts the new one. Don't delete notes.
- **Secrets:** never put passwords, tokens or keys in a note. Say where they're kept instead.
- **Commits:** stage only the files you wrote; one commit per handoff, `handoff(<repo>): <topic>`; then `git pull --rebase`, then push.
- **Diagrams:** Mermaid inside notes. Excalidraw drawings go in `architecture/` and stay uncompressed.

## All agents MUST

1. At session start, read this file, and stop if your model provider isn't allowed for this client.
2. Start every note from its template in `templates/`.
3. Set `type`, `author` and `created` on every note.
4. Use only tags from `tags.md`.
5. Use relative links that stay inside the vault.
6. Write decisions as `proposed`.
7. End every coding session with the `handoff` skill.
8. Never write secrets.
9. In a personal vault that holds several clients, work inside one client folder at a time and follow that client's `AGENTS.md`.
10. Commit only the files you wrote, never on a detached HEAD.

Building this template? Read [docs/DEVELOPING.md](docs/DEVELOPING.md). This line is removed when the build plan leaves the repo.
