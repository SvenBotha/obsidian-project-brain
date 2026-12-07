# Tasks

## 1. Repository

- [ ] 1.1 Confirm `add-home-views` task group 1 passed. Verify the README's "Tested with" section in the template shows pass for views and links
- [ ] 1.2 Create the private repo `Macintux.brain` with "Use this template" and clone it to `~/Macintux.brain`. Verify it is private on GitHub and opens in Obsidian
- [ ] 1.3 In `Macintux.brain`, keep only `openspec/config.yaml` and `openspec/changes/add-personal-vault/` from the inherited plan; delete the rest of `openspec/` and `docs/`. Verify `openspec validate --all --strict` passes there
- [ ] 1.4 In the template repo, delete `openspec/`, `docs/` and the line in `AGENTS.md` that points to `docs/DEVELOPING.md`, on a branch and PR. Verify that a vault made with "Use this template" afterwards has no `openspec/` or `docs/`
- [ ] 1.5 Add `daily/`, `ideas/`, `topic/daily` and `topic/idea` tags, and a personal `AGENTS.md` that starts with the one-client-at-a-time rule. Verify a daily note created and synced changes only `Macintux.brain` on GitHub

## 2. Settings

- [ ] 2.1 Commit the owner's hotkeys, theme and personal plugins, keeping the template's link and Excalidraw keys unchanged. Verify a theme change while viewing a client folder leaves `git status` clean in that client submodule
- [ ] 2.2 Turn on obsidian-git's "update submodules". Verify the setting is committed in `.obsidian/plugins/obsidian-git/data.json`

## 3. Clients

- [ ] 3.1 Write the "add a client" steps (`git submodule add`, switch to main, set tracking, commit) and follow them for one real client. Verify the client folder is on `main` with an upstream, and its notes appear in Obsidian
- [ ] 3.2 Accept a client decision from `Macintux.brain` and wait for sync. Verify the client's remote has the change, a teammate's clone sees it after pulling, and the parent's submodule pointer resolves on the client's remote
- [ ] 3.3 Create `../<client>-brain` symlinks next to the client's code repos. Verify a `handoff` run from a code repo appears under `clients/<client>-brain/sessions/` in Obsidian without a pull

## 4. Home page

- [ ] 4.1 Write cross-client views for handoffs and open decisions, with a client column, and embed them in `index.md`. Verify with two clients that both clients' proposed decisions appear, each labelled with its client
- [ ] 4.2 Ask an agent in `Macintux.brain` a question about one client. Verify it reads only that client's folder and follows its `AGENTS.md`

## 5. New machine

- [ ] 5.1 Write the new-machine steps (clone with submodules, put each on main with tracking, recreate symlinks, install the skill). Verify on a second machine or a fresh user account that every client folder is on main and `handoff` works from a code repo
