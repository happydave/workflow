---
name: evidence
description: Evidence assessment and confidence labeling framework for any empirical claim
---
# Evidence Assessment

Rules for evaluating the reliability and decisiveness of evidence before making a claim. The core
principles below apply to **any empirical claim** — a runtime investigation, a spike measurement, a
test result, a review finding, a survey statement in a plan. The framework was first written for
observability data (logs, metrics, traces) and those specializations still live here in the
**Observability-specific** section and its sub-files, but the general principles are not restricted to
telemetry: a generated artifact, a benchmark, a wall-clock, and a document are all evidence, and all of
them can be reported with more confidence than they earn.

## Core Principles (general)

### Uncertainty Must Be Visible
Confidence labels reflect the strength of the **evidence**, not the appeal of the narrative.

| Label | Meaning |
|---|---|
| **Confirmed** | Directly verified (inspected the artifact) OR corroborated by multiple independent signals |
| **Supported** | Consistent with the hypothesis and from a reliable source, but not independently confirmed |
| **Hypothesis** | Plausible explanation that has not been tested or directly verified |
| **Inconclusive** | Evidence examined but does not clearly support or refute the hypothesis |

State the label with the claim. A confident sentence with no evidence behind it is a hypothesis
wearing a conclusion's clothes.

### A Value Comes From Output or the Artifact It Describes
A value stated as fact — a hash, time, count, path, line, name, version, default or result — comes
from output printed in this session, from the artifact it describes as opened in this session and
unchanged since, or from a person or session that reported it to this session, named as reported.
That holds wherever it goes: an artifact, a commit message, a report, a message to another session,
or an argument to a command or tool call that changes state. Today's date or the current time comes
from a clock read in the session, such as `date`. A value copied from a document that restates it —
a work item, a note, a memory file, a snapshot the harness supplied when the session began — and a
fact recalled from memory, such as a bug number, an API's shape or a default, are Hypotheses: each
is checked against the artifact before anything rests on it, or is labelled Hypothesis where it is
written; one passed to a state-changing command or call is checked, never only labelled. A command
that reads or searches with such a value is how it is checked, and code written against a remembered
API is checked by its build and first run. A value worked out from printed ones — a sum, a
difference, an interval — is computed by a command or names its inputs. A value is written in a call
after the one that printed it, never in the same command, heredoc or batch of parallel calls: one
not yet printed is left out, and a message that needs it says it follows. Output the shell puts in
place itself — a redirect, `tee`, a pipe, a command substitution — is that output. A hash is copied
whole as printed, never shortened by hand, and never written only to disown it. A statement that a
check ran names the run and what it printed, or who reported it, or says it was not run. A value the
session set itself in an earlier call, such as a file it created or a name it chose, comes from that
call. A name or path the work will create, chosen by the session, and an example marked as one, are
not stated facts; a value a tool will assign — a hash, an ID, a time, a count — is left out until it
is printed. Source: WIs 1098, 1125, 1137, 1152, 2508, 2509, 2552, 2759; WI 2671's sweep, classes C7
and C4; messages, WI 2674 (WIs 2072, 2170, 2191, 2321, 2346, 2363, 2373, 2376, 2575).

### A Claim From Reading Says What Was Not Read
A claim that rests on reading — a survey, a review's sample, a search, a delegated reading — says
what it read and what it did not read of what the claim covers: a file or section not opened, output
cut short by `head`, `tail`, `grep -A` or a display limit, and paths a search did not cover. A claim
drawn from cut output holds only for what the output showed, as a sample does (*A Count Comes From
the Whole Population*), until an uncut run covers the rest. A delegated reading reports what it did
not read, and the artifact that cites it records that. Source: WIs 939, 1039, 1160, 1184, 1256,
1258, 1273, 1403, 1476, 1505, 1665, 1683, 1945, 2092, 2107, 2308, 2314, 2345, 2487, 2552.

### Verify the Artifact, Not Only Its Summary
Summary statistics cannot reveal patterns, inflection points, or whether a thing is actually right.
An interpretation drawn from summary numbers remains a **hypothesis until the artifact itself is
examined**.

- For a metric-based claim about a pattern or trend: confirm it against the time-series, not the
  min/max/avg. (See Observability-specific.)
- For a **produced artifact**: inspect it directly. A generated video with the exact requested frame
  count, codec, and duration can be visually broken; a timeline with well-formed spans can be
  mis-aligned to the audio; a document that passes a link check can still say the wrong thing. Green
  automated metrics are necessary, not sufficient — **look at the thing** before trusting the numbers.
- If you cannot examine the artifact, flag the finding as **unverified** rather than stating it as
  fact.

