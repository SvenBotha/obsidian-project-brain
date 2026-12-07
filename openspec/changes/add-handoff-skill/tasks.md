# Tasks

## 1. Skill

- [x] 1.1 Write `.agents/skills/handoff/SKILL.md` (name, description, procedure: read rules, provider check, detached-HEAD check, write handoff and proposed decisions, commit sequence, failure messages). Verify `name` matches the folder and the body is under 500 lines
- [x] 1.2 Add the relative symlink `.claude/skills/handoff → ../../.agents/skills/handoff`. Verify Claude Code lists `handoff` when started inside the template repo

## 2. Machine and code-repo setup (README)

- [ ] 2.1 Document the user-level install: clone the template repo and symlink into `~/.agents/skills` and `~/.claude/skills`. Verify `handoff` is listed in Claude Code, Codex and omp started in an unrelated folder
- [ ] 2.2 Document the three-line code-repo snippet and per-tool write access. Verify each tool can create a file in `../<client>-brain` from a scratch code repo after following the steps

## 3. Behaviour checks (scratch vault and scratch code repo)

- [x] 3.1 End a session with two decisions. Verify one handoff named `YYYY-MM-DD-<repo>-<topic>.md`, two `proposed` decisions linked relatively, and one commit `handoff(<repo>): <topic>` on the remote
- [x] 3.2 Run a second same-topic session the same day. Verify the new file gets `-2` and the first is unchanged
- [x] 3.3 Push a conflicting decision number from another clone first. Verify the agent's decision is renumbered, its links updated, and no duplicate numbers are on the remote
- [x] 3.4 Leave an unsaved person's edit in the working copy. Verify the skill's commit contains only its own files
- [x] 3.5 Set the allowed providers to one the agent doesn't use. Verify nothing is written and the refusal names the provider rule
- [ ] 3.6 Point the snippet at a missing path, then detach the vault's HEAD. Verify that in each case nothing is written and the message says how to fix it
- [ ] 3.7 Make the remote reject pushes twice. Verify the commit stays local and the agent reports it
- [x] 3.8 Check every note the skill wrote. Verify all tags are in `tags.md`, all wikilinks are relative and resolve, and no secret appears

## 4. Cross-tool and symlink checks

- [ ] 4.1 Run the same short session end in Claude Code, Codex and omp. Verify the three handoffs differ only in `author` and `model`, and each took about five minutes or less
- [ ] 4.2 Repeat 3.1 through a symlinked `../<client>-brain` pointing elsewhere (as on the owner's machine). Verify each tool writes and commits; if a tool refuses, document granting the real path and re-verify
