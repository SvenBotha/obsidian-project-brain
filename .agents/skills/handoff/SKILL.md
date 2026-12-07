---
name: handoff
description: Write the end-of-session handoff and any proposed decisions into the client's Obsidian vault, then commit and push them. Use at the end of every coding session in a client code repo, or when the user asks for a handoff.
---

# Handoff

Record what this session did in the client's vault: one handoff note, one proposed decision note per decision made, one commit. Follow every step in order.

## 1. Find the vault

1. Read the code repo's `AGENTS.md`. Find the line `Project notes for this client live in the vault at \`<path>\``. The path is relative to the code repo.
2. If there's no such line, ask the user for the vault path. Don't guess.
3. Stop and write nothing if:
   - the path doesn't exist or isn't a Git repo → tell the user to clone the client vault there (or, on the owner's machine, link it: `ln -s ~/Macintux.brain/clients/<client>-brain <path>`);
   - `git -C <vault> symbolic-ref -q HEAD` fails (detached HEAD) → tell the user to run `git -C <vault> switch main`.
4. If writing into the vault is refused, tell the user how to allow it, then stop:
   - Claude Code: start with `claude --add-dir <path>`, or add `"permissions": {"additionalDirectories": ["<path>"]}` to the code repo's `.claude/settings.local.json`;
   - Codex: start with `codex --add-dir <path>`. Codex keeps `.git` read-only, so the commit will ask for approval;
   - omp: no setting needed.

## 2. Check the rules

1. Read `<vault>/AGENTS.md` and `<vault>/tags.md`.
2. Find "Allowed model providers" in the vault's `AGENTS.md`. If your model provider isn't listed, say so and stop without writing.
3. Follow the vault's conventions. If they differ from this skill, the vault's `AGENTS.md` wins.

## 3. Write the handoff

1. Collect:
   - `repo`: the code repo's folder name (e.g. `route-api`);
   - `branch`: `git branch --show-current` in the code repo;
   - date: today, `YYYY-MM-DD`;
   - topic: 2–5 kebab-case words for the session's main work (e.g. `driver-auth`);
   - author: `agent/claude-code`, `agent/codex` or `agent/omp`; `model`: your model ID.
2. File: `<vault>/sessions/<date>-<repo>-<topic>.md`. If it exists, add `-2` (then `-3`, …). Never overwrite.
3. Copy `<vault>/templates/handoff.md`. Replace `{{title}}` with a short title and `{{date}}` with today's date. Fill `author`, `model`, `repo`, `branch`.
4. Fill the four sections, briefly and concretely:
   - **What changed:** files, behaviour, tests (with results);
   - **Decisions:** one line per decision, each linking its decision note;
   - **Open questions:** each marked with who it needs: the owner, the team or the client;
   - **Next:** what the next session should start with.
5. Tags: only tags listed in `tags.md`. Add `repo/<repo>` if it's listed. If it isn't, add it to `tags.md` under "Repos" with a one-line meaning, then use it.

## 4. Write the decisions

For each decision made in the session (skip this if there were none):
1. Number: the highest `NNNN` in `<vault>/decisions/` plus one, four digits.
2. File: `<vault>/decisions/<NNNN>-<title>.md`, title 2–5 kebab-case words.
3. Copy `<vault>/templates/decision.md`. Set `number: "<NNNN>"`, keep `status: proposed`, fill `author`, `model`, and `related` with a relative link to the handoff (`[[../sessions/<handoff file name without .md>]]`). Fill Context, Options, Outcome, Consequences.
4. Never set `accepted`, `rejected` or `superseded`; only a person does. If the decision replaces an older one, set `supersedes` to a relative link to it and leave the old note unchanged.
5. In the handoff's Decisions section, link it: `[[../decisions/<NNNN>-<title>]]`.

Never write passwords, tokens or keys in any note; say where they're kept.

## 5. Commit and push

Run these in the vault, in this order, staging only the files you wrote. **Never push before step 4 prints nothing.**

1. `git add <each file you wrote>` (the handoff, the decisions, and `tags.md` if you changed it). Never `git add -A` or `git add .`.
2. `git commit -m "handoff(<repo>): <topic in words>"`.
3. `git pull --rebase --autostash`.
4. Check for duplicate decision numbers: `ls decisions | grep -E '^[0-9]{4}-' | cut -c1-4 | sort | uniq -d`. If it prints a number used by one of your decisions: rename yours to the next free number, update its `number`, update the links to it in your handoff, `git add` the renamed files, `git commit --amend --no-edit`, and run this check again.
5. `git push`.
6. If the push is rejected: repeat steps 3–5 once. If it's rejected again, leave the commit in place and tell the user it isn't pushed.
7. If Git reports `index.lock` exists: wait 5 seconds and retry that command once.

## 6. Report

Tell the user, in a few lines:
- the handoff path and each decision path;
- the commit hash, and whether it was pushed;
- anything that needs a person: decisions waiting to be accepted, and open questions.
