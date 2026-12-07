# Refined idea

## One-liner

One Obsidian template for a private vault per client, where the team and its coding agents keep meetings, decisions, specs and session handoffs in one shared format, and the owner's own vault holds every client in one place.

## The problem

On a client engagement, what the team knows is scattered: meeting notes in one app, architecture decisions in chat threads, specs in the code repo, and what an AI coding agent did last session only in that session's history. When a new session starts, whether a person or an agent, nobody has the full picture. "Why did we pick this?" means digging.

AI coding agents make this worse and better at once. They make many decisions quickly, but they forget them when the session ends. They can also write documentation tirelessly, if they're told where and in what shape.

The owner works across many clients, so he also needs one place that shows all of them together with his own notes, without mixing the clients' vaults up for their teams.

## The solution

Each client gets its own private vault, created from a template in one click. It already has a place for everything: the engagement, meetings, decisions, specs, session handoffs, architecture, code and test notes.

At the end of every coding session, the agent writes a short handoff (what changed, what was decided, what's still open, what's next) and records any decisions as proposals, in a fixed format. People add meeting notes and their own decisions the same way, and only people accept a decision. Every note says what kind of note it is, who wrote it (a person or which agent) and when, and uses tags from one agreed list. The client's home page lists the latest handoffs and the open decisions, and any agent can answer "why did we pick X?" from the vault.

The owner's own vault, `Macintux.brain`, is made from the same template. It holds his daily notes and ideas, and every client vault sits inside it as a linked copy, so he opens one vault and sees everything. Each client's team opens only their own client's vault.

## Who it's for

The owner and his team first: developers and consultants on client engagements who use coding agents (Claude Code, Codex, omp) and are comfortable with Git. Whether client staff also use the vault is still open.

## Why this, why now

- Obsidian has been free for work since February 2025, and its notes are plain Markdown files, which suits both people and agents ([prior art](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/prior-art.md#team-sync)).
- Agents read files and use Git natively now. Claude Code's team found that agents searching files beat a vector database for code, and Karpathy reports a simple index note works for a few hundred pages, so no extra search service is needed at this scale ([feasibility](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/feasibility.md#search-embeddings-graph-or-grep)).
- Lots of "second brain for my AI agent" vaults exist, but they're for one person. A template for a team working for a client, with fixed note formats, barely exists ([prior art](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/prior-art.md#gap)).

## How it works

1. **Create:** "Use this template" on GitHub makes a private `<client>-brain` repo for each client, which opens in Obsidian.
2. **Write:** people use note templates in Obsidian; agents follow the vault's `AGENTS.md` and end every session with a handoff. Meeting notes are typed or pasted in.
3. **Tag:** every note uses tags from the vault's tag list (`tags.md`); new tags are added there first. Nothing blocks a commit.
4. **Sync:** everyone pulls and pushes through Git (Obsidian's Git plugin does it on a timer).
5. **See it all:** the owner's `Macintux.brain` includes every client vault as a Git submodule, so his home page spans all clients; agents search the files to answer questions.

![Client home](mockups/engagement-home.svg)

## What it takes

- **Effort:** the client template is about 2-4 focused days, plus about half a day for `Macintux.brain` (judgement, not measured).
- **Cost:** nothing beyond private GitHub repos and the agent subscriptions already in use.
- **Main risks:**
  - agents skipping the format (templates, the tag list and the handoff routine carry it; there's no automatic check yet);
  - Git conflicts when several people and agents edit the same note (agents mostly write new notes);
  - client confidentiality: one vault per client, `AGENTS.md` lists which AI providers each client allows, and agents in the owner's vault work in one client's folder at a time;
  - vaults inside a vault, which Obsidian's developers advise against: an hour's check before building `Macintux.brain`, with a plain separate vault as the fallback.
  - no editing from phones (Git only).

## First milestone

The client template, with six note types (engagement, meeting, decision, handoff, spec link, note), a tag list, `AGENTS.md`, the handoff routine and Bases views on the home page, plus `Macintux.brain` holding that client's vault. Used on one real engagement, it works if:
- at least 9 in 10 notes written by agents have the right properties and only listed tags;
- an agent answers at least 15 of 20 real questions ("why did we pick X?", "what did the client say about Y?") from the vault alone;
- merge conflicts happen less than about once a day;
- The owner's vault shows the client's notes correctly and syncs them without extra steps.

## Open questions

- Who uses a client vault: the owner's own team only, or client staff as well? With Git only, everyone needs GitHub access. **Needs the owner.**
- Which past engagement to use for the first trial. **Needs the owner.**
- Whether client vaults behave inside `Macintux.brain` (links, home-page views, sync). An hour's check before building it: the first task group of `add-home-views`.
- Whether one general `note` type is enough for code docs, test notes and diagrams, or they need their own types. The trial will show.
- How a coding agent finds the vault: the default is a clone next to the code repo; the trial will show if that's enough.
- Deferred until the basic version shows the need: template updates (Copier), stricter per-type checks, a notetaker and meeting importer, access from chat apps (MCP), extra search (qmd), a site for the client, phone editing (Obsidian Sync or Relay). See [architecture](architecture.md#16-deferred-and-open-questions).

## How the idea changed

| Date | Change | Why |
|---|---|---|
| 2026-12-07 | Original: a forkable Obsidian template for many users and agents, with connectors, maybe embeddings or a graph, templates for engagement docs, meetings (maybe a notetaker), Excalidraw diagrams, code, test and spec docs and agent handoffs, automatic tagging; plus the owner's own Obsidian setup as a separate Macintux repo | The owner's [idea.md](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/idea.md) |
| 2026-12-07 | A template repo instead of a fork; note formats checked outside Obsidian; plain files and `AGENTS.md` before connectors; no embeddings or graph to start; OpenSpec stays in the code repo; the personal setup becomes a settings repo, `Macintux.obsidian` | First exploration: GitHub forks of a public repo can't be private; Obsidian can't require properties, and agents write files directly ([feasibility](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/feasibility.md#what-changes-from-the-original-idea)) |
| 2026-12-07 | One vault per client. Basic version first: six note types and a commit check on three fields. Git only, no Obsidian Sync or Relay. Anarlog for meetings, exported by hand. Copier, MCP, qmd, a client site, a meeting importer and `Macintux.obsidian` are deferred | The owner's decisions: start simple and add parts only when they're missed |
| 2026-12-07 | No notetaker: meetings typed or pasted by hand. One template, not two: the owner's personal vault, `Macintux.brain`, is made from the client template and holds every client vault as a Git submodule. It replaces the `Macintux.obsidian` settings repo | The owner's decisions: his own vault is for everything in one place, while each client keeps a separate vault for its team. One template keeps the note formats identical |
| 2026-12-07 | No format check or hook: templates, a controlled tag list (`tags.md`) and the handoff routine set the shape. Agents reach the vault at `../<client>-brain` and read the client's allowed AI providers at session start. Decisions gain a `rejected` status and only people accept them | Architect stage: the owner asked to keep it simple and not restrict anyone; reviews found the provider, numbering and commit-order gaps ([architecture](architecture.md), [ADRs](adr/)) |
