# agent-configs

My configs for LLM code editors, one folder per editor.

| Folder | For |
|---|---|
| [`grok-build-cursor/`](grok-build-cursor) | Grok Build and Cursor |

## Grok Build / Cursor

Rules are in `grok-build-cursor/rules/`.

Some fit every project as they are. In the rest, anything that depends on the project is a `{{PLACEHOLDER}}`. Fill it in after copying the rule into a project, not here.

| Rule | What | To fill in |
|---|---|---|
| `chat-title.mdc` | Renames each chat to two or three key words | Nothing |
| `paid-calls.mdc` | Asks before anything that spends money or quota | Nothing |
| `pull-requests.mdc` | Pull request source, base and ready-for-review defaults | Branches |
| `branch-naming.mdc` | Branch prefixes instead of `cursor/` | Branches |
| `worktree.mdc` | New worktree for every chat that changes the repo | Branches, folders |
| `task-manager.mdc` | Finds a matching task (Trello, Jira, Linear, …) before work starts | Tool, its MCP tools, status names |
| `testing.mdc` | A behavior change needs a test that has been run | Test files and commands |
| `local-login.mdc` | Signs in to the local dev app | Login, auth provider |

### Use

1. Copy the rules you want from `grok-build-cursor/rules/` into the project's `.cursor/rules/`.
2. Replace the placeholders. This lists the ones that are left:

   ```bash
   grep -rnE '\{\{[A-Z0-9_]+\}\}' .cursor/rules
   ```

3. Delete lines that don't apply to the project.

### Shared placeholders

| Placeholder | Meaning | Example |
|---|---|---|
| `{{BASE_BRANCH}}` | Branch that work starts from and merges into | `dev` |
| `{{PRODUCTION_BRANCH}}` | Default or release branch | `main` |
| `{{WORKTREES_DIR}}` | Folder for all worktrees, as an absolute path or starting with `$HOME` | `$HOME/Projects/my-app/worktrees` |
| `{{REPO_DIR}}` | Main clone | `$HOME/Projects/my-app/repo` |
| `{{TASK_MANAGER}}` | Task manager's name | `Linear` |

### Notes

- `local-login.mdc` holds a password and a TOTP secret once filled in. Gitignore the filled-in copy, and never commit it here.
- `worktree.mdc` runs a git hook named `link-cursor-rules`, which is not in this repo. Without that hook, delete that step.
- The rules refer to each other: `worktree`, `branch-naming`, `task-manager` and `pull-requests` work as a set, and `testing` points to `paid-calls`.
