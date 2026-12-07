# Design

## Context

See proposal.md for why. Binding:
- AD-3 (Agent Skills, user-level install from the template repo);
- AD-8 and [ADR 0002](../../../docs/adr/0002-vault-at-sibling-path.md) (vault at `../<client>-brain`);
- AD-13 (commit order);
- AD-14 (numbering);
- AD-15 (providers);
- P-4 (only people accept).

Skill paths: Claude Code reads `.claude/skills` and `~/.claude/skills` ([docs](https://code.claude.com/docs/en/skills)); Codex reads `.agents/skills` and `~/.agents/skills` ([docs](https://learn.chatgpt.com/docs/build-skills.md)); omp reads both `.agents/skills` and `~/.agents/skills` ([docs](https://github.com/can1357/oh-my-pi/blob/main/docs/skills.md)).

## Goals / Non-Goals

**Goals:**
- One skill file that all three tools run the same way.
- Nothing installed in client code repos except the snippet.

**Non-Goals:**
- Writing to the vault during a session; the skill runs only at the end.

## Decisions

- **Skill frontmatter:** `name: handoff` (it must match the folder name, per the [spec](https://agentskills.io/specification)), and a `description` saying to use it at the end of a coding session or when asked for a handoff. The body is a numbered procedure under 500 lines.
- **Finding the vault:** the skill reads the vault path from the code repo's `AGENTS.md` (the snippet line). If the snippet is missing, it asks the user for the path instead of guessing. Tool-specific configuration isn't used (P-6).
- **Topic:** the agent picks 2–5 kebab-case words describing the main work, the same words as in the commit message.
- **Provider check:** the agent compares its own provider with the "Allowed model providers" line, which appears both in the snippet and in the vault's `AGENTS.md`. The vault's `AGENTS.md` wins if they differ.
- **Commit sequence:**
  1. Write the notes.
  2. `git add` with the explicit paths.
  3. `git commit`.
  4. `git pull --rebase`.
  5. If a new decision number clashes: rename the file, update its `number` and links, and `git commit --amend`.
  6. `git push`.
  7. On rejection: one more pull and push.
  8. On `index.lock`: wait 5 seconds, retry once.
- **Installing:** `ln -s <template clone>/.agents/skills/handoff ~/.agents/skills/handoff` and the same target at `~/.claude/skills/handoff`. omp reads `~/.agents/skills`. The template repo's `.claude/skills/handoff` is a relative symlink to `../../.agents/skills/handoff`, for sessions started inside the vault itself.
- **Write access:** the README lists `claude --add-dir ../<client>-brain` (or `additionalDirectories`), Codex `--add-dir`, and omp's default. Codex keeps `.git` read-only, so the commit asks for approval ([docs](https://learn.chatgpt.com/docs/agent-approvals-security.md)); this is accepted.

## Risks / Trade-offs

- [Tools refuse writes through the owner's symlink] → test with each tool; if one refuses, document granting the real path `Macintux.brain/clients/<client>-brain` instead.
- [Agents misjudge their own provider] → the provider line names providers plainly ("Anthropic, OpenAI"); a person can also check `model` on each handoff.
- [Skill behaviour differs between tools] → task 4.1 compares outputs from all three tools on the same session.
