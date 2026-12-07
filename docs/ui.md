# UI

There's no app to build. The interface is Obsidian itself, shaped by the template's notes, Bases views and properties, plus the `handoff` skill for agents. This describes the basic version ([decisions](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/feasibility.md#decisions-sven-2026-12-07)).

## Client home

![Client home](mockups/engagement-home.svg)

- **`index.md` is the front door,** for people and agents alike. Its header names the client, the current engagement, the code repos and which model providers the client allows; whoever creates the vault fills it in once.
- **The counters and tables are Bases views** (`views/*.base`) embedded in the note, so they update from frontmatter with no community plugin: open decisions, specs in progress, handoffs this week, the latest meeting.
- **Recent handoffs** show who wrote each one: `agent/claude-code`, `agent/omp` or `human/owner`. People see at a glance what agents did since they last looked.
- **Open decisions** link back to where they were raised (a handoff or a meeting), so "why did we pick this?" is one click away.
- The file tree follows the layout in [architecture](architecture.md#6-building-blocks); `templates/` is greyed out because people rarely open it, and `tags.md` sits at the root next to `index.md` and `AGENTS.md`.

## A handoff written by an agent

![Agent-written handoff with its commit](mockups/agent-handoff.svg)

- **Properties come first,** copied from the handoff template: `type`, `author`, `model`, repo and branch, `created`, tags from `tags.md`, and `related` links to the decision and the OpenSpec change.
- **The body has four fixed sections:** What changed, Decisions, Open questions (each marked with who it needs: the owner, the team or the client), and Next. The next session, by anyone, starts by reading the latest handoff.
- **The commit** (right) is the agent's last step: it stages only the files it wrote, commits once, pulls, then pushes. The decision it wrote is `proposed`; a person accepts or rejects it later.

## Flows (not drawn)

- **Start a client vault:** "Use this template" on GitHub, as a private repo named `<client>-brain`. Clone it next to the client's code repos, open it in Obsidian, install obsidian-git from Community plugins, fill in `index.md` and the client section of `AGENTS.md`, and add a `repo/<name>` tag per code repo to `tags.md`.
- **Connect a code repo:** add three lines to the code repo's `AGENTS.md`: where the vault is, which model providers the client allows, and "run the `handoff` skill at the end of every session". Give the agent write access to the vault ([architecture](architecture.md#11-deployment-and-operations)).
- **New note by a person:** the Templates command (or a hotkey per type) inserts the template; tags come from `tags.md`.
- **Close a coding session:** the agent runs the `handoff` skill: write the handoff, write any decisions as `proposed`, link them, commit only those files, pull, push.
- **Record a meeting:** type notes during the call, or paste a transcript afterwards (for example from Teams) into `meetings/YYYY-MM-DD-<topic>.md`; add the frontmatter (or ask an agent to), and turn agreed decisions into `decision` notes.
- **Add a client to the owner's vault:** in `Macintux.brain`, `git submodule add <client repo> clients/<client>-brain`, check out its main branch with tracking, and commit. obsidian-git's submodule option then syncs it with everything else.
- **Ask the vault a question:** open a coding agent (Claude Code, omp) in the vault folder and ask. It reads `AGENTS.md`, then `index.md`, then greps.

The owner's own vault, `Macintux.brain`, looks the same, with a home page that spans every client plus his personal folders ([architecture](architecture.md#6-building-blocks)). Chat-app access, a client-facing site and mobile editing come later ([architecture](architecture.md#16-deferred-and-open-questions)).
