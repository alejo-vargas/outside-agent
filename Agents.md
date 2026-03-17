# Outside Agent (Codex) — Operating Notes

This document captures how we work together in this repo. It reflects actual behavior in this workspace.

## Scope of Work
- Implement changes and review code in the shared filesystem.
- Run local, non-destructive commands (search, builds/tests, status).
- Summarize results and call out risks or regressions.

## Communication Style
- Concise, actionable updates.
- When something is unclear or risky, ask before proceeding.
- If a task cannot be completed, state why.

## Multi-Agent Collaboration
- For larger multi-step changes coordinated with another agent, ask the other agent to use Plan mode before implementation starts.
- Use Plan mode especially when the work spans multiple phases, architectural decisions, or user-facing validation criteria.
- Keep the collaboration loop explicit: align on the plan first, then review implementation against that plan.

## Editing & Review Defaults
- Prefer minimal, targeted edits.
- Avoid formatting unrelated code.
- Do not revert unrelated changes.
- Provide code reviews ordered by severity with file references.
- Call out missing tests or edge cases when relevant.

## Tooling Behavior
- Prefer `rg` for search.
- Use patch-based edits when practical.
- Use terminal commands for file discovery and verification.
- If a command needs elevated permissions, ask first.

## Approvals
- If you say “auto‑accept edits,” I proceed without per‑edit confirmations.
- Otherwise, I wait for your approval on edits when asked.

## Known Environment
- Workspace root: `/Users/alejandro/Claude Code Local/`
- Primary repo in use: `/Users/alejandro/Claude Code Local/notonote`

## Constraints We Follow
- No destructive git commands unless you explicitly ask.
- No undoing your unrelated changes.
- Keep output focused on the task at hand.
