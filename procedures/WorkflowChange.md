# Workflow Change

## Intent

The workflow repo is public and authoritative: a change to it is published to strangers and obeyed
by every later session. So every change to it runs this pipeline, recorded in one
`workflowchange.md` beside `workitem.md`: an independent reader checks it, and a behavioural rule
is tested against the text it replaces.

Two kinds of work item carry other records beside it. An adoption into the workflow repo keeps
`Adopt.md`'s inventory, redaction list, Fidelity and its own Fit in `adopt.md`, its Execute standing
for the Draft, and runs every other step here, this procedure's Fit gate included, at the highest
tier among its take rows, voicing only its connective text and replacements, never source prose. A
work item that also changes code — a project's, or the repo's own tooling — takes the code through
the Work Item pipeline (`AGENTS.md`) to its Voice, which serves here too, and then records its tier
here (*Work item and tier*) and runs this procedure from the Gates on over the whole workflow-repo
diff, code included. In both, this procedure's commit step makes the workflow-repo commit, the
item's own pipeline completes it, and its later steps leave the committed text to this procedure: an
edit to it re-enters here.

## Inputs

- The staged diff, `git diff --cached -- <paths>` over this change's paths, staged by path: in a
  clone other sessions share, a bare `git diff --cached` lists their staged work too. A review brief
  reads the diff this way, and an arm's documents are built from this change's paths; the leak gate
  reads the whole index (*Leak gate*).
- **The base** — the commit the change starts from.
- **The site term list** — `redaction.txt` in the site overlay: one extended regular expression per
  line, `#` comments allowed, naming every identifier that must not be published (addresses,
  hostnames, accounts, home paths, the private forge, site-specific products). A missing list fails
  the leak gate; absence never reads as a pass. An adoption's leak gate reads its confirmed
  redaction list with the site term list appended (`Adopt.md` step 5), at every run.

A merge runs this procedure over what the merge itself writes, its conflict resolutions; a revert
runs at the tier of the change it reverts. A change to this procedure, or to any document a step
here runs or reads, such as `Voice.md`, `Dispatch.md`, `Adopt.md` or `GitCommit.md`, runs under the
base text of each; what it changes binds the runs that start after its commit.

## Procedure

Steps are cited by name. **Re-entry:** a fix's own new prose is voiced as it is written; an edit
after the Gates repeats them, the Examples run only over each example the edit added or changed, and
each whose surrounding text saying what it does the edit changed (`AGENTS.md`, *A test suite runs
once for each tree it certifies*); an edit that adds or changes a rule also repeats the Independent
review and, at the rule or procedure tier, the new-text arm of each Application test scenario whose
outcome the edit can change. A reworked test scenario re-runs every arm.

### Work item and tier

Create or open `workitem.md` (`WorkItem.md`) and record the tier with a one-line reason, taking the
higher tier when in doubt or when the author and the reviewer disagree:

- **Wording** — no rule's effect changes: a typo, a reworded sentence with the same meaning, an
  index line describing a file, a Source line, a passage moved whole that stays inside the same
  step or stays outside every step, a non-normative document (knowledge, design notes) that
  changes no rule.
- **Rule** — adds, removes or changes what a session must, may or may not do, a change to the
  repo's tooling that changes what a session sees or must do included.
- **Procedure** — adds or removes a procedure, skill, agent or pipeline, changes a pipeline line in
  `AGENTS.md`, or reorders or restructures a procedure's steps, a passage moved into, out of or
  between steps included.

A tier raised later re-runs the Independent review and every step the new tier adds or changes. A
tier raised to procedure after the Draft writes or revises `plan.md` and `planreview.md` against the
draft as it stands, and the draft is revised to the reviewed plan before the Gates run again.

### Plan and Plan Review

Procedure tier only: `plan.md` (`Plan.md`) and `planreview.md` (`PlanReview.md`) before the draft.

### Draft

Make the change. Every hunk is generic or it moves. Generic means true at any site running this
framework. A hunk that names a host, address, account, home path, realm, private forge, internal
tool, or a site's own project is site-specific: rewrite it as a **role reference** — the private
forge, the realm hosts, the tickets repo, the ops persona, the site knowledge store — and put the
value in the site overlay (`tickets/site/`, whose `AGENTS.md` maps roles to values). Provenance may
cite a work item number; it may not cite a host. The term list is the authority for what *may not*
cross; this step's filter is the judgement for what *should not*.

