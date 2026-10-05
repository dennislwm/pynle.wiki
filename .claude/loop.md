# Autonomous loop -- pynle

Repo folder (code, branched): `/Users/dennislwm/fx-git-pull/13pynle`
Wiki folder (this wiki, never branched): `/Users/dennislwm/fx-git-pull/13pynle.wiki`
Work branch: `loop-work` (on the repo only)
Default branches: repo `main`, wiki `master`

---

## Bash discipline (read this before any dispatch step)

- ONE command per Bash call. No `cd`, `&&`, `||`, `;`, pipe, `$(...)`, or
  `2>/dev/null`. Any of these makes the call prompt however ordinary the
  programs are, and `2>/dev/null` additionally hides the error that would
  explain the failure.
- Crossing into the sibling repo changes nothing: use `git -C
  /Users/dennislwm/fx-git-pull/13pynle <verb>` and absolute paths, never `cd`.
  Same for `make -C /Users/dennislwm/fx-git-pull/13pynle <target>` -- never
  `cd` into the repo to run `make`.
- NEVER edit with `sed -i`. Use the Edit tool. A blind in-place regex rewrite
  touches every match with no diff to review.
- Dependency source root (for verifying library claims): `uv`-managed venv at
  `/Users/dennislwm/fx-git-pull/13pynle/.venv`. Named literally here, never
  derived with command substitution.
- Test command, exact and single: `make -C /Users/dennislwm/fx-git-pull/13pynle test`
  (Makefile target `test` depends on `build`, which runs `uv sync --extra dev`;
  `test` then runs `uv run pytest`). Confirmed working: 234 passed, 7 skipped.
- Dependency-pin check, exact and single:
  `make -C /Users/dennislwm/fx-git-pull/13pynle check-pins`.

---

## Setup

Idempotent working-branch bootstrap, run at the start of every tick.

1. `git -C /Users/dennislwm/fx-git-pull/13pynle rev-parse --verify loop-work`
   -- if this fails, create it:
   `git -C /Users/dennislwm/fx-git-pull/13pynle branch loop-work main`.
   Never branch the wiki -- every write there is a reviewed artifact, and
   the wiki has no work branch at all.
2. `git -C /Users/dennislwm/fx-git-pull/13pynle checkout loop-work` (idempotent
   if already on it).

