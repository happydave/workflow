# Dispatch

## Intent
Package all necessary context, instructions, and guidance into a single, comprehensive briefing for a specific workflow task. This ensures that the downstream session (VS Code Chat, Claude Code CLI, etc.) has exactly what it needs to succeed with minimal context window waste.

Dispatching is the bridge between **orchestration** (tracking what needs to be done) and **execution** (actually doing the work).

A governing principle: **obligations live in the artifact the executor executes from, not in a procedure it may not re-read.** Anything the executor must do or know at a boundary — who to report completion to, what decision authority it holds — goes in the brief itself.

## When to Dispatch
- Before starting a new non-trivial task (Plan, Code, Test, etc.).
- When handing off work from an orchestrator to a specialized model/agent.
- When starting a new session to ensure continuity without manual context re-attachment.

## Briefing Storage & Naming
Briefings are persisted in the work item's folder to provide a durable audit trail of what instructions were given.

- **Path**: `docs/pending/<id>-<desc>/briefs/<procedure>-brief.md`
- **Example**: `docs/pending/42-fix-auth-bug/briefs/plan-brief.md`

## Procedure

### 1. Identify Target Task & Environment
Determine exactly which procedure is being dispatched (e.g., `Plan.md`, `Code.md`) and where it will be executed (e.g., `Claude CLI`, `VS Code Chat`).

### 2. Assemble Context
The Dispatcher SHALL determine the minimum necessary files required for the task. This typically includes:
- The authoritative **Procedure** (`procedures/Plan.md`, etc.).
- The **Work Item** (`workitem.md`).
- The **Project** or **Design** (if applicable): a project's `project.md` together with every `decisions-standing` file it has.
- Relevant **Code** or **Config** files (provide full absolute paths).
- Any **Guidelines** (`skills/go.md`, etc.) that apply to the task.

### 3. Construct the Prompt
Generate a comprehensive, single-block prompt in Markdown format. The prompt must:
- State the **Primary Objective**.
- List all **Reference Material** by providing full absolute file paths.
- Explicitly mention the **Expected Outcome** (e.g., "Create plan.md in the current directory").
- Include any specific constraints or logic determined by the Dispatcher.

### 4. Persist the Briefing
Create the `briefs/` directory if it does not exist and write the prompt to the correctly named file. 

### 5. Transition
Once the briefing is persisted, the orchestrator should trigger the execution using the content of that briefing as the initial input.

As a standing rule, the dispatcher subscribes to the executor's idle notices — stalls happen at turn boundaries, where polling misses them. In a multi-session arc (`MultiSession.md`), the shepherd verifies the completion hand-off happened rather than being its destination.

## Required Content in the Briefing Artifact
- **Target Procedure**: The name of the procedure being executed.
- **Timestamp**: When the briefing was generated.
- **The Prompt**: The full text to be passed to the execution agent.
- **File List**: A clear list of files the execution agent is expected to read, with absolute paths.
- **Report completion to**: the named session or party the executor reports to when the work reaches its gate. Mandatory — a completion reported to the wrong party leaves the dispatcher acting on stale state.
- **Decision authority**: which foreseeable choices are pre-authorized, which trigger a consult (and with whom), and which hold for the owner, plus the guardrail-routing rule. Semantics are defined in `MultiSession.md`.
- **Where each stated fact was verified**: when the brief states a fact that the objective or a step rests on, about a named artifact or a relation between named artifacts — this map retargets onto that body, this tool takes that flag, this folder holds that launcher, this host runs that model — it names, beside the statement or in one list, where the dispatcher verified it before dispatch: the file opened, or the command run and what it showed, checked by the clause of `Plan.md`'s open-and-verify that matches its kind. A path in the File List needs no note of its own: the dispatcher lists a path unmarked only when it has seen it exist, and marks any other unverified. The dispatcher opens or runs what it can reach without changing a host's state or starting a workload the ops persona governs, before writing the brief. A work item, a note or memory that states the fact is where the fact came from, not where it was verified: the artifact itself is opened or the command run. A fact the dispatcher cannot reach that way is marked unverified, and the brief tells the executor to check it before building on it. A fact or relation the executor is to create is an instruction, not a stated fact, and needs neither. A stated fact found false is a void premise when the objective rests on it, its re-scope a consult and never pre-authorized (`MultiSession.md`); when only a step rests on it, a consult unless the brief's Decision authority pre-authorizes that correction. Either way the brief's text stays as written, and the executor names the claim withdrawn, with its correction, in its report; the brief states this handling. Source: WIs 2835, 2839, 2850.
- **Scripts the executor writes**: a brief whose work has the executor write a script or other fixture file — a wrapper, a stand-in, a `Makefile` — tells it to write each such file (not a file one of its scripts creates when run) with its file-writing tool, never as a shell heredoc, or, where it has no such tool, with a single quoted heredoc per file (`<<'EOF_SETUP'`) whose delimiter appears nowhere in the file, which may then hold a script's own heredocs. Apart from writing those files, a script or a command it runs may use heredocs, never one inside another, quoted or not: an unquoted outer heredoc expands the inner one's text as it writes, a shared delimiter ends the outer one early, and the tail runs with its variables unset. Source: WIs 2326, 2815, 2857.
- **How gated files arrive**: when the work fetches files from behind a purchase, name-your-price or other store or licence gate, the brief names the folder they arrive in and how: the owner downloads them there, or the executor scripts a route the store documents for download, such as its own API or command-line tool, named in the brief with the credential entry it reads, never its value. The purchase or claim itself, and the store page, are the owner's. Until the files are in the folder the executor holds, and reports the folder and the files it awaits to the party named in Report completion to; a scripted route refused by a safeguard or by the store holds the same way, for the owner's download, and is not rerouted to another executor. Source: WIs 2794, 2827.
