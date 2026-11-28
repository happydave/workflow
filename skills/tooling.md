---
name: tooling
description: Tool-selection policy and credential handling for external tools
---
# Tooling Guidelines

## Purpose
These guidelines govern how external tools — CLIs, MCP servers, editor extensions — are chosen and used during workflow execution. They exist because the same operation is usually reachable several ways (a purpose-built CLI, a raw API call, a hand-rolled script), and picking inconsistently produces work that cannot be reproduced or reviewed.

This document is **normative**: it defines policy. Tool-specific reference material — flags, endpoints, auth setup, known gaps — lives in `knowledge/tools/` and is non-normative.

## Core Principles
- Prefer a purpose-built tool over a hand-rolled equivalent. A wrapper that already handles auth, pagination, and error reporting is more reliable than a fresh script.
- Prefer the framework's own tooling over reimplementing a check (see the `internal` section of `AGENTS.md`).
- Verify a tool works before depending on it. Report what failed rather than silently routing around it.
- Never widen a tool's blast radius beyond what the task requires.

## Authoritative Tools
When more than one path exists, use the tool named here. Deviations must be justified in the plan.

| Domain | Tool | Notes |
| :--- | :--- | :--- |
| Markdown duplicate detection | [`internal/dupcheck.py`](../internal/dupcheck.py) | Per `skills/markdown.md`; do not reimplement the heuristic. |
| Observability evidence | See `skills/evidence.md` | Defines which source proves what. |

Raw `curl` against an API that has a supported CLI is a deviation, not a shortcut. It bypasses auth handling and produces commands that only work in the session that wrote them.

## Credential Handling
Credentials are never content to be read, quoted, or summarized.

- **Do not read secrets into context.** Never `cat` a credential file, echo a token, or include one in a document, log, or commit. This includes `~/.netrc`, keyring exports, `.env` files, and CI variables.
- **Using a credential via a tool that reads it itself is correct.** A CLI reading its own keyring or config entry is fine; extracting the token to pass along by hand is not.
- **Pipe, never print.** When a secret must move between tools, stream it (`... | tool --stdin`) so it never lands in output, shell history, or a transcript.
- **Inspect structure, not values.** Checking that a credential entry exists is legitimate; reading its value to confirm is not.
- **Re-authentication is a human step.** When auth fails, report the failure and the command that fixes it. Do not attempt to mint, refresh, or reconstruct credentials.

## Verifying Tool Availability
Before a procedure depends on a tool, confirm it is present and authenticated. A tool that is installed but unauthenticated fails in ways that read like bugs in the work.

1. Confirm the tool exists on `PATH`.
2. Confirm auth succeeds against the specific host or project in scope.
3. Exercise one read-only call representative of the intended use.

Record the outcome. If verification fails, that is a finding to report — not a reason to substitute an unverified alternative.

## Destructive Operations
Tools that expose write and delete operations alongside reads require deliberate narrowing.

- Read-only operations may be performed as needed.
- Write operations (comment, approve, merge, push, tag) require the request to be explicit in the user's current instruction. The one exception is a push inside a push lane, per the push directive in `AGENTS.md`.
- Delete and revoke operations require confirmation before execution, regardless of prior authorization in the session.
- An MCP server or CLI that exposes destructive subcommands should be constrained by permission rules rather than by intention alone.

## Matching Processes by Command Line
A process is stopped only by the PID, or other handle, recorded when it was started. A command-line pattern, a process name, a port or a parent never chooses what to stop: `pkill -f` and `pgrep -f` match against every process's full command line, the invoking shell's included, so `pkill -f 'go test'` run through a shell that carries it kills that shell, and `pgrep -f` reports a match when nothing else is running. Bracketing one character — `pkill -f '[g]o test'` — guards only the pattern's own spelling: an unbracketed copy of the text anywhere else in the command still matches the shell that carries it, whether in a heredoc, a script body, another argument, or a wrapper shell holding the whole command. A name, under `pgrep -x`, `pidof` or `killall`, and a port, under `fuser -k` or `lsof -t`, also reach other sessions' processes under the same user, and the parent of a match can be the session itself. A handle the session recorded when it started the thing — a container or cluster name it chose, a unit it started, a harness task id — is stopped the same way, through the tool that owns it.

- **Record at launch** — save `$!` after starting the process, with its command line from `ps -o args= -p $!`, to a file whenever a later tool call will stop it. For a process tree, run `set -m` and start the tree as one command, a pipeline wrapped in `sh -c`: with job control on, that background job leads its own process group, `$!` is the group, and `kill -- -$!` stops the tree.
- **Check, then signal** — before signalling, read the recorded PID's command line with `ps -o args= -p <pid>` and signal only when it matches the recorded one, since an exited process's PID is reused; for a group, `pgrep -a -g <pgid>` lists its members, which still run after the leader exits. Then poll `kill -0` (`kill -0 -- -<pgid>` for a group) with a time limit and send `kill -9` when the limit passes: `kill -0` still answers straight after a signal, and `wait` reaps only a child of the same shell and blocks while the process ignores the signal. A mismatch, or a PID that is gone, is the case below.
- **No PID recorded** — a process another session left, one started without saving `$!`, or a recorded PID that fails the check: list the candidates read-only, `ps -eo pid,user,etime,args` or `pgrep -af` with the bracket, each in its own tool call, and signal none of them. Ask the owner which to stop, giving each candidate's PID and command line and the one you recommend, and leave them running until the owner answers.

Source: WIs 1141, 1202, 1628, 1852, 1947, 1968, 2036, 2165.

## Recording Tool Knowledge
Tool findings decay. When work turns up something non-obvious about a tool — a missing flag, a surprising default, an auth quirk — record it:

- **Reference detail** → add or update `knowledge/tools/<tool>.md`.
- **Policy change** (a different tool becomes authoritative, a new credential rule) → update this file and the Authoritative Tools table.

Adding a new tool dependency to a project means adding its reference doc in the same change.

## Explicit AI Freedom
The AI has full discretion over:
- Which specific subcommands or flags accomplish a given operation, provided the authoritative tool is used
- Output formatting choices (`--output json`, `jq` filters, field selection)
- Whether to verify tool availability inline or as a separate preliminary step
- How to structure a `knowledge/tools/<tool>.md` document, provided it is reference material rather than policy

## Usage
Reference this file in plan documents whenever implementation or investigation depends on an external tool. Follow these rules automatically unless a plan explicitly overrides them.