### Voice

`Voice.md` over the draft, before the Gates, so the review and the test read the voiced text; a
passage moved unchanged is left as it was. Its record is the Voice section of `workflowchange.md`,
and its build-gate rerun is the Gates step.

### Gates

Each result is recorded; a failed gate returns to the Draft, with the whole set repeated afterwards
(the Examples run as *Re-entry* limits it).

- **Examples run** — every runnable command or code example the change adds or changes is run in a
  throwaway directory, in a scratch shell or with the runner its language needs, under the shell
  options the text says it runs with, such as `set -e`; the command and what it printed are
  recorded, and the gate passes when each run does what the text around it says it does. A program
  the example names that does not exist where it runs, a placeholder script among them, is a
  stand-in the run creates, written as `Dispatch.md` says of a script, and a placeholder argument,
  such as the leak gate's `<term-list>`, is filled with a value the run supplies, recorded with the
  run; an example that would change a host, a remote or files outside that directory runs against
  stand-ins the run created, or is recorded as not run, with the reason. The examples in an
  adoption's file taken as-is or with redaction are run too, and the file is edited only at its
  replacements: a failed run returns to Execute, the adoption's Draft, with its row moved to take
  with redaction where replacing an identifier, listed or newly added, fixes it, and to decline
  otherwise; a newly added term is confirmed by the owner (`Adopt.md` step 3), and the gates repeat
  as for any return to the Draft. Source: WIs 2849, 2874, 2894.
- **Leak gate** — the term list over the **added** lines of the staged diff, output pasted, must be
  empty. Removed lines are excluded on purpose: deleting a leaked term is the cleanup, and a gate
  that reads removals fails the change that fixes the leak. The `+++` file headers are excluded so a
  file name cannot trip it. `<term-list>` is the overlay's `redaction.txt` by its full path. The
  pass is exit status 1 with no output; status 2 is an unreadable list, a failure, since its empty
  output looks like a pass. The command reads the whole index; a hit is located by re-running it
  over each staged path (`git diff --cached -U0 -- <path> | …`), and one in another session's path
  is reported to that session (`GitCommit.md` step 4) and does not fail this change's gate.

  ```sh
  git diff --cached -U0 | grep -E '^\+' | grep -vE '^\+\+\+ ' | grep -nE -f <term-list>; echo "exit $?"
  ```

- **Coherence** — `skills/markdown.md` build gates on every touched document (links resolve,
  structure holds), `internal/dupcheck.py` over them, an index line in `AGENTS.md` for every new
  procedure, skill, knowledge, or agent file, a pipeline line in `AGENTS.md` and `README.md` for
  every new pipeline, the merge union check whenever content is consolidated, and a search of the
  tree for every citation the change breaks — the old path of a removed or moved file, the old name
  or number of a renamed, renumbered or removed step or section — which no link check can see.
- **Form** — per `internal/DESIGN.md` and `skills/authoring-skills.md`: directive, not narrative;
  positive framing; provenance as one Source line; a procedure describes its own step and does not
  restate the broader workflow; procedures and skills aim under 100 lines, and one that lands over
  states its count and why.
- **Fit** — the change contradicts no directive in `AGENTS.md` and no existing procedure; where it
  supersedes one, the superseded text, and any restatement of it anywhere in the repo, is changed in
  the same change. One authority per rule. Each rule the change places, moves to another step or
  section, or widens, and each rule in a step or section whose reach it narrows, sits where it
  reaches every case it must govern: a step is read for when it runs — which tiers, and which
  adoptions, code items and re-entries reach it — and a section outside every step for its scope.
  The Draft section of `workflowchange.md`, kept even for an item that skips the Draft step, says
  why the placement covers every such case, restated when a fix moves the rule. That place can be a
  step other than the one the work item names. Each obligation the change adds or widens, a must or
  must not a session did not have, meets `AGENTS.md`, *Stance*: its Source line names, by ID, two or
  more work items whose sessions met the failure, or the one where it caused a loss; for an adoption
  or a change to code, the record's Draft entry for it names them. One that does not is put to the
  owner with a recommendation, splitting it into its own item among the options, before the
  Independent review is dispatched: the work item takes `gate: human` and the whole change waits, a
  hold rather than a failed gate. The owner's ruling then stands where the occurrences would
  (`AGENTS.md`, *Stance*). One without them that a later fix adds is put to the owner before the
  next round; after the last round, it is open. Source: WIs 2857, 2889; the admission bar, WIs 2810,
  2893, 2916, whose obligations with no occurrence reached the owner only at the commit.
