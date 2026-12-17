# Shared agent instructions

- Codex and Claude Code use the same `AGENTS.md`. If Claude-specific guidance is needed, import `@AGENTS.md` in `CLAUDE.md` and keep only the additions there.
- Read the project instructions and relevant sources before editing. Check ambiguous names and identifiers. Keep decisions and reasons in one canonical place. Respect existing ownership and assign one writer per file.
- Stay within the requested scope. Obtain authorization for external writes and destructive actions. Keep secrets and personal data out of the repository. Obtain explicit authorization for the client, purpose and scope before reading or using client data, including copies. Read-only work must leave the project unchanged.
- Verify changes and report the result, tests and remaining limitations.
- Keep temporary files under `trash/`. Create new worktrees under the main checkout's ignored `trash/worktrees/<name>` directory. Check `git worktree list --porcelain`, the resolved path and `git check-ignore -v`. Stop and report any blocker. Protect active applications and do not change `.gitignore` as a workaround. Use a different location or move or remove an existing worktree only on explicit request.
