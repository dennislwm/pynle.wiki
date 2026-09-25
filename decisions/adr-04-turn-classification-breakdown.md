---
status: Rejected
date: 2026-09-25
deciders: loop-governing agent
notes: "loop: discover, dispatch rung c (no Proposed/Approved record, no loop-surfaced Open REQ)"
---

# User (the analyst, and secondarily the player, Claude, judging exploration and rest/search discipline) wants to see where a claude-play game's turns went, per dungeon level

## Context and Problem Statement

Each game's `logs` jsonl line already records `t`, `dlvl`, `dnum`, `x`, `y`
and `action` per step (`13pynle/nle/scripts/game_log.py:220-260`), but that
substrate is unaggregated: seeing where a game's turns went -- movement,
search, combat, or a wasted/protocol-violation batch -- on a given level
requires a manual re-read of the whole game file. The reference repo hit
the same blind spot: `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:339-405`
notes that its `frontier_scan.py` coverage percentage alone proved
insufficient, and its "Before descending" checklist
(`SKILL.md:600-620`) requires running `turn_log.py --breakdown` and
reading each named subgoal against a stated debt direction before
descending -- a small turn count can still be "100% waste" under a
coverage-only view.

This project's own descent-discipline rows (REQ-013, S4/S14/S15) ask the
player to judge exploration and rest/search efficiency with no computed
number behind that judgment, and REQ-013's Notes record this exact gap as
held back ("explore Dlvl 1 to 7 thoroughly", ref:76) without building the
mechanism that would make it checkable.

## Decision Drivers

Carried verbatim from `loop-discover`:

* `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:600-620` -- "Before descending" checklist requires running `python3 helper/turn_log.py --breakdown`, reading each named `subgoal` (`protocol_violation`, `protocol_violation_prompt`, `travel`, `other`, `search`, `combat`, `loot`, `explore`, `movement`) against a stated debt direction before deciding to descend; a small count can still be "100% waste".
* `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:339-405` -- `frontier_scan.py`'s `coverage:` and `by direction:` output is explicitly named as a fast heuristic, not a substitute for the real per-room/per-level check -- raw coverage % alone already proved insufficient there without the turn-classification breakdown backing it.
* `13pynle/nle/scripts/game_log.py:220-260` -- `log_step` already records `t`, `dlvl`, `dnum`, `x`, `y`, `action` per step in each game's `logs` jsonl line -- the raw substrate `turn_log.py`'s classification is built from already exists here, just unaggregated.
* `13pynle/CLAUDE.md:9-19` -- the player's own pre-game ritual already runs a raw `jq` one-liner over `game_state/*.jsonl` to compute a cross-game `goal` from `logs` fields -- the established convention in this codebase for turning raw per-step logs into an aggregate is an inline `jq` query in `CLAUDE.md`, not a new Python script.
* `13pynle.wiki/Requirements.md` REQ-013 Notes: "Held back: cap 3 versus 10 for rests, and 'explore Dlvl 1 to 7 thoroughly' (ref:76)" -- confirms the loop already mined `SKILL.md`'s descent-discipline section once, but stopped short of the turn-classification/coverage-debt mechanism itself.

## Considered Options

### Option 1: port `turn_log.py`'s classification as a new helper module

A new `nle/scripts/turn_log.py`-equivalent module: a `classify()` function
bucketing each `logs.action` into a subgoal, aggregated per `dlvl`/`dnum`,
invoked via a new Makefile target. Mirrors the reference's own file
structure and already-adjudicated design.

* Good, because it is a reusable, testable classifier with its own test
  file, matching the reference's shape 1:1.
* Bad, because it adds a new file and a new Makefile target for a query
  this codebase already has a convention for handling inline.
* Bad, because the reference's classifier carries out-of-process concepts
  (`protocol_violation_prompt` from tmux-screen-scraping) that do not map
  onto pynle's in-process driver and would need trimming, not a straight
  port.

### Option 2: extend the existing inline-jq convention

A second `jq` one-liner in `13pynle/CLAUDE.md`, alongside the existing
`goal` computation (`CLAUDE.md:16`), that groups a game's `logs` entries by
`dlvl` and buckets `action` codes into subgoal categories (movement,
search, combat, other) using the action-code tables already read and
verified for the gate rows (`nle/nethack/actions.py`, cited in
`decisions/adr-03-gate-registry.md`). No new file, no new dependency.

* Good, because it reuses the exact pattern this project already settled
  on for the same kind of query (`goal`), per this wiki's own Design
  consultations rule ("reuse what's already in the codebase" outranks a
  new file) and ponytail rungs 2 and 6.
* Good, because the substrate (`t`, `dlvl`, `action`) is already logged;
  nothing in `game_log.py` needs to change.
* Bad, because a `jq` query classifying `action` into subgoal buckets is
  less readable than a named Python function, and a wrong bucket boundary
  is harder to unit-test than `Option 1`'s `classify()`.
* Bad, because `CLAUDE.md`'s read-filter section keeps growing (same
  trade-off already accepted for `goal`, REQ-009).

## Decision Outcome

Recommended: Option 2, the jq extension. It is the lower rung on the
ponytail ladder -- reuse over a new file -- and the codebase already
carries this exact precedent for aggregating `logs` into a cross-game
number. Option 1 stays the fallback: add when the `jq` query itself grows
unreadable, or when a bucket boundary needs a test the query cannot carry.

Pending GATE B.

### Consequences

* Good, because the player gains a per-level breakdown to back the
  existing descent-discipline judgment calls (S4/S14/S15) instead of an
  unaided read of the screen.
* Good, because REQ-013's held-back item ("explore Dlvl 1 to 7 thoroughly")
  becomes checkable against a real number instead of staying a Discipline
  row with no backing data.