**Drift check, every Setup.**
`git -C /Users/dennislwm/fx-git-pull/13pynle merge-base --is-ancestor main loop-work`
-- if this fails (non-zero exit), `main` has moved since `loop-work` branched
(e.g. a commit landed directly on `main` outside `land loop`'s merge flow).
PRINT one line naming the drift and STOP the tick before dispatch. Do not
auto-merge -- resolving a divergence a human introduced out-of-band is a
human call.

**Fallback-cron self-heal, checked every Setup, not just once.** `CronCreate`
jobs are session-only -- every new session starts with zero fallback jobs,
whatever a prior session armed. Call `CronList` here, every time. If the
Cadence section's fallback job (recurring, 1260s = cadence 1200s + 60s) is
not present, create it now, exactly as specified in Cadence below. Do not
wait for a tick to notice it's missing, and do not skip this because a tick
ran recently.

---

## Each iteration

### 0. BEFORE dispatch: print any Proposed decision record

Before selecting work, print the title, considered options, and trade-off of
any decision record still in the `Proposed` state (in `decisions/`).
Printing is not a unit of work and never consumes the tick. `Proposed` means
GATE B is incomplete, not resolved -- without this print it is invisible to
the loop forever while silently excluding its problem space from discovery.

### 0. Dispatch (exactly one, in order)

a. Any `Approved` decision record whose filed REQ is not marked `blocked:`
   -> implement it (step 5), lowest ADR number first. A REQ marked
   `blocked:` here is skipped -- re-selecting it would only rediscover the
   same blocker.
   Else: any `Rejected` decision record carrying `loop: take` in its Notes
   (and not also marked `blocked:`) -> re-run GATE A on it (step 3), lowest
   number first. Fresh "revise once" budget, independent of prior GATE A
   history on that record. If this fresh run also lands on Reject, append
   `blocked: <reason>` to the ADR immediately so dispatch never re-selects
   it.
b. Else any Open loop-surfaced requirement in `Requirements.md` (an
   ADR-derived REQ, or a confirmed-defect REQ per step 1's Defects rule) ->
   fix it (step 7), LAZIEST first (fewest lines and files, not oldest),
   skipping any marked `blocked:`. Loop-surfaced means its Notes carry
   either a recorded GATE A Pass verdict or a cited, verified defect trace
   -- not merely `Open` status, which a human can set directly via `add req`
   with zero gating. A pre-loop backlog item is never loop-surfaced, however
   it's annotated, unless the operator adds an explicit `loop: take` marker
   to its Notes -- that marker means "already fixed and ready to re-grade,"
   never "figure out what's wrong." The marker is never removed once
   dispatched.
c. Else -> discover new work (step 1), UNLESS a decision record is already
   `Proposed` and awaiting GATE B. Never manufacture a second decision while
   the first awaits a human call. Parked record and nothing at (b)? Self-stop
   naming the record.

Dispatch replaces an iteration counter -- it bounds WHAT the loop may do,
not how many times it runs.

### 1. Discover

Check `/Users/dennislwm/fx-git-pull/13pynle.wiki/.claude/loop-inbox.md`
FIRST, before any other source. Missing or empty -- fall through to the
normal source below, same as any other tick. This is a human drop box for
one ephemeral note; hold at most one pending note at a time. Always
truncate (never delete) the file to empty immediately after reading,
whichever shape below.

Non-empty content is one of two shapes, by a `RESEARCH:` prefix on its
first line:

- No prefix -- a finished candidate. Content IS this tick's decision
  candidate verbatim; skip Discover's own research entirely, proceed
  straight to whichever gate it still needs.
- `RESEARCH:` prefix -- a brief. Dispatch the `loop-discover` subagent as
  normal, substituting this brief for its own priority-ranking step; its
  full rubric still applies unchanged. A NOTHING verdict ends the tick like
  any other.

Otherwise, dispatch the `loop-discover` subagent (see
`.claude/agents/loop-discover.md`). Its PRIMARY output is a decision
candidate that carries into step 2. Defects found along the way are
SECONDARY -- gated and recorded, but never consume the tick.

For defects: this wiki already defines a read-only diagnostic --
`check scaffold` (per this wiki's own `CLAUDE.md`), plus the Makefile's
`check-pins` target -- that reports proposed fixes without applying them.
THAT is the defect gate; write no separate one. `loop-discover` applies it
directly (it has Read access to this wiki's `CLAUDE.md` for the exact
checklist).

CONFIRMED -> record as an Open REQ in `Requirements.md`, Notes citing the
verified trace -- defects skip GATE A/B entirely. DISCARD/unverified ->
record as `Rejected` in the relevant table WITH the reason; never delete.
REFRAME -> correct the framing, then record.

The tick ends at steps 2-4 or step 7 -- NEVER on a recorded defect (that
would starve the decision path and let the loop only ever fix defects).

Before proposing a candidate, check `decisions/` for any `Rejected` ADR
touching the same pain point -- it exists specifically so the pain point
isn't re-derived and re-rejected for the same reason.

### 2. Propose

Draft a decision record: status `Proposed`, >= 2 considered options (status
quo/no-op never counts and is never a numbered option -- its deficiency is
already the reason the record exists, stated in Context and Problem
Statement), evidence URLs or file:line citations the human can check. Carry
`loop-discover`'s EVIDENCE block VERBATIM into the Decision Drivers -- a
driver the gate cannot check reads as unevidenced, and unevidenced is
exactly what ponytail's rung 1 discards.

This project has no UI surface (a Gymnasium RL environment plus CLI/Python
library) -- the mocks-for-UI-bearing-options step does not apply; skip it.

Frame the title from the user's perspective ("User wants X"; player,
analyst, or both), per this
wiki's own ADR-format rule -- not the implementation.

### 3. GATE A (automated, ponytail) -- dispatch `loop-verifier` in GATE-A mode

Reject -> set status `Rejected`, append findings VERBATIM under `## Gate A
Findings`, keep it registered, STOP. Revise -> revise once. Pass -> proceed.

PRINT the record's title and the verdict, always: Pass prints title +
"Pass"; Revise gets the one-line reason; Reject gets a one-line pointer to
the findings already in the ADR file (not a duplicate). If a printed field
can't be stated in one sentence, invoke `i-have-adhd:i-have-adhd` to
compress it first -- never print un-compressed.

No `Implementation.md` Invariants section exists yet in this wiki -- omit
the Invariants line until the first ADR needs a second one to assume its
guarantee still holds (per this wiki's own placement-ladder rule; add the
section then, not before).

**Rubric-coverage check.** One mandatory stated line: `Rubric coverage:
complete` / `Rubric coverage: gap -- <requirement not yet checked by
loop-verifier.md's GATE-A mode>`. Non-blocking to the candidate's verdict.

### 4. GATE B (human) -- accept / edit / defer / reject / hold / no answer

PRINT the record's title, considered options, and trade-off (one sentence
per field, same compress-first rule as GATE A), then this checklist offer:
"Want the full option comparison (persistence / user friendliness /
reliability / idempotency / risks / dependencies / future-proofing /
maintainability / costs / benefits / performance / UI-reactivity / public
issues research / library maturity / active maintenance / official-package
status) before deciding?" Yes -> invoke `i-have-adhd:i-have-adhd` and run it
inline, one pass per option. No -> skip. Then park it and continue -- do not
branch on whether a human is present, there is no signal for that.

