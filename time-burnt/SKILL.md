---
name: time-burnt
description: Review the last ten weekdays of repo work using GitHub, Linear and coding chats. Show daily tasks, estimated hours by type and practical feedback.
---

# Time burnt

## Find activity

- Use the repositories the user explicitly selects for this report. If none are specified, list candidate repos by owner/name from local worktrees, remotes and recent activity. Ask which to include, allow multiple selections or another repo, and wait for the answer before counting. Group worktrees and corresponding forks under the same project.
- Use the ten most recent Monday–Friday dates in the user’s time zone (local default). Start at 00:00 on the earliest selected date. Include today through invocation when it is a weekday. On weekends, end with the most recent Friday in full.
- Match Git emails and signed-in accounts. Read the user's dated actions through available tools, CLIs or exports.
  - Check Git and GitHub for commits across branches, issues, PRs, reviews and releases.
  - Check Linear edits, comments and status changes on repo-linked tickets, whoever owns them.
- Match chats by worktree, issue or PR. Include older threads with recent turns. Check each available agent.
  - Codex uses `sessions/` and `archived_sessions/` under `CODEX_HOME` (default `~/.codex`).
  - Claude Code uses `projects/` under `CLAUDE_CONFIG_DIR` (default `~/.claude`).
  - OpenCode has `opencode session list` and `opencode session export ID` (formerly `opencode export ID`).
  - Cursor has project chat history, `~/.cursor/projects/<project>/agent-transcripts/` when present, and Markdown exports.

## Estimate hours

- Prefer logged time where available. For other work, merge duplicate records and sort the user’s dated actions across sources and repos. Estimate 15 minutes before and after each action, including isolated actions. Assign overlapping minutes to the nearest action, splitting at the midpoint when tasks change. Give logged intervals precedence. Exclude known idle periods and unattended runs.
- Clip spans to the window and split at local midnight. Sum only portions on the ten selected weekdays. Count overlaps once. Leave uncertain types unclassified.
- **Feature implementation** adds behavior. **Bug fixes** restore it. **Chore work** covers upkeep. **Deployment** covers hands-on releases and rollbacks.
- **Code review** covers reviewing or amending someone else's change on a branch the user hadn't helped implement. Check branch-specific commits and chats, even before the window. Follow-up on the user's own work keeps its original type.

## Report

- List the selected repositories, window and time zone in one line.
- **Daily work** uses `Date | What you did`. Write exactly one row per selected weekday in chronological order. Combine work across all selected repos in that row. Describe each task in a short phrase with its linked issue number when known. Include unticketed work by description and qualify ambiguous issue numbers with the repo name. Escape literal pipes (\|). Mark empty dates “No activity found”.
- The **Hours by work type** table lists all five types. Use values like `1h 20m`, “Unknown” for untimed work and “0h seen” where sources show no activity. Lead with total estimated working time. In one line, give the estimate rule and flag missing sources, partial totals or unclassified time.
- End with up to three short bullets. Cite the largest cost and what drove it. Name a habit worth changing and one concrete step. Say when the cause is unclear or no problem is evident. Use plain English throughout.
