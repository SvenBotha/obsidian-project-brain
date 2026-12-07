# obsidian-project-brain

One Obsidian template for a private vault per client, where the team and its coding agents keep meetings, decisions, specs and session handoffs in one shared format, and the owner's own vault holds every client in one place.

> **Being built.** Don't create a client vault from this template yet: the build plan (`openspec/`, `docs/`) is still in the repo and would be copied into the vault. Building it: see [docs/DEVELOPING.md](docs/DEVELOPING.md).

Rules for people and agents are in [AGENTS.md](AGENTS.md); allowed tags are in [tags.md](tags.md). This README only covers setup.

## Requirements

- [Obsidian](https://obsidian.md) desktop 1.15.1 or later
- Git, and access to the client's private repo on GitHub
- Obsidian community plugins: [obsidian-git](https://github.com/Vinzent03/obsidian-git) 2.44.0 or later; [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) for drawings

## New client vault (about 30 minutes)

1. On GitHub, open this repo and choose **Use this template → Create a new repository**. Name it `<client>-brain` and make it **Private**.
2. Clone it next to the client's code repos, e.g. `~/git/<client>/<client>-brain` beside `~/git/<client>/<code-repo>`.
3. Open the folder in Obsidian as a vault. Turn off Restricted mode, then install and enable **obsidian-git** and **Excalidraw** from Community plugins. Their settings come with the vault.
4. Fill in the placeholders:
   - `index.md`: client, engagement, code repos, allowed model providers;
   - `AGENTS.md`, section **Client**: client and allowed model providers;
   - `tags.md`: one `repo/<name>` line per code repo.
5. Create the engagement note: **Insert template → engagement** in `engagement/`.
6. Search the vault for `CLIENT`, `ENGAGEMENT`, `REPOS` and `PROVIDERS`; nothing should be left.
7. Let obsidian-git commit and push, or commit and push yourself.

## New machine

1. Install Obsidian 1.15.1 or later and Git.
2. Clone each client vault you work on, next to that client's code repos, and open it in Obsidian.
3. Install the `handoff` skill once, from a clone of this template repo, so agents can use it in any code repo:

   ```sh
   git clone https://github.com/SvenBotha/obsidian-project-brain.git ~/git/obsidian-project-brain
   mkdir -p ~/.agents/skills ~/.claude/skills
   ln -s ~/git/obsidian-project-brain/.agents/skills/handoff ~/.agents/skills/handoff   # Codex, omp
   ln -s ~/git/obsidian-project-brain/.agents/skills/handoff ~/.claude/skills/handoff   # Claude Code
   ```

   `git pull` in that clone updates the skill everywhere.

## Connect a code repo

Add these three lines to the code repo's `AGENTS.md` (create it if needed), with the vault's path relative to the code repo and the client's allowed providers:

```markdown
Project notes for this client live in the vault at `../acme-brain`. Read its AGENTS.md at session start.
Allowed model providers for this client: Anthropic, OpenAI. If yours isn't listed, stop.
At the end of every session, run the `handoff` skill.
```

Agents need permission to write outside the code repo:

- **Claude Code:** start with `claude --add-dir ../acme-brain`, or add `"permissions": {"additionalDirectories": ["../acme-brain"]}` to the code repo's `.claude/settings.local.json`.
- **Codex:** start with `codex --add-dir ../acme-brain`. Codex keeps `.git` read-only, so it asks for approval to commit the handoff.
- **omp:** nothing to set.

## Tested with

| Check | Obsidian version | Result |
|---|---|---|
| Client home page lists only its own notes, opened alone | — | not yet run |
| Client home page lists only its own notes, nested in another vault | — | not yet run |
| Relative links resolve both nested and alone | — | not yet run |
