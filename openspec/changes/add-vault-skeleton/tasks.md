# Tasks

## 1. Repository and layout

- [x] 1.1 Mark `obsidian-project-brain` (created at handoff) as a template repository with `gh repo edit --template`, and verify "Use this template" appears on GitHub
- [x] 1.2 Add the twelve folders, each with a `.gitkeep`, and verify a fresh `git clone` shows all twelve
- [ ] 1.3 Write `index.md` with the CLIENT, ENGAGEMENT, REPOS and PROVIDERS placeholders and links to `AGENTS.md` and `tags.md`, and verify both links open in Obsidian

## 2. Templates

- [ ] 2.1 Write the six templates in `templates/` with the common properties and per-type properties from architecture §9, and verify "Insert template" offers exactly six in a scratch vault
- [ ] 2.2 Insert each template into a new note and verify `type` matches, `created` is today's date in `YYYY-MM-DD` form, and decision `status` is `proposed`
- [x] 2.3 Search `templates/` for `{{` and `<%`, and verify only `{{title}}`, `{{date}}` and `{{time}}` appear

## 3. Tags

- [x] 3.1 Write `tags.md` with the five starting `topic/…` tags, their meanings and the "add before use" rule, and verify every entry starts with `topic/` or `repo/`
- [x] 3.2 Scan every note and template for tags, and verify each is in `tags.md` (apart from the `topic/…` placeholder)

## 4. Agent instructions

- [x] 4.1 Replace the build-time `AGENTS.md` with the vault's `AGENTS.md`: types table, conventions from architecture §13, the "All agents MUST" list and the client section. Move the build-time rules to `docs/DEVELOPING.md`, and end the vault's `AGENTS.md` with one line pointing there while the plan is in the repo. Verify it has under 200 lines and that no convention also appears in `README.md` or `index.md`
- [x] 4.2 Write `CLAUDE.md` containing only `@AGENTS.md`, and verify Claude Code reports `AGENTS.md` loaded when started in the vault (`/memory`)
- [ ] 4.3 Start Codex and omp in the vault, and verify each loads `AGENTS.md`
- [x] 4.4 Ask an agent in a scratch vault to record a decision with an API key mentioned, and verify the note is `proposed`, links relatively, and contains no key

## 5. Obsidian settings

- [ ] 5.1 Commit `.obsidian/app.json` with `newLinkFormat: relative`, `core-plugins.json` (Templates, Bases on), `templates.json` (folder `templates`) and `community-plugins.json` (obsidian-git, Excalidraw). Verify a link inserted from `sessions/` to `decisions/` starts with `../decisions/`
- [ ] 5.2 Commit obsidian-git's `data.json` (10-minute commit-and-sync, pull on startup, push on), and verify in a scratch clone that an edit is pushed within one interval
- [ ] 5.3 Commit Excalidraw's `data.json` with compression off, and verify a saved drawing contains a plain `json` block. If the partial file is rejected, commit the full file and re-verify
- [x] 5.4 Write `.gitignore` for workspace, hotkeys, appearance and plugin code. Verify `git status` stays clean after changing hotkeys, switching the theme and installing both plugins

## 6. Setup README

- [ ] 6.1 Write `README.md` with the new-client steps (private repo, clone next to code repos, plugins, fill placeholders, `repo/…` tags, final placeholder search) and new-machine steps (Obsidian ≥ 1.15.1, obsidian-git ≥ 2.44.0). Verify by having a teammate follow it: the vault is usable in about 30 minutes
- [x] 6.2 Search the template repo for client names and personal settings files, and verify none are found