### A Claim Carries the Task It Was Measured On
A quantitative result is evidence *for the task it was measured on*, and does not automatically
transfer to a different task that merely resembles it. Before reusing a number — your own or one from a
document, paper, or vendor — check that the original task matches the task at hand.

- A word-error-rate measured for **transcription** does not bound the accuracy of **forced alignment
  of known text**, where a mis-heard word costs one token rather than a wrong output.
- A benchmark on one model tier, hardware, resolution, or input distribution is not a measurement of
  another.
- **Scale and concurrency are part of the task, not knobs around it.** A benchmark at 32 goroutines
  is not evidence about 50,000, and a result at one client count says nothing about another two
  orders of magnitude away. Contention in particular is not linear in waiters: a lock a benchmark
  finds free can be the one that stops a system dead when the crowd arrives, because the structure
  being removed was metering how many arrivals reached the next lock. Before trusting a measurement
  to license a change, ask what concurrency and what scale the *system* runs at, and say plainly
  whether the measurement reached it.

A precise number applied to the wrong task is more dangerous than vagueness: it looks authoritative and
propagates silently. When a claim is inherited across a task boundary, label it **Hypothesis** until
re-measured on the actual task.

### Do Not Diagnose From an In-Progress Symptom
While a process is still running, its intermediate state is an **observation, not a conclusion**. A
quiet log, low GPU or CPU utilisation, a stalled progress bar, a not-yet-written output file — none of
these is a diagnosis. Wait for the run's own terminal report (exit status, final log line, completed
artifact) before naming a cause or asking anyone to act on it.

Reporting a diagnosis from a mid-run symptom produces retractions: "it failed to load" when it was
still loading, "the queue is wedged, restart it" when the interrupt was merely slow to take effect.
The correct move while a run is live is to keep observing and to say explicitly that the run is still
in progress — never to convert a symptom into a settled cause.

### State the Sample a Claim Rests On
A claim about frequency or a fix carries its run count in the same sentence. "The failure is
intermittent" means nothing; "2 failures in 6 runs" is a finding. A claim that a change *fixed* a
flaky failure needs enough runs that the old failure rate would have shown itself — and where the
counts alone are weak (2-of-6 versus 0-of-6 is p ≈ 0.2 on its own), say whether the attribution
rests on the counts or on the mechanism. A single green run is never that sample, and `Complete.md`
refuses a fix claim for an intermittent failure that omits its count. This rule has been re-learned
in four separate work items; apply it before publishing, not after being asked.

### The Claims That Need Checking Are the Comfortable Ones
A claim that the thing under test is fine — nothing was lost, the sweep confirms it, no batch reports
it, it is read nowhere — is written where being fine is the expected answer, and nobody goes looking
for the bug behind it. Before commit, take each such claim in the prose that reports a result or a
survey finding and verify it, label it at the confidence it earns, or delete it. The floor is
mechanical, run over the Markdown paths the commit names (`GitCommit.md` step 2), not the index,
which in a shared clone holds other sessions' work:

```sh
git diff -M HEAD -U0 -- <this change's .md paths, both of a rename's> | grep -E '^\+[^+]' | grep -wiE 'every|no|none|nothing|nowhere|always|never|confirms'
```

Settle each hit the same three ways, a verification being the search that would refute it; a hit that
is not a claim — a heading, a quoted example, an instruction — is dismissed on reading. A comfortable claim without one of those words
needs the same look; the grep is the floor, not the trigger, and a fix claim also owes its sample
(*State the Sample a Claim Rests On*). Source: WIs 1478, 1480, 1502, 1509, each settled by one search
not run first.

### A Gate's Exit Status and Its Completeness Are Separate Questions
A green gate is only evidence if the gate actually ran to completion over everything it claims to
cover. A timeout, a skip, or a package that never reported is not a pass, and a zero count from an
incomplete run is not a zero. Confirm completeness explicitly — for Go, a package that prints no
`ok` line has no result, whatever the exit status suggests.

### A Count Comes From the Whole Population
A count is computed over the whole population — `wc -l`, `grep -c`, or the tool's own total — never
read off a listing cut short by `head`, a pager or a display limit, and never computed over input cut
short the same way (`head -100000 log | grep -c`): either counts only what it saw. A truncated listing
illustrates; a count over part of the input is a sample, reported with its size and never as the
count. A capped query (a
`LIMIT`, a page size, `--max-count`, or a tool's default such as `gh`'s 30) names its cap, and a result
that reaches the cap is a lower bound until an uncapped run gives the count. Say what was counted —
lines, matches, rows, files or groups — and over what the tool scanned (`rg` skips ignored files). Source: WIs 1683, 2107, 2119.

