# 0002. Agents reach the vault at `../<client>-brain`

- Status: accepted
- Date: 2026-12-07
- Decided by: owner (proposed by Claude, omp)
- Binds: handoff skill, code-repo snippet, machine setup · Implements: AD-8

## Context and problem

Coding agents work in a client's code repos, which may belong to the client, but must write handoffs into the client's vault. How does an agent find the vault, the same way on every machine?

## Decision drivers

- The same instruction works for every person and every agent tool (P-6).
- Little or nothing added to a client's code repo.
- The owner's working copy of a client vault lives inside `Macintux.brain/clients/`.

## Considered options

1. **A fixed relative path, `../<client>-brain`, next to each code repo.** The owner makes it a symlink into `Macintux.brain/clients/`; teammates clone the vault there. Pros: one line in the code repo's `AGENTS.md`; visible and obvious. Cons: agents need write access outside their working directory (Claude `--add-dir`, Codex `writable_roots`); whether access through a symlink is granted is unverified.
2. **The vault as a submodule inside each code repo** (e.g. `docs/brain`). Pros: always present. Cons: adds our vault to what may be the client's repo; a second working copy on the owner's machine.
3. **A per-machine environment variable** (`BRAIN_DIR`). Pros: flexible. Cons: invisible to agents unless every tool is configured; differs per shell.

## Decision

Chosen: option 1, because it needs nothing but a three-line snippet in the code repo's `AGENTS.md` (vault path, allowed providers, run `handoff`) and a clone or symlink per machine. The owner was unsure whether it's a good solution; it's the simplest that works for all three agent tools. If a code repo doesn't sit next to the vault, its snippet gives the actual relative path.

## Consequences

- Good: no tool-specific configuration in the vault; the skill reads the path from `AGENTS.md`.
- Bad: each session needs write access to `../<client>-brain` (one flag, or one settings line per code repo).
- Bad: Codex keeps `.git` read-only, so each vault commit asks for approval ([docs](https://learn.chatgpt.com/docs/agent-approvals-security.md)).

## Confirmation

In build slice 3, run one handoff from a code repo with each of Claude Code, Codex and omp, through the owner's symlink. If a tool refuses the symlink, add the real path (`Macintux.brain/clients/<client>-brain`) to its allowed directories and document it.
