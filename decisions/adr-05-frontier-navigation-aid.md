---
status: Accepted
date: 2026-09-25
deciders: loop-governing agent
notes: "loop: discover, dispatch rung c (no Proposed/Approved record, no loop-surfaced Open REQ; checked against Rejected adr-04, a different pain point). GATE B 2026-09-26: Option 1 approved for implementation. GATE C 2026-09-26: Pass, first round -- see REQ-019."
---

# User (the player, Claude) wants a computed navigation aid -- the nearest unexplored direction and the nearest safe dead end -- so moving through a level doesn't require re-deriving frontier locations or retreat routes from a raw ASCII screen by eye on every move

## Context and Problem Statement

`claude_play.print_screen` (`13pynle/nle/scripts/claude_play.py:230-237`)
today only prints the raw screen and writes the HTML view (REQ-015); no
player-facing navigation line exists anywhere in the repo. A grep for
`coverage|frontier|explor` across `13pynle`'s `.py` files finds three
non-comparison hits, none of them player-facing: an "explored dungeon"
comment in `nle/nethack/actions.py:139`, NLE's own RL reward-shaping
`dungeon_explored` glyph-count mechanism in `nle/env/tasks.py:258-282`, and
an unrelated `sphinx.ext.coverage` docs setting in
`doc/nle/source/conf.py:39`. The player derives "where is unexplored" by
eye from the raw map on every move.

This project's own game 006 hit the resulting blind spot directly: an
`insight` note in `13pynle/game_state/006_nle_daemon.jsonl:2000` records "Dlvl
11 is a dense maze of small enclosed rooms connected by many dead-end
corridors; several dead ends needed 5-10 searches to reveal a hidden
passage ... No downstairs found yet after extensive exploration this
session." The reference repo built exactly this capability after hitting
the same wall: `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:44-77`
gates every move on reading a computed `far:`/`frontier:`/`paths:` line,
and falls back to a whole-map scan (`frontier_scan.py`, `SKILL.md:339-405`)
when the locally visible box is fully enclosed.

Checked against `decisions/`: `adr-04-turn-classification-breakdown.md`
(Rejected) covers a different pain point -- aggregating a game's
already-taken turns into subgoal buckets for post-hoc review, from the
action log. This candidate is a real-time, pre-move aid built from map
glyph data, consumed before a move rather than after a level; different
mechanism, different data source, no re-derivation of the rejected record.

## Decision Drivers

Carried verbatim from `loop-discover`:

* `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:44-77` -- Checklist rows "Before any move" / "After any move" / "Stuck exploring" gate every move on reading a computed `far:`/`frontier:`/`paths:` line (Procedure 2/3) or, when the local box is fully enclosed, running `frontier_scan.py` for a whole-map scan (rung 5, `SKILL.md:339-405`, `356-404`).
* `claude-code-nethack/docs/frontier-detection-algorithms.md:9-28` -- verified: `frontier_scan.py` classifies every passable tile into 3 buckets (blank-adjacent, dead-end even with zero blank neighbors, revealed-but-unwalked fork) and sorts by distance; a real, iterated design with two documented false-positive/false-negative bugs already found and fixed (`:48-59`), not a one-off script.
* `claude-code-nethack/docs/frontier-detection-algorithms.md:32-46` -- a table of further algorithms considered (min-frontier-size filtering, reachability-BFS, utility ranking, BotHack's sealed-void fallback), each rated for cost/effort/independence.
* `13pynle/nle/scripts/game_log.py:52-58` (`screen_line`/`screen`) and `:238-243` (`_bl` reading `NLE_BL_X`/`NLE_BL_Y`) -- verified: pynle already has the raw substrate this needs (`obs["tty_chars"]` as the map, `blstats` X/Y as position), with no screen-scraping step required at all -- simpler than the reference's own tmux-pane-parsing path, since NLE hands the structured array directly.
* `13pynle/nle/scripts/claude_play.py:230-237` (`print_screen`) -- verified: today it only prints the raw screen and writes the HTML view; no computed navigation line of any kind exists in the repo.
* `13pynle/game_state/006_nle_daemon.jsonl:2000` (this session's own game, read directly): the `insight` note quoted above -- pynle's own player hitting the exact blind spot the reference built `frontier_scan.py`/`cursor_probe.py` to solve, independent of the reference's own evidence.
* `13pynle/game_state/001_nle_daemon.jsonl` hint and `004_nle_daemon.jsonl` hint (Dlvl 3, 7, 8), read directly, independent games, same technique: "search from the middle of the wall that faces the largest unexplored region," found 6 hidden doors this way in game 004 alone. This is a directional/quadrant judgment over an area, not a nearest-single-tile lookup -- the same shape of need the reference's `directional_coverage`/"least explored: N,S,E,W" ranking (`cursor_probe.py:576-659`) was built to answer, distinct from `frontier:`'s nearest-point answer. Confirms the need recurs across two separate games, independent of game 006.
* `13pynle/game_state/002_nle_daemon.jsonl` mistake and its `hint` (draft row S24), read directly: rested with a 20-turn batch at HP 17/40 in an open room on Dlvl 8; a rothe arrived, HP fell to 6, cost 2 of 3 healing potions. The player's own rule afterward: "Rest only on the upstairs or in a dead-end." This is a per-direction safe-retreat question (which way is a dead end or choke point), not an exploration question -- the same shape of need the reference's per-direction `paths:` line (`cursor_probe.py:391-397`, `409-416`) answers. It does not duplicate the gate registry's G4 (ADR-03), which refuses an unsafe rest/search batch outright but names no safe direction to move to instead; `paths:` would be the steering to the gate's brake.

## Considered Options

Two genuinely different mechanisms, matching the reference's own two-tier
design (`SKILL.md` Procedure 3 vs. rung 5): an incremental local hint and
an on-demand full scan.

### Option 1: port the per-move incremental hint (`cursor_probe.py`'s `far:`/`new:`/`frontier:`/`paths:`/`least_explored:` lines)

Appended to `print_screen`'s output every call: a local BFS/count over the
already-known map (`tty_chars`, hero position from `blstats`), a diff
against the previous frame for tiles revealed this move (`new:`), a
per-direction escape/dead-end line (`paths:`), plus a directional/quadrant
coverage ranking over the same known map (`least_explored:`), recomputed
on every move at near-zero cost.

* Good, because it answers the common case -- which direction has open
  floor, and where the nearest already-visible unexplored edge is from the
  current tile -- for the cost of one function call already on the hot
  path (`print_screen` runs after every step).
* Good, because it needs no new Makefile target or invocation step; it is
  always on.
* Good, because it automates the exact manual technique the player already
  applies by eye ("search the wall facing the largest unexplored region,"
  001/004 evidence) instead of leaving it as a Discipline-tier habit.
* Good, because `new:` is a one-frame diff (cheapest of the four lines) and
  surfaces a perishable reveal -- something the current move exposed that
  the player could otherwise miss for good, per the reference's own
  checklist ("check `new:` first").
* Good, because `paths:` answers a distinct question the gate registry
  (ADR-03) does not: G4 refuses an unsafe rest/search batch but names no
  safe direction; `paths:` names the nearest dead end or choke point
  (S24 evidence, `002_nle_daemon.jsonl`), complementing rather than
  duplicating the gate's refusal.
* Bad, because it is structurally local: when the visible box is fully
  enclosed (game 006's dense-maze case), a local BFS has nothing to point
  at -- it cannot answer "where is the level's unexplored area" once
  nothing unexplored is in view.

### Option 2: port the whole-map scan (`frontier_scan.py`'s blank-adjacent / dead-end / revealed-but-unwalked-fork classification)

A Makefile-invoked script over the daemon's known-terrain glyphs
(persisted per game, or read fresh from the current observation), sorted
by distance, `SEARCH_EXHAUSTED` tiles demoted not dropped.

* Good, because it solves the case Option 1 structurally cannot: a fully
  enclosed local box with no answer to "where next" (game 006's exact
  incident).
* Good, because it is the reference's own adjudicated fallback tier, with
  two already-fixed classification bugs behind it -- not a first attempt.
* Bad, because it does not address the retreat/dead-end half of the
  problem statement at all (S24 evidence, `002_nle_daemon.jsonl`): a
  whole-map scan finds unexplored candidates, not the nearest safe
  choke point from the hero's current square. That gap stays Option 1's
  (`paths:`) regardless of whether Option 2 is ever built.
* Bad, because it is a new script and a new Makefile target, run
  on-demand rather than always-on; the player must remember to invoke it
  when stuck, the same Discipline-tier risk this wiki's other Option-C1
  procedures already carry (ADR-03).
* Open question, not yet a cost either way: whether a whole-map scan needs
  new persisted terrain state. `NLEDaemon` (`nle_daemon.py:103-248`) caches
  only `self.obs`, overwritten on every `step`/`reset`/`status` via
  `_update` (`:242-248`) -- confirmed the daemon wrapper accumulates no
  terrain of its own. What is unverified is whether NetHack's own
  remembered-map display (previously seen, currently out-of-view tiles
  staying drawn) already carries that history inside a single
  `tty_chars`/`glyphs` observation, which would make new persistence
  unnecessary. Needs a real-daemon probe (walk out of an explored room,
  read `tty_chars`) before Option 2 is built, not before this record is
  decided.

## Decision Outcome

Recommended: build Option 1 first -- it is the lower-cost mechanism (no
new file, no new invocation step, already on the hot path) and answers the
common per-move case. It does not solve game 006's enclosed-maze incident
by itself. Option 2 is not dropped: it is the documented fallback for
exactly that case, deferred to `Deferred.md` with an add-when trigger
(the local hint returns no candidate on 3 or more consecutive moves,
signaling an enclosed box) rather than built speculatively now, per this
wiki's own placement ladder (correct but not ready to build). This mirrors
the reference's own two-tier design rather than skipping the tier that
actually fired in game 006.

GATE B: Option 1 approved. GATE C: Pass, first round -- see REQ-019.

### Consequences

* Good, because the player gets a per-move navigation line for the common
  case with no new invocation step to remember.
* Good, because the enclosed-box case is not silently dropped -- it is
  named as a deferred fallback with a concrete trigger, not lost.
* Bad, because Option 1 alone leaves game 006's exact incident
  unaddressed until the trigger fires and Option 2 is built; the analyst
  should expect that gap on the next dense-maze level.
* Bad, because "no candidate on 3 or more consecutive moves" as the
  Option-2 trigger is an estimate, not measured against a real enclosed-box
  session; it may need tuning once Option 1 ships and is observed live.
* Bad, because Option 1's five lines are not equal under
  `13pynle/CLAUDE.md`'s own filing rule (line 77: a row only for a rule
  with a required action). `far:`, `new:`, and `frontier:` are facts, the
  same category as the raw screen text -- a README mention covers them.
  `least_explored:` and `paths:` each pair with a stated required action
  (act on the ranking; rest only in a dead end) and each need a new
  Discipline row, Category Navigation, next unused Id. `paths:` would
  strengthen S4's own cited evidence (`002:918`, the rothe incident), though
  S4's trigger text ("before `>`") is narrower than that incident and is a
  pre-existing mismatch, unrelated to this ADR.