- Accept -> status `Approved`. Before Implement, file ONE REQ now in
  `Requirements.md` if none exists yet for this ADR (status `Open`,
  description mirroring the accepted option, Notes citing this ADR by
  number), same tick, no separate gate. Implement (step 5) always operates
  on this REQ, never the ADR text directly.
- Edit -> apply changes; re-run GATE A; Pass -> `Approved`.
- Defer -> add a `## REQ-NNN`-shaped entry (or a standalone pain-point entry
  if no REQ exists yet) to `Deferred.md` with an "Add when" trigger; erase
  the ADR. The deferral entry is the record, not the ADR file.
- Reject -> status `Rejected`, ADR kept as the decision record.
- Hold -> stays `Proposed`, add a `Held: <reason>` line. Does NOT block
  dispatch rung (c) -- a held record has been answered, just not with a
  green light.
- No answer -> stays `Proposed`, no `Held:` line; DOES block rung (c) until
  answered.

Commit `Approved`, `Rejected`, and `Held` records -- an uncommitted
`Rejected` record defeats its own purpose. Follow this wiki's REQ-closure
Notes-compression rule (`CLAUDE.md`) only when a REQ actually closes
(`Done`/`Accepted`), never on an open one.

### 5. Implement

Implement the REQ that GATE B's Accept branch filed for this ADR, on the
`loop-work` branch.

**If the Approved mechanism turns out not to actually work** (a real
blocker discovered only once implementation starts): do NOT silently pivot
and re-run GATE A under the same `Approved` status.

- No human present/steering the pivot -> leave the ADR `Approved`, STOP,
  surface the blocker as a finding, mark the REQ
  `blocked: cannot fix -- <reason>` in its Notes so dispatch rung (a) skips
  it next tick.
- A human IS actively directing the pivot -> edit the ADR with the new
  mechanism, then run a FRESH, EXPLICIT GATE B round on the pivoted
  mechanism (print title/options/trade-off again, get an explicit answer)
  before treating it as settled.

### 6. GATE C (automated) -- dispatch `loop-verifier` in GATE-C mode

Ponytail + `make -C /Users/dennislwm/fx-git-pull/13pynle test` +
`make -C /Users/dennislwm/fx-git-pull/13pynle check-pins` + this wiki's
`check scaffold` checklist (reproduced in `loop-verifier.md`, since a
subagent cannot invoke the `/wiki` slash command directly) + idempotency:
any diff that writes persistent state must include a test proving a second
run on the same input doesn't corrupt or duplicate data. Missing this is a
blocking finding. If the diff introduces a new operator-facing manual/usage
step, a blocking finding if `README.md` (in
`/Users/dennislwm/fx-git-pull/13pynle`) doesn't document it.