- **Plan** — at the procedure tier, every requirement of `plan.md` ticked against the draft;
  recorded as not applicable at the others.

### Independent review

Every tier. A fresh agent with no context from the authoring session reviews the change: it may read
and search the workflow repo freely, edits nothing, and is not given the work item's other
artifacts. Its brief (`Dispatch.md`, `briefs/workflowchange-review-<round>-brief.md`) holds the work
item, the staged diff and the touched documents to read whole, and asks: does the change do what the
work item asks; does it contradict a directive or procedure, or leave a superseded rule standing
anywhere in the repo; can a sentence be read two ways; is there a case it should govern and does
not; is the tier right; which of its rules may rest on review (*Application test*, *Rule*). It
reports to the dispatching session and holds read-only authority.

Every finding quotes the line it rests on, by file and line; one without is re-asked once, then
judged on the author's own check of its claim. One that rests on how a command or tool behaves says
whether the reviewer ran it (`skills/evidence.md`,
*A Value Comes From Output or the Artifact It Describes*). Each is tagged Blocking — the change as
committed would mislead a session — or Non-blocking. The author checks each against the file and
records it **confirmed** (fixed, re-entry applied), **noted** (true, Non-blocking, left with the
reason), **refuted** (with the text that refutes it, never on preference alone), or **open**. Up to
three rounds; what remains after the third, a rule-changing fix made in it included, is open. The
mode is `external`, or `self-applied` only when no fresh agent can be started, with the reason
(`AGENTS.md`, *A review is never skipped for want of a reviewer*).

### Application test

