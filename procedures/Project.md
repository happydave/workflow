# Project

## Intent

Define a high-level goal or initiative that requires multiple work items to achieve. A project provides the context, vision, and architectural direction that individual work items must align with. It serves as an orchestration layer rather than a place for code changes.

## When to Create a Project

- A goal is too large or complex for a single work item
- An initiative involves changes across multiple repositories
- A "discovery" phase reveals a significant new feature area that needs structured decomposition
- Any time high-level design and architectural oversight are needed before breaking down work

Projects are "never finished" in the traditional sense; they exist as long as the initiative is active. A record is archived on the terms under **Status Tracking**.

## Document Storage & Naming

Projects are documented in a central location (e.g., a `tickets` repository), not within individual code repositories. Each project has a folder at `docs/projects/<slug>/` which holds the project record and prose artifacts:

- `decisions.md`: The decision log of the open period, since the last phase or milestone close; `decisions-history.md` holds the closed periods' entries (Optional Content, **Decisions**).
- `history.md`: Done work — completed backlog rows, and the prose of closed lines and milestones (`Complete.md`, step 3).
- `decisions-standing.md` and its numbered successors: The Standing decisions list, once it has moved out of `project.md` (Optional Content, **Decisions**).
- `design.md`: The architectural design for the project (see `Design.md`).
- `roadmap.md`: The project's lines — its designs, done, active and still to come — and what each needs before it starts (see `Roadmap.md`).
- `phases/`: One flat file per phase this project owns (see `Phase.md`).
- `runbooks/`: One file per operational procedure the project repeats — deploy to an environment,
  live test, rollback (see `Runbook.md`).

A project whose output must never leave the host it is made on — derived from material licensed for
local use but not redistribution, say — takes the slug prefix `sandbox-` on the owner's decision, and
so do its repositories, so the constraint shows in every path, link and commit message a session
meets before it acts. *Sandbox* means contained, not throwaway: such a project can be long-lived and
serious. It carries the **Distribution** line under Required Content. The prefix and the line are
added or dropped together, by a dated decision in the record, and dropping or narrowing them waits on
a check of each repository's history for the material that would newly leave; a check that finds
some holds the change until the owner chooses the remedy. A project that plainly qualifies but that the owner
has not marked is raised with the owner before its folder is created.

## Required Content

Every project record must include:

- **Title** — a concise name for the project.
- **Status** — `active`, `inactive`, or `archived`. Starts as `active`. The field holds the word
  alone; an archived record carries the dated reason described under Status Tracking.
- **Purpose** — the high-level "why" and "what" of the project.
- **Scope** — the boundaries of the project, including which repositories or systems are involved.
- **Distribution** — on a `sandbox-` project only: `internal-only`, on the line directly below
  Status, naming the host, what the constraint derives from, and what it covers — by default all the
  project's output: its repositories, artifacts, and data derived from the licensed material.
  Covered output never leaves that host: it is not pushed, published or uploaded, nor copied or
  served to another host, the site's own included; a copy or a loopback view on the same host is not
  a departure. A narrower
  scope — tool code without derived data, say — is the owner's decision to change the line, which an
  instruction to act is not, and is recorded as a dated entry superseding any decision it
  contradicts, with the record's other statements of the scope brought into line. The line narrows
  `AGENTS.md`'s push directive and grants nothing: no push lane covers a `sandbox-` repository, and
  an instruction that would move covered output off the host is answered by quoting the line. The
  record and the project's work items live in the tickets repo, which is pushed, so they carry
  planning and never covered output.

## Optional Content

- **Roadmap** — the project's lines in `roadmap.md` (see `Roadmap.md`), linked beside the designs; kept when the project has more than one design or names work before designing it.
- **Backlog** — an index of the project's open work items: one row each, holding the ID with its link, the title, what it depends on, and a status of one word with its date. The narrative of a row — findings, measurements, commits — lives in the work item's own artifacts and in any decision entry it produced, where a reader of the row follows the link. A completed row moves to `history.md` (`Complete.md`, step 3).
- **Phases** — the phases this project owns that are not yet closed, each a record under `phases/` (see `Phase.md`), with their declared status; a closed phase's row moves to `history.md` at its close. Membership is derived from the work items' own `phase` fields, never listed here as authority.
- **Runbooks** — the operations this project repeats, each a record under `runbooks/` (see
  `Runbook.md`), with its **Last executed** date. Work items that verify live run these rather than
  re-deriving the procedure.