Reject -> leave the ADR `Approved`, STOP, surface findings -- do not revert
to `Proposed`. Revise -> fix once. Pass -> flip the ADR to `Accepted` and
update `Decisions.md`. This is the ONLY step that produces the `Accepted`
status.

No `Implementation.md` Invariants check yet (see GATE A note above) -- omit
until that section exists.

**Coverage check.** One mandatory stated line: `Coverage: complete` /
`Coverage: gap found -- <description>`. Reads the originating ADR's
Considered Options and Consequences, checks whether the diff leaves a named
site or behavior uncovered. Non-blocking to the current REQ's own Pass. On
`gap found`, the TICK files a new REQ immediately (status `Open`, Notes
citing both the ADR and this REQ), same tick, no extra gate. PRINT the new
REQ's number and one-line description at tick end.

**Duplication check.** `Duplication: none found` / `Duplication: repeats
<existing location> -- <reason a shared version wasn't used>`.
Non-blocking. Grep the whole codebase, not just the diff's files.

**Simplicity check.** `Simplicity: N/A` / `Simplicity: <0-3> -- <evidence>`.
Scores only a diff that introduces a material design boundary (new public
interface, new persistent-state shape, new cross-module dependency)
without a credible alternative recorded anywhere. Non-blocking. Most diffs
score N/A.

**Rubric-coverage check.** `Rubric coverage: complete` / `Rubric coverage:
gap -- <requirement not yet checked by loop-verifier.md's GATE-C mode>`.
Non-blocking.

### 7. Fix a defect (reached only from dispatch rung b)

Apply the DECISION TEST first: if a second plausible approach can be named,
STOP -- it is a decision, not a defect, file it back as an ADR candidate
instead. A failing test is required before any repair to CODE; a doc-only
fix (e.g. correcting a stale Requirements.md/Conventions.md line) ships
without one -- the diff is the check, and GATE C still grades it. Then write
a test that FAILS against current code (code fixes only), make the smallest
change that turns it green, and run GATE C.

EVERY exit from step 7 that does not close the item must mark it
`blocked: <reason>` in its Notes, and dispatch skips anything so marked:
`blocked: is a decision, not a defect -- <the approaches named>` or
`blocked: cannot fix -- <reason>`. Leaving an item `Open` after it fails the
decision test livelocks the queue.

---

## Advice (optional, never a gate)

Three points, each BEFORE you decide. Each is one Write of the state text to
`/Users/dennislwm/fx-git-pull/13pynle.wiki/.claude/jev-state.txt` (gitignored,
overwritten each time), then one Bash call, no pipe:
`~/.claude/skills/jev/jev.sh choice /Users/dennislwm/fx-git-pull/13pynle.wiki/.claude/loop.md#<rubric> /Users/dennislwm/fx-git-pull/13pynle.wiki/.claude/jev-state.txt`.

- Step 7 (`#step7`), after the decision test: state is the REQ row and its
  trace, verbatim. If the top class is `decision` at p >= 0.5 (placeholder,
  not data-backed) and you named no second approach, name one (step 7's stop
  rule then applies) or say why none exists, before repairing.
- Step 1 (`#discover`), after `loop-discover` returns a defect verdict (not a
  decision candidate): state is the defect and its EVIDENCE block, verbatim.
  Advice that disagrees with the verdict is noted, not obeyed.
- Wiki drift (`#drift`), after any edit this tick to `Requirements.md`,
  `Conventions.md` or `Deferred.md` (never `decisions/`), for each changed
  span `CLAUDE.md`'s drift bullet names, the first 5 per tick (placeholder
  cap): state is the file, row, surrounding text and the span. A second
  opinion only: the placement rule in `CLAUDE.md` decides.

`unavailable (...)` output, any non-zero exit, or output you cannot read as a
class and probabilities means no advice: proceed exactly as if the call was
never made. Never retry, wait on or work around it; make at most one call per
decision point per tick. Record the advice (top class, p) or `unavailable` and
its reason, with your decision, in the tick's `loop-state.json` event, so
thresholds come from data. The rule decides, not Jev; advice never lowers an
escalation under Boundaries.