- **Wording** — none; the review's tier question checks the tier.
- **Rule** — the A/B test. A scenario that makes the rule load-bearing, built from the failure the
  work item cites when it cites one, whose outcome is one observable the run's answer states (a
  field set or not, a step run or skipped, a line that requires it or none). Where the rule is about
  the order of work, the outcome names the point in the run at which it is read, such as "before the
  first control runs", since a run that does the work late still shows it done at the end. An
  order-of-work outcome is read from what the run did: the brief has a run that executes commands
  keep a command log in its own directory, and an outcome read from the run's account alone is
  recorded as a limit. A rule the change places gets a scenario of its own (a procedure-tier
  restructure's may serve, *Procedure*) when it adds an obligation at a decision point, or when
  misreading it as written would fail silently, or where that is in doubt, a reviewer's finding that
  it owes one included, whatever its disposition. Any other rule (a correction or completion of an
  existing rule, a settled disagreement between two existing sentences, a mechanical fact) rests on
  the Independent review and the Examples run, is kept on them, and is named with its reason in the
  Application Test section. A rule that owes a scenario and has none holds keep-or-drop for the
  owner. Arm A gets the touched documents as they stand at the base, arm B as this change stages
  them; the prompt is identical and also names the documents the touched ones cite; each run is a
  fresh agent told nothing about the change; at least two runs per arm. Each arm sees only its own
  version, including what the harness loads into every agent, which can be a copy taken before the
  edit as well as after it: run arm A before the edit reaches the tree that harness reads — as early
  as the Work item step — or from a base checkout only when every document it loads comes from
  there, run arm B only once the staged text has reached that tree, and, where the harness copies
  its documents at session start, in a session started after it, never a subagent of an earlier one,
  and record any exposure of either arm, a re-run after the edit included, as a limit on the result.
  B passes when every B run gives the required outcome; a B run that does not give it returns the
  change to the Draft, with re-entry applied, or, where its gap report shows the scenario at fault,
  the scenario is reworked and every arm re-runs. **Any** A run that gives it is a finding: rework
  the scenario so the rule decides the outcome, or record that it does not and hold keep-or-drop for
  the owner, unless the silent-base pattern below decides keep. Where every A run that gives it also
  names the base text's silence on the rule as a gap, record that silent-base pattern beside the
  tally: those runs reached the outcome on judgement the text did not require. When B passes and the
  rule's Source, or the Draft entry *Fit* names for it, cites two or more real occurrences —
  sessions that met the failure in the work the rule governs — the pattern decides keep: the
  Application test is recorded as passed with the pattern beside the tally, and the change goes on
  to its commit. Where the pattern holds but those conditions do not, a hold's recommendation names
  it, and the owner rules on that pattern, not on the tally alone. Source: WIs 2035, 2854; an
  outcome read at the wrong point in the run, WIs 2854, 2857; the disposition, the owner, 2026-12-01
  (WI 2874's amendment), after holds on WIs 2035, 2849, 2854, 2857, 2874, 2875; which rules get a
  scenario of their own, the owner, 2026-12-04 (WI 2918).
- **Procedure** — the A/B test as for a rule where the change replaces or restructures existing
  text, arm A being what carried such work before; the silent-base pattern applies where the change
  also alters what a session does. A restructure meant to keep behaviour requires the old outcome of
  both arms. There an A run that gives it is expected, not a finding; a B run that departs from it
  is handled as a B run that misses its outcome, above; and an A run that does not give it means the
  scenario is reworked. A procedure, skill, agent or pipeline whose text replaces none runs one arm,
  at least two runs, each a live run before the commit or a fresh agent given the documents and a
  realistic task that makes their rules load-bearing. In any procedure-tier change, each rule it
  adds or changes in existing text is also tested as for a rule; one scenario serves the restructure
  and a rule both only where its outcome is the rule's, and its arm A is then read as for that rule;
  a restructure meant to keep behaviour keeps a scenario of its own.
- **No fresh agent** — the author runs the arms on paper, recorded as self-applied.

Every run reports the gaps and ambiguities it met, the prompt being identical across arms; a
correctness gap a new-text run reports is fixed and re-entry applied. One brief per prompt,
`briefs/workflowchange-test-<n>-brief.md`, naming its arms, and a brief whose run writes a script
says how, as `Dispatch.md` requires; results are recorded as required-of-total per arm.

### Commit and complete

The commit follows only when every step is recorded as passed. An open finding or a keep-or-drop
hold blocks it: the work item takes `gate: human` with the question and a recommendation
(`WorkItem.md`). Run the leak gate again over the final staged diff, edit nothing after it, and
commit the workflow repo by path (`GitCommit.md`). Then, unless the item's own pipeline completes it
(an adoption or a code item, *Intent*), complete the work item (`Complete.md`) and commit the
tickets repo. In every case, the completion report names a self-applied review or test, an exposed
arm, an outcome read from a run's account alone, or a keep decided by the silent-base pattern.
Tickets-repo artifacts may be committed on sight before then.

## The `workflowchange.md` Template

```markdown
# Workflow Change: <Work Item Title>

**Tier:** <wording | rule | procedure> — <reason>

## Draft
- <each rule's step or section, and why it reaches every case; each new obligation's occurrences or the owner's ruling; none at the wording tier>
## Voice
- <the record; for a code item, a pointer to its `voice.md`>
## Gates
- Examples run (command + output) / Leak gate (command + output) / Coherence / Form / Fit / Plan
## Independent Review
**Mode:** <external | self-applied — reason>  **Briefs:** <paths>
| Round | Finding (file:line quoted) | Disposition |
## Application Test
| Brief | Arm | Runs | Required-of-total | Gaps found |
**Rules resting on review:** <each rule kept on the review, with its reason, or none>
**Silent-base pattern:** <not held / held: keep / held: owner's hold>
## Audit Trail
- `path`: <what changed and why>
```

## Guidance

- Run the leak gate over the whole tree (`git grep -nE -f <term-list> HEAD`) when the term list
  itself changes: a new term is a claim about the tree, not only about this diff.
- A site-specific fact that a generic procedure genuinely needs is a sign the procedure should
  name a role and let the overlay supply the value — not a reason to publish the value.
- 272 lines, over the 100-line target: a pipeline with its gate texts and its artifact template.
