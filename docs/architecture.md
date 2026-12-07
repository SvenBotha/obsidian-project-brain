# Architecture

> Status: architected 2026-12-07 · Inputs: [pitch.md](pitch.md), [feasibility.md](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/feasibility.md) (in the private `.ideas` repo)

## 1. Context and scope

What and why: see [pitch.md](pitch.md). In short, there is one GitHub template for Obsidian vaults. Each client gets a private vault made from it, where the team and its coding agents keep meetings, decisions, specs and session handoffs in one format. The owner's own vault, `Macintux.brain`, is made from the same template and holds every client vault as a Git submodule.

Scope is the **basic version** ([feasibility decisions](https://github.com/SvenBotha/.ideas/blob/2845d1cd380eb20e76a4be8751fef334910a06b7/ideas/2026-12-07-obsidian-project-brain/feasibility.md#decisions-sven-2026-12-07)):
- a template repo with six note types, `AGENTS.md`, a `handoff` skill, a tag list, Bases views and shared Obsidian settings;
- `Macintux.brain`.

Nothing runs on a server; there is no code to deploy.

```mermaid
flowchart LR
  Owner(["Owner"])
  Team(["Teammates<br/>(developers, consultants)"])
  Agents(["Coding agents<br/>Claude Code · Codex · omp"])
  subgraph Sys["Project brain"]
    Tpl["Template repo<br/>obsidian-project-brain"]
    CV["Client vaults<br/>&lt;client&gt;-brain"]
    MB["Macintux.brain"]
  end
  GH[("GitHub<br/>private repos")]
  Obs["Obsidian desktop<br/>+ obsidian-git"]
  Code["Code repos<br/>(any owner)"]
  LLM["Model providers<br/>(per agent)"]

  Owner --> Obs
  Team --> Obs
  Obs <--> CV
  Obs <--> MB
  Agents -- "write handoffs + decisions" --> CV
  Agents -. "work in" .-> Code
  Agents -. "send notes they read" .-> LLM
  Tpl --> CV
  Tpl --> MB
  CV <--> GH
  MB <--> GH
```

Clients never get access (C-4).

## 2. Goals and non-goals

**Goals**
- Every client starts from the same structure and note formats.
- Coding agents leave a handoff and proposed decisions after every session, in the client's vault.
- People and agents find "why did we pick X?" from the home page or with grep.
- The owner sees every client and his own notes in one vault.

**Non-goals** (for now; see [§16](#16-deferred-and-open-questions)):
- automated checks of note format;
- template updates for existing vaults;
- a notetaker or meeting import;
- MCP access for chat apps;
- a search index;
- a client-facing site;
- mobile;
- any server or Obsidian plugin of our own.

## 3. Quality goals

| ID | Goal | How we notice |
|---|---|---|
| Q-1 | The home page works | The latest handoffs and open decisions show on the client's `index.md`; this needs a correct `type` on every note |
| Q-2 | Quick setup | A new client vault is usable in about 30 minutes, following its README |
| Q-3 | Cheap handoffs | Writing a handoff takes an agent a few minutes at the end of a session |
| Q-4 | Isolation | A client repo never contains another client's notes or the owner's personal notes or settings |
| Q-5 | No lock-in | Every note is plain Markdown that any editor reads |

## 4. Constraints and principles

**Constraints**
- C-1 Only code that is free to use.
- C-2 Git is the only sync, on private GitHub repos; no server.
- C-3 Obsidian desktop, free tier; no mobile.
- C-4 One vault per client, used only by the owner's team; clients never get access.
- C-5 Works with Claude Code, Codex and omp.
- C-6 Basic version only; the deferred parts stay out (P-7).

**Principles**
- **P-1 Plain files are the product.** Nothing lives only in a plugin, service or database.
- **P-2 One contract for note shape.** The `templates/` folder defines each note type's properties; `AGENTS.md` lists the types and `tags.md` the tags. Nothing else redefines them.
- **P-3 Conventions over enforcement.** Templates and instructions set the shape; nothing blocks a commit.
- **P-4 Only people accept decisions.** Agents can write and edit notes, but record decisions as `proposed`.
- **P-5 Nothing crosses client boundaries.** A client vault never refers into another client or into `Macintux.brain`. `Macintux.brain` may refer to clients.
- **P-6 Agent-neutral.** `AGENTS.md` and Agent Skills are the source; tool-specific files only point to them.
- **P-7 Add a part only when its trigger fires** ([§16](#16-deferred-and-open-questions)).

## 5. Solution strategy

- **Repos, not services.** The product is a template repository; each client vault is a copy (AD-1). The owner's vault is another copy that holds the client vaults as Git submodules ([ADR 0001](adr/0001-one-template-personal-vault-with-client-submodules.md)).
- **Templates are the contract.** People insert them in Obsidian; agents copy them (AD-6). No checker ([ADR 0004](adr/0004-conventions-over-enforcement.md)).
- **Nested-safe by construction.** Relative links and folder-scoped views work both when a client vault is opened alone and when it's inside `Macintux.brain` ([ADR 0003](adr/0003-relative-links-and-folder-scoped-views.md)).
- **Agents reach the vault by a fixed relative path**, `../<client>-brain` next to each code repo ([ADR 0002](adr/0002-vault-at-sibling-path.md)).

Dependency direction (what may refer to what):

```mermaid
flowchart LR
  MB["Macintux.brain"] --> CV["Client vault"]
  CR["Code repo AGENTS.md"] -- "path ../&lt;client&gt;-brain" --> CV
  CV -- "Markdown URLs only" --> CR2["Code repo / OpenSpec change"]
  CV -. "forbidden" .-x MB
  CV -. "forbidden" .-x CV2["Another client vault"]
```

## 6. Building blocks

```mermaid
flowchart TB
  subgraph Tpl["Template repo: obsidian-project-brain (public)"]
    L["Layout + index.md + README"]
    T["templates/ (6 types)"]
    TG["tags.md"]
    A["AGENTS.md + CLAUDE.md"]
    S[".agents/skills/handoff<br/>(+ .claude/skills symlink)"]
    V["views/*.base"]
    O[".obsidian/ shared settings"]
  end
  subgraph CV["&lt;client&gt;-brain (private, per client)"]
    CVn["copy of the above<br/>+ client notes"]
  end
  subgraph MB["Macintux.brain (private)"]
    P["daily/ ideas/ notes/"]
    C["clients/&lt;client&gt;-brain (submodules)"]
    MO[".obsidian/ owner's settings"]
  end
  U["User-level skill install<br/>~/.agents/skills · ~/.claude/skills"]
  Tpl -- "Use this template" --> CV
  Tpl -- "Use this template (once)" --> MB
  CV -- "git submodule add" --> C
  S -- "ln -s" --> U
```

| Block | Responsibility |
|---|---|
| Layout, `index.md`, README | Folders for each note type; the home page that embeds the views; setup steps for a new client and a new machine |
| `templates/` | One template per note type; the note contract (AD-6) |
| `tags.md` | The allowed tags, one line each; new tags are added here first |
| `AGENTS.md`, `CLAUDE.md` | Rules for agents: note types, conventions ([§13](#13-consistency-conventions)), the client's allowed model providers. `CLAUDE.md` is only `@AGENTS.md` |
| `handoff` skill | Writes the end-of-session handoff and proposed decisions, then commits and pushes the vault |
| `views/*.base` | Handoffs, open decisions and specs, limited to the vault's own folder |
| `.obsidian/` (shared) | Core plugins, obsidian-git, Excalidraw with compression off, relative link format; personal files git-ignored |
| `Macintux.brain` | The owner's vault: personal folders, client submodules, his own settings, a home page across clients |
| User-level install | Symlinks so the `handoff` skill works from any code repo |

**Source tree seed**

```
obsidian-project-brain/ → <client>-brain/      (same tree; client notes fill the folders)
  AGENTS.md            types table, conventions, MUST list, client section (allowed providers)
  CLAUDE.md            @AGENTS.md
  README.md            new-client and new-machine setup
  index.md             home page: embeds the three views
  tags.md              allowed tags
  engagement/          one engagement note + stakeholder notes
  meetings/  decisions/  specs/  sessions/
  architecture/  code/  testing/  notes/  inbox/
  views/               handoffs.base  decisions.base  specs.base
  templates/           engagement.md meeting.md decision.md handoff.md spec.md note.md
  .agents/skills/handoff/SKILL.md
  .claude/skills/handoff → ../../.agents/skills/handoff
  .obsidian/           app.json core-plugins.json community-plugins.json templates.json
                       plugins/obsidian-git/data.json  plugins/obsidian-excalidraw-plugin/data.json
                       (settings only; plugin code comes from Community plugins)
  .gitignore

Macintux.brain/
  (the same tree, made once from the template) + daily/  ideas/
  clients/<client>-brain/   Git submodules
  .obsidian/           the owner's own settings, committed
```

## 7. Runtime view

**F1. New client**

```mermaid
sequenceDiagram
  actor S as Owner
  participant GH as GitHub
  participant CV as acme-brain
  participant MB as Macintux.brain
  participant CR as Code repo
  S->>GH: Use this template → private acme-brain
  S->>MB: git submodule add (URL) clients/acme-brain<br/>(check out main, set tracking)
  S->>S: ln -s Macintux.brain/clients/acme-brain ../acme-brain (next to code repos)
  S->>CV: fill index.md, add repo/… tags to tags.md, fill the client section of AGENTS.md (allowed providers)
  S->>CR: add the 3-line snippet to AGENTS.md: vault path, allowed providers, "run handoff at session end"
  Note over S,GH: Teammates: clone acme-brain next to the code repos, open it in Obsidian, install obsidian-git
```

**F2. Session handoff**

```mermaid
sequenceDiagram
  participant AG as Agent (in code repo)
  participant CV as ../acme-brain
  participant GH as GitHub
  AG->>CV: read AGENTS.md (at session start: allowed providers), tags.md, templates/handoff.md, templates/decision.md
  AG->>CV: refuse if HEAD is detached; write sessions/2026-12-07-route-api-driver-auth.md
  AG->>CV: write decisions/NNNN-entra-id-driver-login.md (next number, status: proposed)
  AG->>CV: git add (only the files it wrote); commit "handoff(route-api): driver auth"
  AG->>CV: git pull --rebase (if a decision number now clashes: renumber own note + links, amend)
  AG->>GH: git push (on rejection: pull --rebase, retry once, else report)
```

**F3. The owner's overview**

```mermaid
sequenceDiagram
  actor S as Owner
  participant O as Obsidian (Macintux.brain)
  participant G as obsidian-git
  participant GH as GitHub
  S->>O: open Macintux.brain/index.md (views across clients)
  S->>O: edit clients/acme-brain/decisions/0007 → status: accepted
  G->>G: Commit-and-sync: commit inside each submodule, then the parent
  G->>GH: push acme-brain, then Macintux.brain
```

F4 (a person inserts a template, and obsidian-git syncs on a timer) and F5 (an agent opened in the vault reads `AGENTS.md`, then `index.md`, then greps) have no branching worth drawing.

## 8. Data model

```mermaid
erDiagram
  ENGAGEMENT ||--o{ MEETING : "has"
  ENGAGEMENT ||--o{ HANDOFF : "has"
  MEETING ||--o{ DECISION : "raises"
  HANDOFF ||--o{ DECISION : "raises"
  HANDOFF }o--o{ SPEC : "touches"
  DECISION ||--o| DECISION : "supersedes"
  SPEC }o--|| OPENSPEC_CHANGE : "links (URL)"
  NOTE }o--o{ NOTE : "related"
```

- **Ownership:** each note belongs to exactly one client vault. `Macintux.brain` owns only its personal folders.
- **Common properties** (every note): `type`, `author`, `created`; optional `updated`, `tags`, `related`, `model` (agent-written notes).
- **Decision:** proposed → accepted or rejected (a person only). When a person accepts a decision that has `supersedes`, they set the old decision to `superseded` in the same edit. Nothing is deleted.
- **Engagement:** active → closed.
- **Spec:** proposed → applied → archived, mirroring the OpenSpec change.

## 9. Interfaces

**Note properties** (from the templates)

| Type | Folder | Properties beyond the common three |
|---|---|---|
| `engagement` | `engagement/` | `name`, `status` (`active` \| `closed`), `repos`, `start` |
| `meeting` | `meetings/` | `date`, `attendees`, `decisions` (links), `actions` |
| `decision` | `decisions/` | `number`, `status` (`proposed` \| `accepted` \| `rejected` \| `superseded`), `supersedes` (a link to the old decision), `decided-by` (set by the person who accepts or rejects); body: context, options, outcome, consequences |
| `handoff` | `sessions/` | `repo` (the repo's name, e.g. `route-api`), `branch`, `tags` including `repo/<name>`; body: What changed, Decisions, Open questions, Next |
| `spec` | `specs/` | `repo`, `change` (OpenSpec change ID), `url`, `stage` (`proposed` \| `applied` \| `archived`) |
| `note` | `architecture/`, `code/`, `testing/`, `notes/`, and `engagement/` (except the one `engagement` note) | `tags` with a `topic/…` tag |

**`handoff` skill** (`.agents/skills/handoff/SKILL.md`)
- Trigger: the end of a coding session, or the user asking for a handoff. A person may also write a handoff by hand from the template.
- Inputs: the vault path (from the code repo's `AGENTS.md`, default `../<client>-brain`), the repo and branch, and the session itself.
- Output: one `handoff` note, zero or more `decision` notes (`proposed`), links between them, one vault commit, pushed.
- Order: write → stage only its own files → commit → pull with rebase → renumber a clashing decision if needed → push.
- Failures:
  - vault not found → say how to clone or link it, write nothing;
  - HEAD detached → say how to switch to the branch, write nothing;
  - the agent's model provider isn't on the client's list → stop and say so;
  - push rejected → pull with rebase, retry once, then leave the commit and report;
  - `index.lock` held → wait a few seconds, retry once;
  - no write permission → name the flag or setting that grants it ([§11](#11-deployment-and-operations)).
- Source: installed per machine from a clone of the template repo, not from a client vault, so no client's copy changes the skill for others.

**Code-repo snippet** (three lines in the code repo's `AGENTS.md`; the path is relative to the code repo and is `../<client>-brain` unless that repo lives elsewhere):

```markdown
Project notes for this client live in the vault at `../acme-brain`. Read its AGENTS.md at session start.
Allowed model providers for this client: Anthropic, OpenAI. If yours isn't listed, stop.
At the end of every session, run the `handoff` skill.
```

**Views** (`views/handoffs.base`, `views/decisions.base`, `views/specs.base`): each filters on `type` and on `file.inFolder(this.file.folder)`, and is embedded in `index.md` at the vault root. "Open decisions" means `status: proposed`. If the folder filter fails the nesting check, every template gains a `client` property (the vault's name) and the views filter on it instead (AD-10). `Macintux.brain/index.md` embeds its own views that filter on `type` only, across all clients.

## 10. Stack

| Concern | Pick | Version | Source | Rejected, and why |
|---|---|---|---|---|
| Editor | Obsidian desktop | ≥ 1.15.1 (2026-11-12) | [changelog](https://obsidian.md/changelog/2026-11-12-desktop-v1.15.1/) | Other Markdown editors: no Bases or graph; still readable (Q-5) |
| Sync | Git + obsidian-git | ≥ 2.44.0 (2026-11-23); submodules since 1.10.0 | [release](https://github.com/Vinzent03/obsidian-git/releases/tag/2.44.0), [features](https://github.com/Vinzent03/obsidian-git/blob/master/docs/Features.md) | Obsidian Sync, Relay: deferred, only for mobile or live co-editing |
| Views | Bases (core) | with Obsidian | [Bases syntax](https://github.com/obsidianmd/obsidian-help/blob/master/en/Bases/Bases%20syntax.md) | Dataview: community plugin, no push since 2025-11 |
| Templates | Templates (core) | with Obsidian | [help](https://raw.githubusercontent.com/obsidianmd/obsidian-help/master/en/Plugins/Templates.md) | Templater: its JavaScript templates can't run outside Obsidian, so agents couldn't use them |
| Diagrams | Mermaid (native); Excalidraw plugin, compression off | Excalidraw ≥ 2.29.4 (2026-11-22) | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.29.4) | Compressed Excalidraw: unreadable to agents and Git diffs |
| Agent instructions | `AGENTS.md` + `CLAUDE.md` with `@AGENTS.md` | — | [Claude Code memory](https://code.claude.com/docs/en/memory#agents-md), [Codex AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md), [omp context files](https://github.com/can1357/oh-my-pi/blob/main/docs/context-files.md) | A file per tool: instructions drift |
| Skill format | Agent Skills | spec as of 2026-12 | [agentskills.io](https://agentskills.io/specification) | Slash commands per tool: three copies |
| Agents supported | Claude Code, Codex CLI, omp | tested against 2.1.337, 0.174.0, 19.4.8 | [Claude Code](https://github.com/anthropics/claude-code/releases/tag/v2.1.337), [Codex](https://github.com/openai/codex/releases/tag/rust-v0.174.0), [omp](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.8) | — |
| Distribution | GitHub template repository (public) | — | [GitHub docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) | Fork: [forks of a public repo stay public](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-permissions-and-visibility-of-forks). Copier: deferred |

## 11. Deployment and operations

- **Environments:** none. A vault is a repo; "deploying" is `git push`.
- **Hosting and cost:** GitHub; the template repo is public, client vaults and `Macintux.brain` are private. $0 beyond the agent subscriptions already in use.
- **New machine (once):**
  - install Obsidian ≥ 1.15.1 and Git;
  - clone the template repo (e.g. `~/git/obsidian-project-brain`) and link the skill from it at user level: `ln -s ~/git/obsidian-project-brain/.agents/skills/handoff ~/.agents/skills/handoff` (Codex, omp) and the same target at `~/.claude/skills/handoff` (Claude Code). Paths from [Claude Code skills](https://code.claude.com/docs/en/skills), [Codex skills](https://learn.chatgpt.com/docs/build-skills.md), [omp skills](https://github.com/can1357/oh-my-pi/blob/main/docs/skills.md);
  - Owner only: clone `Macintux.brain` with `--recurse-submodules`, then put every submodule on its branch: `git submodule foreach 'git switch main && git branch -u origin/main'`.
- **Write access to the vault from a code repo:**
  - Claude Code: `claude --add-dir ../acme-brain`, or `"permissions": {"additionalDirectories": ["../acme-brain"]}` in the code repo's `.claude/settings.local.json` ([permissions](https://code.claude.com/docs/en/permissions)).
  - Codex: `--add-dir ../acme-brain` or `writable_roots`. `.git` stays read-only inside writable roots, so the vault commit asks for approval ([approvals](https://learn.chatgpt.com/docs/agent-approvals-security.md)).
  - omp: no sandbox by default ([approval mode](https://github.com/can1357/oh-my-pi/blob/main/docs/approval-mode.md)).
- **Configuration:**
  - shared `.obsidian/app.json` sets `"newLinkFormat": "relative"` (key as used in community configs, e.g. [meowary](https://github.com/retran/meowary/blob/main/.obsidian.example/app.json));
  - the Excalidraw setting "Compress Excalidraw JSON in Markdown" is off;
  - `.gitignore` covers `.obsidian/workspace*.json`, `.obsidian/hotkeys.json`, `.obsidian/appearance.json` and everything under `.obsidian/plugins/` except the `data.json` of obsidian-git and Excalidraw, so plugin code is never committed (people install it from Community plugins);
  - obsidian-git: push on commit-and-sync on, auto commit-and-sync on a timer; in `Macintux.brain` also "update submodules" on.
  - `Macintux.brain` keeps the template's `templates/` and shared settings keys (`newLinkFormat`, Excalidraw compression) unchanged, because Obsidian uses its settings for the nested client vaults. Template changes go to the template repo first, then are copied into vaults.
- **Backups:** GitHub plus every clone.
- **Observability:** `git log` and the `author` property.
- **CI:** none.

## 12. Decisions

| ID | Decision | Binds | Prevents | ADR |
|---|---|---|---|---|
| AD-1 | One template. Each client gets a private repo made from it; `Macintux.brain` is made from it once and holds client vaults as Git submodules under `clients/` | template, client vaults, Macintux.brain | Diverging note formats; client notes stored in the owner's repo | [0001](adr/0001-one-template-personal-vault-with-client-submodules.md) |
| AD-2 | `AGENTS.md` is canonical; `CLAUDE.md` contains only `@AGENTS.md` | template, Macintux.brain | Per-tool instruction files drifting apart | — |
| AD-3 | The `handoff` skill follows Agent Skills at `.agents/skills/handoff/`, with a `.claude/skills/handoff` symlink, and is installed once per machine via user-level symlinks into a clone of the template repo | skill, machine setup | Three copies of the skill; skills missing when the agent runs in a code repo; one client's vault changing the skill for every client | — |
| AD-4 | *Withdrawn (gate 3):* warn-only pre-commit hook | — | — | — |
| AD-5 | Minimum versions: Obsidian 1.15.1, obsidian-git 2.44.0 | setup | Features (Bases, submodule sync) missing on old installs | — |
| AD-6 | `templates/` is the note contract; `AGENTS.md` lists the six types in one table; `tags.md` lists the allowed tags | templates, AGENTS.md, skill, views | Agents inventing properties or tags; a second contract file drifting from the templates | — |
| AD-7 | *Withdrawn (gate 3):* the check's runtime | — | — | — |
| AD-8 | Agents reach the vault by a relative path written in the code repo's `AGENTS.md`, `../<client>-brain` by default. On the owner's machine this is a symlink into `Macintux.brain/clients/`; teammates use a clone | skill, code-repo snippet, machine setup | Each agent or person choosing a different place; vault content added to client code repos | [0002](adr/0002-vault-at-sibling-path.md) |
| AD-9 | Links are relative (`newLinkFormat: "relative"`), and filenames carry a date or number | templates, settings, skill | Links that break when a client vault is opened alone or nested | [0003](adr/0003-relative-links-and-folder-scoped-views.md) |
| AD-10 | Views filter on `file.inFolder(this.file.folder)`. If the nesting check fails, fall back to a `client` property on every note | views, templates | One client's home page listing every client's notes inside `Macintux.brain` | [0003](adr/0003-relative-links-and-folder-scoped-views.md) |
| AD-11 | No automated format check in the basic version | template | Blocking or restricting people and agents | [0004](adr/0004-conventions-over-enforcement.md) |
| AD-12 | The template repo is public; it holds no client data | template | — | — |
| AD-13 | An agent's handoff is one vault commit of only the files it wrote, then a pull with rebase, then a push by the agent; it refuses to commit on a detached HEAD | skill | Agent files swept into obsidian-git's timed commits; a person's half-edited note pushed in the agent's commit; commits on no branch | — |
| AD-14 | A decision's number is final only after the pull: on a clash after rebase, the agent renumbers its own decision and its links before pushing. `supersedes` is a link, not a number | skill, templates | Two decisions with the same number; `supersedes` pointing at the wrong one | — |
| AD-15 | The code-repo snippet names the client's allowed model providers, and agents read the vault's `AGENTS.md` at session start | snippet, skill, AGENTS.md | Client code and notes sent to a provider the client didn't allow | — |

**Cascades and order:**
- AD-6 → AD-9 → AD-10: templates first, then the link format, then the views.
- AD-8 needs AD-3 (the skill must be installed at user level to run from a code repo).
- AD-1 needs AD-10 verified (the nesting check in slice 2) before `Macintux.brain` is built.

## 13. Consistency conventions

| Topic | Rule | Good | Avoid |
|---|---|---|---|
| File names | kebab-case with a sortable prefix: meetings `YYYY-MM-DD-<topic>`, decisions `NNNN-<title>` (next free number after pulling), handoffs `YYYY-MM-DD-<repo>-<topic>` (add `-2` if it exists), specs `<openspec-change-id>`. A topic or title is 2-5 words | `decisions/0007-entra-id-driver-login.md`, `sessions/2026-12-07-route-api-driver-auth.md` | `Decision about login.md` |
| Properties | YAML frontmatter, lowercase keys, `type`, `author`, `created` first, exactly as in the note's template | `type: decision` | `Type: Decision`, properties not in the template |
| Authors | `human/<github-username>` or `agent/<tool>`; the tool is `claude-code`, `codex` or `omp` | `author: agent/omp` | `author: Claude` |
| Dates | `YYYY-MM-DD` | `created: 2026-12-07` | `07/12/2026` |
| Links | Relative wikilinks inside the vault; Markdown URLs for code repos and OpenSpec changes; never to another client or `Macintux.brain` | `[[../decisions/0007-entra-id-driver-login]]` | `[[clients/acme-brain/decisions/0007…]]`, `[[0007]]` |
| Tags | Only tags listed in `tags.md`, namespaced `topic/…` or `repo/…`. The template starts with `topic/architecture`, `topic/code`, `topic/testing`, `topic/meeting`, `topic/security`; each vault adds `repo/<name>` per code repo at setup. Anyone adds a new tag to the vault's `tags.md` first; tags useful to every client also go into the template repo | `topic/auth` (after adding it to `tags.md`) | `#important`, `Auth` |
| State changes | Decisions are written as `proposed`; only a person sets `accepted` or `rejected`, and sets `decided-by` and `updated`. A replacement is a new decision with `supersedes: [[../decisions/0007-…]]`; the old one becomes `superseded` only when a person accepts the new one. Don't delete notes; set `updated` when editing | `status: proposed` | An agent writing `accepted`, or marking an accepted decision `superseded` |
| Secrets | Never in notes; say where they live | "API key: in 1Password, 'Acme staging'" | Pasting a token |
| Vault commits | One commit per handoff, `handoff(<repo>): <topic>`, staging only the files written; then pull with rebase, then push | `git add sessions/2026-12-07-route-api-driver-auth.md decisions/0007-…` | `git add -A`; several "wip" commits |
| Diagrams | Mermaid inside notes; Excalidraw only with compression off | A ` ```mermaid ` block in `architecture/system-overview.md` | A PNG export of a diagram |
| Not applicable | Error codes, money, logging, tests, dependency rules: there is no code | — | — |

**All agents MUST:**
1. At session start, read the vault's `AGENTS.md`, and stop if your model provider isn't allowed for this client.
2. Start every note from its template in `templates/`.
3. Set `type`, `author` and `created` on every note.
4. Use only tags from `tags.md`.
5. Use relative links that stay inside the vault.
6. Write decisions as `proposed`.
7. End every coding session with the `handoff` skill.
8. Never write secrets.
9. In `Macintux.brain`, work inside one client folder at a time and follow that client's `AGENTS.md`, including its allowed model providers.
10. Commit only the files you wrote, never on a detached HEAD.

## 14. Capability map

| Capability | Owner | Governed by | Key behaviors | Correctness properties |
|---|---|---|---|---|
| `vault-layout` | template | AD-1, P-1 | A folder per note type; `index.md` embeds the views; the README covers new-client and new-machine setup | For any vault made from the template, every folder in the layout exists and `index.md` renders its views |
| `note-templates` | template | AD-6, AD-9, P-2 | Six templates with their properties; Templates core plugin pointed at `templates/` | For any note created from a template, `type` is one of the six and `author` and `created` are present |
| `tag-vocabulary` | template | AD-6, P-2 | `tags.md` lists allowed tags with one line each | For any tag in any note, the tag appears in `tags.md` |
| `agent-instructions` | template | AD-2, AD-6, P-6 | `AGENTS.md`: types table, conventions, MUST list, the client's allowed providers; `CLAUDE.md` = `@AGENTS.md` | For any rule, it is stated in exactly one file |
| `obsidian-settings` | template | AD-5, AD-9, P-1, Q-4 | Shared core plugins, obsidian-git, Excalidraw uncompressed, relative links; personal files git-ignored | For any client repo, no personal settings file is tracked |
| `vault-views` | template | AD-10, P-5, Q-1 | Handoff, open-decision and spec views limited to the vault's folder | For any client vault, opened alone or inside `Macintux.brain`, its home page lists only that client's notes |
| `session-handoff` | skill | AD-3, AD-8, AD-13, AD-14, AD-15, P-4 | Handoff note plus proposed decisions; one commit of its own files, pull, push; user-level install from the template repo; the code-repo snippet; per-tool write access | For any session, exactly one handoff note is written; no agent-written decision has `status: accepted`; every link stays inside the vault; for any two decisions in a vault after a push, their numbers differ |
| `personal-vault` | Macintux.brain | AD-1, AD-10, P-5 | Made from the template; `daily/`, `ideas/`, `notes/`; clients as submodules; a home page across clients; the owner's settings | For any added client, its notes appear on the owner's home page, and edits there are pushed to the client's repo |

### Build slices

| # | Change | Capabilities | Depends on | MVP |
|---|---|---|---|---|
| 1 | `add-vault-skeleton` | vault-layout, note-templates, tag-vocabulary, agent-instructions, obsidian-settings | — | yes |
| 2 | `add-home-views` (includes the one-hour nesting check) | vault-views | 1 | yes |
| 3 | `add-handoff-skill` | session-handoff | 1 | yes |
| 4 | `add-personal-vault` | personal-vault | 1, 2, 3 | yes |

## 15. Risks and technical debt

- **[Agents drift from the conventions with no check]** → Templates, `AGENTS.md` and the `handoff` skill carry the rules; the owner spots problems as notes missing from views. Trigger for a check: [§16](#16-deferred-and-open-questions).
- **[Nested vaults misbehave]** Obsidian: "we recommend that you don't create vaults within vaults. Links may not be updated correctly" ([docs](https://github.com/obsidianmd/obsidian-help/blob/master/en/Files%20and%20folders/How%20Obsidian%20stores%20data.md)) → relative links and folder-scoped views (AD-9, AD-10). The nesting check in slice 2 runs before slice 4. Two fallbacks: if only the views leak across clients, add the `client` property (AD-10); if links or submodule sync fail, `Macintux.brain` becomes a separate vault without the clients ([ADR 0001](adr/0001-one-template-personal-vault-with-client-submodules.md)).
- **[`file.inFolder(this.file.folder)` at the vault root]** Untested when the embedding note is at the root of a vault opened alone → slice 2 checks it; the fallback is a `client` property (AD-10).
- **[Unpushed submodule pointers]** obsidian-git can commit a parent pointer to a submodule commit not yet pushed ([#581](https://github.com/Vinzent03/obsidian-git/issues/581)) → keep "push" on in obsidian-git; affects only `Macintux.brain`.
- **[Two Git writers in one working copy]** On every machine where the vault is open in Obsidian, the agent and obsidian-git's timer can run Git at the same moment → AD-13: the agent stages only its own files and commits once; on `index.lock` it retries once.
- **[Decision numbers clash across clones]** Two writers can pick the same next number → AD-14: renumber after rebase.
- **[Symlinked vault and agent permissions]** Whether Claude Code and Codex grant write access through a symlink or only to its real path is unverified → slice 3 tests it; if needed, add the real path (`Macintux.brain/clients/acme-brain`) to the allowed directories instead.
- **[Codex commit approvals]** `.git` is read-only in Codex writable roots → one approval per handoff; accepted.
- **[Windows]** Committed symlinks (`.claude/skills/handoff`) need `core.symlinks` on Windows → nobody on Windows today; if that changes, replace the symlink with a copy.
- **[Cross-client exposure in `Macintux.brain`]** An agent started at its root can read every client → MUST rule 9; start agents inside a client folder when working on that client.
- **[Template drift]** Vaults don't receive template improvements → accepted until Copier's trigger fires.
- **[Instruction files too long]** Codex caps combined `AGENTS.md` content at 32 KiB ([docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)), and Claude Code advises under 200 lines per file ([docs](https://code.claude.com/docs/en/memory)) → keep `AGENTS.md` short; the templates carry the detail.
- **[Plugin licences]** The Excalidraw plugin is AGPL-3.0 ([repo](https://github.com/zsviczian/obsidian-excalidraw-plugin)) → installed, not redistributed; vault content is unaffected [INFERENCE].

## 16. Deferred and open questions

| Item | Why deferred | Revisit when |
|---|---|---|
| A format check (script or hook) | Owner: keep it simple, don't restrict (gate 2-3) | Notes regularly go missing from views because of wrong properties or tags |
| Copier and template updates | One or two vaults don't need it | Several client vaults exist and the template keeps changing |
| More note types (`person`, `code-doc`, `test-plan`, `test-run`, `diagram`) | `note` with a `topic/…` tag covers them | Those notes get hard to find |
| Notetaker and meeting importer | Meetings are typed or pasted by hand | Doing that becomes a chore |
| MCPVault for chat apps | Coding agents read files directly | Someone wants to ask the vault from Claude Desktop or ChatGPT |
| qmd search | Grep, `index.md` and views suffice at this size | Questions go unanswered because notes use different words |
| Quartz client site | Clients never get access (C-4) | That constraint changes |
| Obsidian Sync or Relay | Git only (C-2), no mobile (C-3) | Someone needs the vault on a phone |
| CI | Nothing to check (AD-11) | A format check is added |
| Which past engagement to trial first | Doesn't change the architecture | Before slice 1 is used for real |

## 17. Validation

Run 2026-12-07.

**1. Lint.**
- No `TODO`, `TBD`, `NEEDS CLARIFICATION` or unconfirmed `[ASSUMPTION]` left in this file or `adr/`.
- `<client>`, `<repo>` and `<topic>` are intentional naming placeholders.
- AD and P IDs are unique; AD-4 and AD-7 are kept as withdrawn.
- Every tool in §10 has a version and a source.

**2. Coverage** (from `idea-refined.md` and `feasibility.md`)

| Item | Covered by |
|---|---|
| Private vault per client from one template | AD-1, AD-12, `vault-layout` |
| The owner's vault with every client | AD-1, `personal-vault`, ADR 0001 |
| Handoff after every session | AD-3, AD-8, AD-13, `session-handoff` |
| Decisions, proposed and accepted | P-4, AD-14, §8, §13 |
| Meetings typed or pasted | `note-templates` (`meeting`) |
| Specs linked to OpenSpec | §9 `spec`, P-5 |
| Architecture diagrams | §13 Diagrams, `obsidian-settings` |
| Code and test docs | `note` with `topic/code`, `topic/testing`; more types deferred |
| Normalised tags (gate 5) | AD-6, `tag-vocabulary` |
| Answers by grep, no index | F5, `agent-instructions`; qmd deferred |
| Q-1 to Q-5 | AD-10 · README setup · `session-handoff` · P-5 and `.gitignore` · P-1 |
| Risk: agents writing consistently | ADR 0004, §15, check deferred |
| Risk: Git conflicts | AD-13, AD-14, §15 |
| Risk: confidentiality | C-4, AD-15, MUST 1 and 9 |
| Risk: mobile | C-3, deferred |
| Risk: template drift | §15, Copier deferred |
| Risk: shared vs personal settings | `obsidian-settings`, §11 |
| Risk: instruction-file limits | §15 |
| Risk: licences | §15 |
| Risk: nested vaults | ADR 0001, ADR 0003, slice 2 |
| Risk: agents in `Macintux.brain` see every client | MUST 9 |
| Unknown: who uses a vault | C-4 (team only, gate 1) |
| Unknown: how an agent finds the vault | AD-8, ADR 0002 |
| Unknown: is grep enough | qmd deferred with trigger |
| Unknown: valid notes without a check | ADR 0004, trigger in §16 |
| Unknown: is `note` enough | Deferred with trigger |
| Unknown: which engagement to trial | §16 |

No gaps.

**3. Principles gate.** Each AD-n was checked against P-1 to P-7. No AD breaks a principle. One choice goes against vendor advice rather than a principle:

| Violation | Why needed | Simpler alternative rejected because |
|---|---|---|
| AD-1 nests client vaults inside `Macintux.brain`, against Obsidian's advice | The owner wants everything in one place | A separate personal vault isn't one place; it remains the fallback |

**4. Adversarial review** (a subagent reading only this file and `adr/`). Five divergences found, all fixed:
- the allowed providers were read too late → AD-15, MUST 1, the 3-line snippet;
- an agent's proposal could retire an accepted decision, and proposals couldn't be rejected → `rejected` status; `superseded` only when a person accepts the replacement (§13);
- decision numbers were picked from a stale clone, and handoff names could collide → AD-14, handoff names include the repo;
- agent and obsidian-git commits collided on a dirty tree → AD-13 order: stage own files, commit, pull, push;
- submodules were detached on a new machine → §11 setup step, and the skill refuses a detached HEAD.

Two weaker findings were also fixed:
- client settings don't apply when nested → `Macintux.brain` keeps the template's keys (§11);
- one client's vault served the skill to every client → it's installed from the template repo (AD-3).

**5. Reader test** (a subagent reading only this file). Three of five answered surely before fixes. The gaps it found are now covered:
- the `repo` format and the handoff filename (§9, §13);
- who accepts and `decided-by` (§13);
- the starting tag list and how tags are added (§13);
- the two fallbacks for nesting (§15);
- the obsidian-git settings (§11);
- "open decisions" (§9);
- `engagement/` folder types (§9).

**6. Readiness.**
- Critical gaps: none.
- Important, settled in build slices 2 and 3:
  - `file.inFolder(this.file.folder)` at a vault root;
  - agent write access through the owner's symlink.
- Nice-to-have: which engagement to trial first.

**Ready for `/idea-spec`.**

## 18. Glossary

| Term | Meaning |
|---|---|
| Vault | A folder Obsidian opens; here, always a Git repo |
| Client vault | `<client>-brain`: one private repo per client, made from the template |
| `Macintux.brain` | The owner's private vault, holding his notes and every client vault as a submodule |
| Template repo | `obsidian-project-brain`, the public GitHub template every vault is made from |
| Handoff | The note an agent writes at the end of a coding session: what changed, decisions, open questions, next |
| Decision | A MADR-style note; agents write it as `proposed`, people accept it |
| Bases | Obsidian's core plugin for table and list views over note properties (`.base` files) |
| Submodule | A Git repo inside another; `Macintux.brain` records which commit of each client vault it includes |
| Agent Skill | A folder with a `SKILL.md`, read by Claude Code, Codex and omp |
