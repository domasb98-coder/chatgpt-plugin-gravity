---
name: codex-cli
description: Run OpenAI Codex CLI (`codex`) from the shell to delegate coding tasks, perform non-interactive code reviews, analyze repositories, or get a second opinion from OpenAI models. Use when the user asks to run Codex, ask ChatGPT/Codex to review code, or delegate a task to Codex CLI.
---

# OpenAI Codex CLI

Use this skill to invoke OpenAI's Codex CLI (`@openai/codex`) cleanly and safely from the terminal.

## 1. Preflight Check

Before running Codex, verify that the CLI is installed:

```powershell
Get-Command codex -ErrorAction SilentlyContinue
```

If `codex` is not installed:
- Ask the user if they want to install it globally via `npm install -g @openai/codex`, or run one-off commands with `npx -y @openai/codex`.
- Verify authentication:
  - Users can sign in with their ChatGPT account (`codex login`) or set `OPENAI_API_KEY` in the environment.
  - Note: `codex login` opens an interactive browser flow; ask the user to run `codex login` in their terminal if they are not authenticated yet.

## 2. Non-Interactive Execution (`codex exec`)

Always use `codex exec` (non-interactive mode) when invoking Codex from an automated shell session so it exits cleanly instead of launching a full-screen TUI.

On Windows PowerShell, pass multiline prompts via **stdin** (`-`) so CMD argument parsing does not break on quotes or newlines.

### Read-Only Analysis or Code Review (Default)

Use `-s read-only --approvals-reviewer auto-review` whenever Codex only needs to inspect code, explain behavior, or review changes:

```powershell
$prompt = @'
Review the current git diff for bugs, edge cases, and regressions.
'@
$prompt | codex exec -s read-only --approvals-reviewer auto-review --effort medium -C "<workspace-path>" -
```

### Making Code Edits

Use `--approve-for-me` (which uses `workspace-write` sandbox with automatic approval review) only when the user explicitly wants Codex to modify files in the workspace:

```powershell
$prompt = @'
<clear task description>
'@
$prompt | codex exec --approve-for-me --effort medium -C "<workspace-path>" -
```

### Useful Flags

- `-C <dir>`: Set the working directory for Codex.
- `-s <mode>`: Sandbox policy (`read-only`, `workspace-write`, `danger-full-access`). Default to `read-only` unless edits are requested.
- `--approve-for-me`: Route approval requests through automatic review using the `workspace-write` sandbox.
- `--approvals-reviewer auto-review`: Enable automatic review for non-interactive `exec` turns (without this, `exec` immediately rejects approval prompts).
- `--effort <level>`: Reasoning effort (`low`, `medium`, `high`).
- `-m <model>`: Override the default model if the user requests a specific OpenAI model.
- `-o <file>`: Write the final assistant message to a file (helpful for long reviews or structured output).
- `--skip-git-repo-check`: Include if running outside a git repository.

## 3. Guardrails

- Never use `--dangerously-bypass-approvals-and-sandbox` or `-s danger-full-access` unless the user explicitly asks for it.
- Never print or echo `OPENAI_API_KEY` or auth tokens in shell output.
- After Codex finishes making edits (`workspace-write`), inspect `git status` / `git diff` and summarize the changes for the user.
