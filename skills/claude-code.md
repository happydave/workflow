---
name: claude-code
description: Use when delegating to the Claude Code CLI, or when a session's shell command runs a long job, waits on a condition, polls, or names files by a glob
---
# Claude Code CLI Guidelines

## Purpose
This guideline provides the technical reference and best practices for interacting with the Claude Code CLI (`claude`). It ensures consistent, efficient, and safe use of the CLI for task delegation and automated operations.

## Core Commands

### Interactive Session (Default)
```bash
claude
```
Starts an interactive agentic session. Use this for complex, multi-step tasks where human oversight is preferred.

### Non-Interactive (One-shot)
```bash
claude "your prompt" --print
```
Executes the prompt and prints the result to stdout before exiting. Ideal for automated checks or quick queries.

### Continuing a Session
```bash
claude -c "follow-up instruction" --print
```
Resumes the most recent conversation in the current directory.

## Key Options

| Option | Description | Recommended Usage |
|---|---|---|
| `--print` | Non-interactive output. | Always use when calling from scripts or other agents. |
| `--model <model>` | Specify the model (e.g., `sonnet`, `opus`). | Use `sonnet` (default) for speed/coding, `opus` for complex reasoning. |
| `--effort <level>` | `low`, `medium`, `high`, `xhigh`, `max`. | `medium` for standard tasks, `high` for complex refactoring. |
| `--permission-mode <mode>` | `acceptEdits`, `auto`, `bypassPermissions`, `default`, `dontAsk`, `plan`. | `acceptEdits` is usually the best balance for automation. |
| `--json-schema <schema>` | Validate output against a JSON schema. | Use when structured data is required for downstream tools. |
| `--ide` | Connect to an active IDE instance. | Use when working within VS Code to sync state. |

## Usage Patterns

### Concurrency & Isolation
By default, Claude Code resumes the "most recent" session in a directory. To prevent race conditions and ensure traceability:
- **Mandatory Session ID**: Use `--session-id <UUID>` (MUST be the VS Code session ID) for all operations unless explicitly instructed otherwise or when the ID is unavailable.
- **Stateless Execution**: Use `--no-session-persistence` ONLY for ephemeral, one-off tasks that specifically must not be recorded in session history.
- **Forking**: Use `--fork-session` when resuming an existing task but you want to preserve the original state as a checkpoint.

### Task Delegation
When a task is too complex or requires a specialized agent, delegate it to Claude Code:
```bash
claude "Implement the logic for X in file Y, following skills/go.md" --print
```

### Automated Code Review
```bash
git diff | claude "Review these changes for security issues and performance bottlenecks." --print
```

### Contextual Awareness
Claude Code automatically discovers `CLAUDE.md` and `.claude/settings.json`. Ensure these files exist in the project root to provide persistent context.

## Waiting and Paths Inside a Session

A command's exit status is read as success or failure, so "not yet" is not a failure.

- **Wait on a condition, never `sleep N; check`.** The session refuses a bare sleep before a check.
  - A main session starts the long command with `run_in_background: true` (its `timeout`: below), re-invoked at exit.
  - A subagent's background jobs end when it returns, so it starts the job in the background and then waits in the
    foreground: one until-loop with a deadline, run with the Bash tool's `timeout` parameter above the loop's (at most
    600000 ms), repeated for a longer wait:
    `if timeout 590 bash -c 'until test -f /abs/out/done; do sleep 10; done'; then echo met; cat /abs/out/done; else echo not-yet; fi`.
    Size the sleep to the job — about a tenth of its expected length.
- **A background command is stopped at its `timeout`,** with every job it started unless that job was started with
  `setsid` as below: 30 minutes by default, 2 hours at most (`1800000` and `7200000` ms; the Bash tool's own description
  is the authority where they differ). Give a background command a `timeout` of twice the job's expected run. A job
  expected to run over an hour, or that must outlive the session or subagent starting it, runs detached on its host from
  a foreground call that returns at once:
  `setsid -f sh -c 'ps -o pid=,args= -p $$ > <pidfile>; <cmd>; echo $? > <done>.tmp; mv <done>.tmp <done>' > <log> 2>&1 < /dev/null`.
  `<pidfile>` holds the job's PID and command line once non-empty (`skills/tooling.md`, *Record at launch*); the job
  leads its own session, so `kill -- -<pid>` stops its tree, after *Check, then signal* there; `<done>` holds its exit
  status. Wait with the until-loop above on `test -f <done> || ! kill -0 -- -<pid>`, repeated until `met` — a main
  session in the background, the loop's deadline and the `timeout` both under 2 hours, a subagent in the foreground —
  and report a job gone without `<done>` as failed. On another host, put the launch line in a script there, start it
  with `ssh -f <host> 'sh <script>'`, and check through `ssh`. A heavy job on a shared host goes through the ops persona.
- **A polling script exits 0 when its time is up without the condition met,** and prints `met` or `not-yet` as the first
  word of its output, then what it saw. Exit non-zero only for an error, so a run of waits does not read as failures.
- **Name one file by its absolute path.** Resolve a glob first, from the root of the repository the file belongs
  in (`ls -d /abs/repo/docs/pending/2260-*`); one match is used as a literal path, and none or several is reported,
  not guessed. A `cd` into a glob cannot be checked against the permission rules and is refused. Read a known file
  with the Read tool.
- **`grep` exits 1 when nothing matches, `grep -c` included.** In a status pipeline whose no-match is an answer, end
  the command with `|| true`.

Source: tickets WIs 2275, 1622, 2343, 2839.

## Safety & Permissions
- Avoid `--dangerously-skip-permissions` unless in a strictly controlled sandbox environment.
- Prefer `acceptEdits` mode to allow Claude to make changes while still requiring a final "Enter" or "Y" if run interactively, or providing a clear audit trail.
- Be mindful of token costs when using `high` or `max` effort levels.
