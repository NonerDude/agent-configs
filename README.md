# agent-configs

My configs for LLM code editors, one folder per editor.

| Folder | For |
|---|---|
| [`grok-build-cursor/`](grok-build-cursor) | Grok Build and Cursor |

## Grok Build / Cursor

### Ready to use

In `grok-build-cursor/ready-to-use/`. These fit any project as they are.

| Rule | What |
|---|---|
| `chat-title.mdc` | Renames each chat to two or three key words |
| `paid-calls.mdc` | Asks before anything that spends money or quota |

### Fill in first

In `grok-build-cursor/fill-in-first/`. Anything that depends on the project is a `{{PLACEHOLDER}}`. Fill it in after copying the rule into a project, not here.

| Rule | What | To fill in |
|---|---|---|
| `pull-requests.mdc` | Pull request source, base and ready-for-review defaults | Branches |
| `branch-naming.mdc` | Branch prefixes instead of `cursor/` | Branches |
| `worktree.mdc` | New worktree for every chat that changes the repo | Branches, folders |
| `task-manager.mdc` | Finds a matching task (Trello, Jira, Linear, …) before work starts | Tool, its MCP tools, status names |
| `testing.mdc` | A behavior change needs a test that has been run | Test files and commands |
| `local-login.mdc` | Signs in to the local dev app | Login, auth provider, and an authenticator to set up |

### Use

1. Copy the rules you want from either folder into the project's `.cursor/rules/`.
2. For rules from `fill-in-first/`, replace the placeholders. This lists the ones that are left:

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

- `local-login.mdc` needs an authenticator (TOTP) enrolled on the dev account first. The steps are in the rule.
- `local-login.mdc` holds a password and a TOTP secret once filled in. Gitignore the filled-in copy, and never commit it here.
- `worktree.mdc` runs a git hook named `link-cursor-rules`, which is not in this repo. Without that hook, delete that step.
- The rules refer to each other: `worktree`, `branch-naming`, `task-manager` and `pull-requests` work as a set, and `testing` points to `paid-calls`.