* Bad, because the subgoal bucket boundaries (which `action` codes count as
  `search` vs `other`) are a judgment call baked into the `jq` query, with
  no test proving they stay correct as new action codes appear in play.
* Bad, because this only covers games with `logs` entries recorded going
  forward; old games (001, 002) predate some logged fields the same way
  REQ-009 noted for `exp`/`score`.

## Gate A Findings

Findings, worst first:

1. (Reject-worthy — Anti-Practice "Dummy alternative") The recommended mechanism, Option 2, cannot actually produce its stated "combat" bucket. It proposes bucketing each `logs.action` code into movement/search/combat/other via a jq query, backed by the claim that the needed "action-code tables" were "already read and verified for the gate rows" (`nle/nethack/actions.py`, via adr-03). But in NetHack the same compass-direction key codes (`h j k l y u b n` etc., `nle/nethack/actions.py:36-47`) serve both movement AND melee attack — moving into a monster's cell with the same key is a "hit," not "movement." Action code alone cannot distinguish the two. The reference classifier this ADR is explicitly modeled on, `claude-code-nethack/helper/turn_log.py` (`classify()`, lines 37-38, 47-69), resolves this by matching the step's *message text* ("You hit ", "You kill ", "bites!", "misses!") — and its own test comment states outright: `# message wins over bare-move keys` (line 283). ADR-04's Option 2 never mentions message-based disambiguation, and its Decision Drivers/Considered Options text was written without re-reading `turn_log.py`'s own logic, despite that file being the ADR's own reference source cited elsewhere. This is exactly the "solution made up and presented as an option that does not work at all in the given context" pattern the ADR guide's Anti-Practices section names. (Pynle's `logs` line does carry a `msg` field — `game_log.py:245` — so the substrate to fix this exists; the ADR simply doesn't use it.)

2. (Reject-worthy — evidence-verification rule) Decision Drivers cites `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:339-405` for the claim: "`frontier_scan.py`'s `coverage:` and `by direction:` output is explicitly named as a fast heuristic, not a substitute for the real per-room/per-level check — raw coverage % alone already proved insufficient there." Verified by reading the cited range: SKILL.md:339-405 is the "## Fastest way to reach a target" travel-rung section (rungs 1-6 for reaching a tile) — it does not contain this claim. The actual "fast heuristic... not a substitute for the `#terrain a` eyeball check" wording lives at SKILL.md:274 (a "Room coverage" checklist-table row, unrelated section), and the "coverage % proved insufficient" incident (`coverage: 46%` giving no visibility into 8 known open doors) is at SKILL.md:590-599 — a third, different location. The citation conflates three separate passages under one wrong line range. Per this wiki's own rule, an unverified citation into Decision Drivers is a Reject-worthy finding, not a nitpick.

3. (Related overstatement, compounds #1) The claim that the action-code table was "already read and verified for the gate rows" overstates adr-03's actual verification scope: adr-03 spot-checked only 5 codes (`WAIT`, `SEARCH`, `FIGHT`, compass `y`, shift-run `Y`) as examples supporting 3 specific gate rules — it never enumerated or verified a movement/search/combat/other mapping for the full action set. Citing it as pre-verified backing for a new, broader classification purpose is exactly the kind of prior-familiarity assertion the evidence-verification rule forbids.

4. (Non-blocking, would still need addressing on revision) Decision Drivers quotes the reference's full 9-category subgoal table (`protocol_violation`, `protocol_violation_prompt`, `travel`, `other`, `search`, `combat`, `loot`, `explore`, `movement`) and argues a coarse coverage-% metric already proved insufficient by itself. Option 2 then collapses this into 4 buckets (movement/search/combat/other), folding `protocol_violation` (the reference's "high = bad, always" pure-overhead signal), `travel`, `loot`, and `explore` all into one catch-all "other." Consequences names only a maintenance risk ("no test proving [bucket boundaries] stay correct as new action codes appear") — it never discloses that this collapse reintroduces the same diagnostic-blindness problem the ADR's own Context argues motivated building this in the first place.

Citations verified accurate (no issue): `13pynle/nle/scripts/game_log.py:220-260` (log_step's payload does include `t`, `dlvl`, `dnum`, `x`, `y`, `action` as claimed); `13pynle/CLAUDE.md:9-19` (the `goal` jq one-liner convention is exactly as described); `SKILL.md:600-620` (the `turn_log.py --breakdown` "Before descending" checklist and its subgoal/debt-direction table match verbatim); `Requirements.md` REQ-013 Notes quote ("Held back: cap 3 versus 10 for rests, and \"explore Dlvl 1 to 7 thoroughly\" (ref:76)") matches exactly; the S4/S14/S15 gate-table rows cited for "exploration and rest/search discipline" exist in `13pynle/CLAUDE.md` and match the description (S4 descent/rest HP threshold, S14/S15 search/branch-loop navigation judgment calls).

Rubric checks that passed cleanly: title framing correctly names the user ("the analyst, and secondarily the player, Claude") per this wiki's rule; no status-quo option is listed among the two Considered Options (complies with this wiki's own ADR-format rule); evidence provenance for rung 1 is satisfied — the reference's SKILL.md lessons are cited and explicitly reframed/trimmed of tmux-specific mechanics (Option 1's own "Bad" bullet names `protocol_violation_prompt` as an out-of-process concept needing trimming), combined with this project's own REQ-013/gate-table citations; no UI/mockup check applies (project has no UI surface); no Deferred recommendation is made, so the Deferred-certainty test doesn't apply; frontmatter shape matches the existing `decisions/adr-03-gate-registry.md` sibling file.

Rubric coverage: complete.