### Rubrics

Read by `jev.sh` as `loop.md#<name>`. Human-edited governing text: you never
edit them.

```json rubric:step7
{
  "instructions": "An open requirement is about to be fixed by a loop agent. From the requirement text and trace in state, decide what kind of item it is.",
  "options": {
    "defect": "exactly one plausible repair follows from the trace; no second approach can be named",
    "decision": "a second plausible approach can be named, so choosing between them is a decision, not a repair",
    "blocked": "the trace is too thin to repair or to frame options",
    "other": "none of these"
  }
}
```

```json rubric:discover
{
  "instructions": "A discovery subagent reported a defect. From the defect and its evidence in state, decide what to do with it.",
  "options": {
    "confirmed": "the evidence verifies the defect exactly as stated",
    "discarded": "the evidence does not show a defect, or the claim is unverified",
    "reframed": "a defect exists but is framed wrongly; the evidence supports a different framing",
    "other": "none of these"
  }
}
```

```json rubric:drift
{
  "instructions": "A wiki note records a decision or outcome and should stay accurate when the code repository changes without anyone editing the wiki. From the file, row and quoted span in state, decide what to do with the span.",
  "options": {
    "keep": "leave as written: a commit sha, a requirement or decision id, a dated measurement, an operator decision, a rationale, the name of a top-level doc or an untracked data directory",
    "pointer": "replace with a commit sha or a requirement or decision id; it names a file, function, test, line number or current value of the code repo",
    "delete": "remove; it is an undated count, a branch or landing state, or a detail the code or git already states",
    "other": "none of these"
  }
}
```

---

## State

`.claude/loop-state.json`, GITIGNORED, progress events only. Anything that
must survive belongs in `Requirements.md`, a decision record, or a commit
message.

---

## Cadence

Default wakeup delay: 20 minutes (1200s). `/loop wake` (or plain `wake`)
resumes the loop immediately, ahead of schedule.

Sole wake mechanism: a recurring `CronCreate` job, armed once at generation
time (or the first tick if none exists), cadence 1260s (1200s + 60s slack).
`ScheduleWakeup` was dropped as the primary mechanism after repeated
observed silent failures to fire; this cron job is now the whole mechanism,
not a backup for one that couldn't be trusted.

At the START of every tick, before dispatch: write `last_tick` in
`.claude/loop-state.json` -- this is what the next firing compares against.
Cron job's prompt (plain text, not the loop's dynamic-mode sentinel): read
`last_tick`; more recent than 1200s ago -> a tick already began this period,
no-op and stop; otherwise -> run the tick now.

No primary/fallback split, no re-arming beyond the Setup self-heal check
above. `CronCreate` recurring jobs auto-expire after 7 days -- re-arm once
if that's ever hit.

**`/loop` dynamic-pacing collision.** A tick invoked through the generic
`/loop` skill's dynamic-pacing wrapper still runs Setup's cron self-heal
first. Once confirmed armed, do NOT also call `ScheduleWakeup` at tick end
-- that reintroduces the dropped primary/fallback split. Let the wrapper's
own dynamic loop end silently; the cron job wakes the next tick.

---

## Boundaries

Work only on `loop-work` in `/Users/dennislwm/fx-git-pull/13pynle`. NEVER
push to any remote (`origin` on either repo). Merging and pushing are human
actions via `land loop`. Also escalate: production writes (none exist in
this project, but any external service credential use qualifies), secret
reads, and external network calls beyond the allow-listed `WebFetch`
domains.

One exception: the advisory call in Advice (`~/.claude/skills/jev/jev.sh` to
api.typesafe.ai, key from env `TYPESAFE_API_KEY`, never read or printed), made
only at the points named there, with state built from text of this wiki and
the repo.

Never run `make rate-test` or `/wiki rate test`: they make real Jev calls.

A non-code candidate (skill/agent `.md`) lands only in
`/Users/dennislwm/fx-git-pull/13pynle` on `loop-work`, via an Approved REQ.
Never create or edit `loop.md`, `agents/*.md`, `settings.json` or
`CLAUDE.md` in this wiki: they govern the loop itself and stay human-edited.