### Baseline the Unchanged Build Before Calling It a Regression
A surprising number from a changed build is compared against the unchanged build, on the same
machine, before it is attributed to anything. Without that control run, "the change made it worse"
and "it was always this bad" are indistinguishable — and both mistakes have been published.

### Keep Evidence a Later Step Reads in a Store That Keeps It
A baseline, disassembly, capture, log or check result that a later step or work item will read is
written, or copied in the step that makes it, to the work item's folder when it is small enough to
commit, or else to the project's data area; the artifact that cites it names the path and its host.
The source the evidence was made from may change before the later step runs, as when an update
replaces the binary a baseline was taken from. A store that does not keep what was written to it
loses the evidence: `/tmp` and a session scratchpad are cleared at a reboot, a log rewritten at each
launch keeps only the last run, a rotating log drops its oldest lines, and a size-capped log drops
either its oldest lines or everything past its cap, which a long run or another writer's output can
reach. A check whose results only a log that keeps part of what was written to it would hold writes
them to a results file of its own that a later run does not overwrite. Where the check cannot be
changed, its output is redirected to a file. Where that cannot be done either, a log that drops its
oldest lines is copied during the run, before they go, and a log rewritten at each launch is copied
before the next launch; no copy recovers what a log refused past its cap. A session that hands a run
of such a check to someone else puts the redirect or the copy in its instructions. The file that
holds the results is copied to the work item's folder or the project's data area when the run that
wrote it ends, or, for a run someone else made, at the start of the step that next reads it. Source:
WIs 2149, 2620, 2622.

### A Failure That Outlives Its Recovery Time Is Not Contention
Contention clears at the rate the system retries. A failure that persists for many multiples of its
expected recovery time has a cause a retry cannot reach, so read the counters — attempts, successes,
the state the retry depends on — before adding a retry or lengthening a cooldown. Source: WI 1491.

### A Correlate Is Not a Cause
A variable that perfectly separates good runs from bad across every run seen is still a
correlate; the causal claim earns **Supported** at most until a run manipulates it alone. The work
item filed to test it is titled by the observation, per `WorkItem.md` step 2, so the title does not
assert the cause the work item exists to test. Source: WI 1492, refuted by WI 1493.

### "Nothing Found" Is a Valid Output
Resist the temptation to produce a "root cause" or a positive result without evidence. Documenting what
was checked and found to be normal — or that an approach did **not** work, and why — is a real result.
A negative finding retires uncertainty exactly as a positive one does.

### Guard Against Confirmation Bias
1. Ask: "What would this look like if my hypothesis were wrong?"
2. Actively seek contradictory evidence — a control that *should* fail, an independent signal that must
   corroborate, a repeated structure that should self-agree.
3. Check at least two independent signals before labeling a finding **Confirmed**.
4. Separate data collection from interpretation — gather first, conclude second.
5. If the first signal you checked seemed to confirm the hypothesis, that is when to look hardest for
   the disconfirming one.

## Observability-specific

These rules specialize the general principles for telemetry (logs, metrics, traces). They do not apply
outside that domain — a documentation task or a generated-asset spike has no "historical baseline" to
compare against, and telling it to find one is noise.

### Baseline Before Judgment
Before claiming a metric or pattern is abnormal, compare it to its own historical baseline. Absolute
values without context are meaningless.
- Investigate the metric's state *before* the event.
- If baseline data is unavailable, state this as a limitation.

### Time Window Considerations
- **Baseline inclusion**: the window must start before the event.
- **Clock skew**: account for seconds/minutes of disagreement in distributed systems.
- **Periodicity**: observation must span 2–3 full cycles of a suspected periodic phenomenon.

### Specific Evidence Guidelines
For detailed rules on specific telemetry types:
- [Logs Evidence](evidence/Logs.md)
- [Metrics Evidence](evidence/Metrics.md)
- [Groundcover & Traces](evidence/Groundcover.md)

## Usage

Reference this document wherever a claim must be defended by evidence:
- **Investigate** and **Discover** — findings about systems and domains.
- **Spike** — the falsifiable check, the confidence labels, and "verify the artifact" and "a claim
  carries its task".
- **WebResearch** — the evidence standard for harvested replies.
- **Plan** — survey claims about existing code/data carry a confidence label and say what was not
  read; values are taken from output, the artifact itself or a named reporter; a claim inherited
  across a task boundary is a Hypothesis until re-measured.
- **Code**, **Test**, **CodeReview** — a result that passes automated metrics is not verified until the
  artifact behind it is examined; report outcomes at the confidence the evidence supports, each value
  from output, the artifact or a named reporter, and each reading claim with what it did not read.

240 lines, over the 100-line target: the general principles every evidence claim draws on, with the
observability specializations beside them and their detail in `evidence/`.
