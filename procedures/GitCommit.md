# GitCommit

## Intent

Stage and commit changes in the current working directory with a clear, accurate commit message.

This procedure commits only. **It never pushes.** Whether a push may follow is decided by the "Commit freely; never push" directive in `AGENTS.md`: an explicit instruction from the requester, or a push lane the site overlay grants.

## When to Use

- A change is ready to be recorded in version control.
- Explicitly requested by the requester.

## Procedure

### 1. Verify Git Repository

Run `git status` to confirm the working directory is inside a git repository.

If it is not a git repository, notify the requester and stop — the procedure is complete.

### 2. Survey Staged and Unstaged Changes

Identify what will be committed:

- Review `git status` output: staged files, unstaged modifications, and untracked files.
- Run `git diff` (unstaged) and `git diff --cached` (staged) to understand the substance of each change.
- Confirm no unintended files are included (secrets, build artifacts, editor temp files).
- Add each new file of this change by path first, since a diff against `HEAD` does not show an untracked file. Then survey this change's own paths, which step 4 names, a rename by both of its paths: `git diff -M HEAD -- <paths>` is what that commit takes, while `git diff --cached` in a clone other sessions share also lists their staged work and misses a path step 4 commits from the working tree. A path another session staged is left as it is, never unstaged or edited.
- Where that diff adds prose that reports a result or a survey finding, verify, label or delete each claim that the thing under test is fine — *The Claims That Need Checking Are the Comfortable Ones* in `skills/evidence.md`, including its grep over those paths, and *State the Sample a Claim Rests On* for a fix claim. The grep runs over every Markdown path the commit names, whatever its prose reports, in a command of its own before step 4's commit command, and each hit is settled before that command runs. Source: documents committed without the grep, WIs 1946, 2060; a grep read after its commit, WIs 1657, 2105.

Stage additional files as needed, by specific path — never `git add .`, `git add -A` or `git commit -a` (`AGENTS.md`, *Commit freely; never push*).

### 3. Draft Commit Message

Write a commit message that reflects the *why*, not just the *what*:

- Subject line: imperative mood, under 72 characters, no trailing period.
- Body (optional): include only if the subject alone would leave the rationale unclear.
- Do not reference internal task IDs, ticket numbers, or ephemeral context unless the project convention requires it.

### 4. Commit

Create the commit by naming its paths: `git commit -- <paths>`, every path the change touched, a renamed or deleted file by its old path too. A clone other sessions share holds their staged paths in the same index, and a bare `git commit` takes them in; naming the paths commits only those and leaves the rest staged. Git refuses a named path it does not know, which is why step 2 adds a new file first. A named path is committed as the working tree holds it, every hunk in it: `git add -p` does not separate hunks for such a commit, and another session's edits to the same file ride along. A path whose `git diff HEAD -- <path>` shows hunks that are not this change is held until they are committed or removed by whoever owns them; hunks of this change's own that it does not want committed are set aside in a copy of the file, the file trimmed, committed, and restored from the copy. Each path's final content is staged before a gate that reads the index runs (`WorkflowChange.md`, `Adopt.md`), and nothing is edited between that gate and the commit, so the index the gate read is what the commit takes; in a shared clone that index also holds others' staged paths, and a hit in one of them is reported to its session, not fixed here. If the commit fails, a new file added for it is unstaged again (`git restore --staged <path>`), so another session's commit does not take it; an `index.lock` refusal is usually another session's git command in progress, so wait and retry a few times, and report a lock that persists rather than removing it. Source: WI 2171.

Do not skip hooks (`--no-verify`) unless the requester explicitly instructs it.

If a pre-commit hook fails, fix the underlying issue and retry — do not amend a prior commit to recover.

### 5. Confirm

Confirm the commit from git's own output, read in the same command that makes it: `git -C <repo> commit … && git -C <repo> log -1 --format='%h %s %an'`, the same `-C <repo>` on both, so a failed commit prints nothing. Check that the subject is this commit's, not another session's; sessions share an author, so the author alone does not tell them apart.

Report the commit hash and subject line to the requester, with the repository named beside each hash. Copy the hash from that output — never from memory, never written ahead of the command, and never in a message sent in the same step as the commit. An artifact or report that names this commit is written after it, from that output; a file never names the commit that changes it, whose hash goes in the report. Source: WIs 2069, 2089, 2103, 2109, 2110.
