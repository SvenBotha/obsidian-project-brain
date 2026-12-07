# Proposal

## Why

Coding agents make decisions quickly and forget them when the session ends. The `handoff` skill makes every session end with a handoff note and proposed decisions in the client's vault, written the same way by Claude Code, Codex and omp. This is the core promise of the pitch. Build slice 3.

## What Changes

- An Agent Skill, `handoff`, in the template repo, readable by Claude Code, Codex and omp.
- A one-time, per-machine install of the skill at user level, so it runs from any code repo.
- A three-line snippet for each client code repo's `AGENTS.md`: the vault path, the allowed model providers, and "run `handoff` at session end".
- Per-tool instructions for giving the agent write access to the vault.

## Capabilities

### New Capabilities
- `session-handoff`: writing the end-of-session handoff and proposed decisions into the client vault, and committing and pushing them safely.

### Modified Capabilities

None.

## Impact

- New files in the template repo: `.agents/skills/handoff/SKILL.md` and the `.claude/skills/handoff` symlink. The README also gains the new-machine and code-repo steps.
- Each client code repo gains three lines in its `AGENTS.md`; nothing else in the client's repos changes (AD-8).
- **Out of scope:**
  - a format check (AD-11);
  - MCP access (deferred);
  - anything in `Macintux.brain` beyond the symlinked path (`add-personal-vault`).