- **Decisions** — dated, append-only decision entries in `decisions.md`, following the Decision
  Records convention in `Design.md`: supersede by appending a new dated entry that names what it
  replaces and why — never by rewriting the stamped original. A new entry always goes in
  `decisions.md` and names the work item it came from, if any; one that supersedes an entry already
  moved names it by date and file. At each phase or milestone close the closed period's entries move
  whole, in order, to the end of the newest `decisions-history` file (`Phase.md`, Close); between
  closes, any project moves its oldest entries the same way when `decisions.md` would outgrow one
  read.
  The project keeps a **Standing decisions** list: one line per decision still in force, stating it
  with its date and linking to the file that holds its entry. A new decision adds its line, and a
  superseding entry replaces the line of the decision it supersedes, restating whatever part of the
  earlier decision still stands, so the list is the current view and the logs are the record. The
  list may move whole, never summarised, out of `project.md` into `decisions-standing.md` beside it,
  and must once `project.md`, with everything **Size** moves out already moved, would pass 80,000
  bytes; once moved it stays there. `project.md` keeps the list's heading with one line under it
  naming every standing file and saying each is read whole with this one, updated when a successor
  opens. The standing files follow **Size**, their successor `decisions-standing-2.md`: a new line
  goes in the newest file, and a replacing line that would take its file past the size goes there
  too, the line it replaces removed from its file. The standing-authorization section (`MultiSession.md`,
  *Artifact-Borne Authorization*) stays in `project.md`.

## Size

`project.md` fits in one read — at most 80,000 bytes — so a session reads it whole before it acts,
with every `decisions-standing` file where the list has moved out (**Decisions**). Open work, standing
decisions and open owner questions stay in that read; the record of what happened moves to
`decisions.md`, `decisions-history.md` and `history.md` as the steps above say, each created when
first needed and linked from `project.md`. A record over the size is migrated by moving text whole,
never by summarising an entry in place. Every file a session opens is read whole and kept within the
same size, each on its own: a move that would take a history log past it goes whole into a new
numbered successor (`decisions-history-2.md`, `history-2.md`), never split across the two, and the
earlier file gains one added last line linking to the successor.

## Procedure

1. **Initiate** — create `docs/projects/<slug>/project.md` with the Title, Purpose, Scope, and Status set to `active` — and, for a `sandbox-` project, its Distribution line and the dated decision that set it.
2. **Discovery (Optional)** — if the project requires research before design, follow `Discover.md`.
3. **Design** — produce a high-level design following `Design.md`.
4. **Design Review** — subject the design to a formal review following `DesignReview.md`.
5. **Decomposition** — break the design down into individual Work Items following the WorkItem procedure, linking each back to the project. When the design has checkpoints or milestones whose work items must close together, create one phase per checkpoint following `Phase.md` and have each decomposed work item declare its phase. A project with more than one design keeps its lines on a roadmap (`Roadmap.md`).
6. **Execution** — manage the execution of work items.

## Status Tracking

- **active**: Project is being actively worked on.
- **inactive**: Project is paused or deprioritized, and may be picked up again.
- **archived**: Project has ended and no further work is planned — whether the goal was met, another
  project absorbed it, its premise was disproved, or it was never started.

The status field holds the single word, so a lister can filter on it. The reason sits where a reader
meets the status first: on the status line itself where the record states its status in prose, or in
a paragraph of its own immediately below the frontmatter where it does not. It is a dated clause
naming why the project ended and, where one exists, the successor that holds its work — the form is
`**Archived (YYYY-MM-DD).** Goal met: …`, `**Archived (YYYY-MM-DD).** Superseded by …`,
`**Archived (YYYY-MM-DD).** Never started: …`, and so on for whichever ending applies. Date it the
day the record was archived; name any earlier end date inside the clause, at whatever precision is
known. The word alone leaves a reader unable to tell a delivered project from an abandoned one, and
a record that ends without the reason has it re-derived later. Work items still open under an
archived project stay listed in its backlog: the status states an intent and closes none of them,
and what becomes of each is a separate decision.

Status updates are manual.
