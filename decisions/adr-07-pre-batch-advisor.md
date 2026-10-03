---
status: Approved
date: 2026-10-03
deciders: loop-governing agent
notes: "loop: research brief from loop-inbox 2026-10-03 (operator: a model-based advisor that tells the player what to do next as a probability-weighted choice; advises, never refuses; supersedes ADR-06; do not drop on YAGNI grounds; mechanism open). Drafted from loop-discover's report; claims not marked verified below are design proposals."
---

# User (the player, Claude, and the analyst) wants, before each batch in a dangerous moment, a ranked and probability-weighted suggestion of what to do next, recorded with how it turned out, so a hard-to-read situation is not decided by in-the-moment re-derivation and the analyst can check whether the advice was right

## Context and Problem Statement

In the game 006 death the player chose among about five action types over eight
turns (dig, melee, zap, retreat, pray). Each choice was made
in-context and none was scored. ADR-06 (Rejected as superseded) was a refusal
gate; its own unaddressed limit was that a refusal leaves no outcome to compare.
An advisor never refuses, so the batch is sent either way and the outcome
exists.

`check_batch(pairs, obs)` is the one pre-send hook. It keeps no state between
calls (`claude_play.py:132-135`) and records only a `violation` note (`:208-215`).
Today only refusals and stops are recorded, so the analyst cannot ask whether a
choice was good.

Scope: advise only. No refusal path. The advice is one note per call.

## Decision Drivers

EVIDENCE (carried verbatim from loop-discover):

- `game_state/006_nle_daemon.jsonl:2524-2543`: HP trace at the 006 death: 43,
  37, 38, 33, 30, 23, 23, 13, 13, 2. Messages in order: "You continue digging
  downward. The nurse hits!" (:2524), "You are still in a pit." (:2525), "You
  miss the nurse." (:2530), "The magic missile misses the nurse." (:2533),
  "Nothing happens." (:2538), "You are still in a pit." (:2542), "The nurse
  hits!" at HP 2 (:2543), then the pray calls (:2545-2550).
- `006_nle_daemon.jsonl:2554`: "prayed only at HP2 ... likely still on cooldown
  from the Dlvl20 prayer at T2317". `:2555`: "2 ruby potions, a pink potion, a
  bubbly potion, 2 unidentified scrolls ... all still unidentified and untried".
- `006:2416`: a rope golem took HP from 58 to 11; the file says "S5
  disengage-or-Elbereth threshold (2x largest hit) undersells cumulative
  grapple+choke damage per turn".
- `006:2210`: a giant spider took HP from 52 to 17 with the wrong weapon wielded.
- `007_nle_daemon.jsonl:3450-3451`: the Dlvl 7 death after a 16-key navigation
  batch ("exit in reach: yes, one step west"). No hostile was adjacent, so this
  supports S31 (a Discipline row), not the advisor; kept for context only.
- `nle/scripts/claude_play.py:127-174` (`check_batch`) is the one pre-send hook;
  `:208-215` records a `violation` note; `:132-135` no state between calls.
- `CLAUDE.md:50` (S5), `:75` (S30), `:76` (S31) are Discipline rows an advisor
  would sit beside; they depend on the player applying them every time.
- `claude-code-nethack/.claude/skills/nethack-navigation/SKILL.md:457-526` is a
  hostility check, special-handling rules, a batching rule and an
  Elbereth-before-pray step (not an ordered action set); `:66-74` gate rows.
- `https://docs.typesafe.ai/api.md`: request fields `state`, `model`,
  `questions`; a choice answer has `choice`, `probabilities` (map option to
  probability) and `confidence`. Latency and pricing are not stated.
- `decisions/adr-06-pre-action-judge.md`: Rejected at GATE B as superseded, not
  on merit.

Not verified this tick: how many dangerous situations the eight game files
contain (matters for Option 3); TypeSafe NetHack competence, latency and price;
RL action masks, utility selection and value estimates are cited as the
category, not as sources read.

Candidate supply (shared by all options): code builds a fixed class set from the
first key of an action: `melee` (F, or a move into an adjacent hostile via
`_first_target`), `rest` (digit count, `s`, `.`), `move` (any other direction;
retreat versus explore is geometry and is NOT separated), `item` (the apply,
quaff, read, zap, cast and throw keys), `engrave` (E, the Elbereth case) and
`pray`. The class map is NEW code: the driver today classifies only TURN_KEYS,
DIRECTIONS, digits and F (`claude_play.py:40-51`, `:149-173`), so the REQ must
write it and verify each key against the key vocabulary the driver sends.
Anything else is `other`. `item` is coarse on purpose: it cannot say dig versus
zap versus quaff, so the 006 sequence (apply to dig, zap) lands in `item`, not
in `unclassified`. The model never invents candidates.

Inputs are limited to what code can read (GATE A round 1 found `blstats` has no
trap field, `inv_strs` shows no wand charge count, and `claude_play.py` has no
per-monster damage table; so pit, empty-wand and max-damage inputs are
DROPPED, not assumed): `hp` and `hpmax` from `blstats` (`claude_play.py:82`,
`game_log.py:35`), count of adjacent hostiles from `_monsters()`
(`claude_play.py:94-106`), whether `inv_strs` and `inv_oclasses` hold any
usable item (`nle_daemon.py:27-29`; this gates the `item` class so it is not
advised with nothing to use), and the last prayer turn, from the `msg` field
of the jsonl `logs` lines ("You begin praying", 006:2412 and :2550). History
across calls therefore comes from a scan of the game's own jsonl (ADR-02), not
a new persistent field. Whether a prayer mask is wanted at all is left to GATE B,
since a wrong mask removes the last-resort action (006:2554 states the cooldown
only as the player's own estimate, "cooldown is ~1000"). Limit: the distribution
is a lookup over these few scalars, so the 006 pit case gets the same advice as
any one-adjacent-hostile case.

Trigger ("dangerous moment"): derived at runtime, `hp/hpmax` under 0.5 or at
least one adjacent hostile; the exact thresholds are an implementation choice
for the REQ, not fixed here. Outside the trigger no advice is written.

Trigger volume: the trigger can fire on nearly every call near a monster, so
expect about one `advice` note per such call; the REQ may cap it to one per game
turn.

Delivery and timing: the advice is computed from the POST-step obs of call N and
printed beside `nav_hints` in `print_screen` (`claude_play.py:390-400`), as
advice for call N+1. It is written as one `advice` note. Call N+1's keys are
paired with that note by the call sequence: the next call after an `advice` note
is the one judged. It is not computed in `check_batch` before the keys of the
same call, because that hook sees the pre-step state the player has already
decided on.

Judging afterwards (Option 1): no probability-of-outcome model. For each advice,
record the class distribution, the class of call N+1's first action (the map
above), and the HP change over the next 5 game turns from the `logs` lines (`t`,
`hp`, `hpmax`). The analyst compares realized HP change per followed class. This
is a record, not a proof the advice was best: the counterfactual is never
observed, a prayer or heal inside the window confounds the HP change, the death
line has `t` 0 (006:2551) so a window ending in death is open-ended, and the
player picks `melee` when healthy, which is selection bias. A Brier score needs a
stated outcome probability, which only Options 2 and 3 produce. The upgrade
trigger for Option 2 is therefore the analyst reading this record after
implementation, at which point a new ADR would be proposed; it is not a computed
threshold. A refused or stopped call N+1 yields no `logs` lines, so its advice
is unjudged. The jsonl `action` field is an index into `nethack.ACTIONS`, so the
REQ reverse-maps it (`nethack.ACTIONS[index]` gives the key code; `ACTION_INDEX`
at `claude_play.py:53` maps the other way, code to index) and states where
the note is written, since `print_screen` is print-only today and `--reset` also
calls it.

## Considered Options

### Option 1: Code-only utility scorer (softmax over the masked menu)

Weights from HP ratio, adjacent hostile count and prayer cooldown, in the style
of the sibling's gate rows (`SKILL.md:66-74`; the `:457-526` span holds a
hostility check, special-handling rules, a batching rule and an Elbereth-before-
pray step, not an ordered action set). A flat distribution
(options within a small margin) gives the "several advices" case. Deterministic,
free, offline, sits next to `check_batch`. Limit: weights are hand-set.

### Option 2: Typed-judgment model (TypeSafe Jev)

One `choice` question over the code-built menu per advice call. Covers
situations no hand rule anticipated (a nurse that is not a threat until
hostile). Cost: hosted API key, a network call per advice, unstated latency and
pricing, plus a new runtime dependency. The options go in a `criteria` map per
the docs; verify before implementation. Not chosen first: it adds a key,
network and cost for a case the masked-menu scorer covers without them, though
the operator asked for a "model-based" advisor, so this is the upgrade path if
Option 1's record shows hand weights do poorly.

### Option 3: Empirical value table from the player's own logs

Per (situation bucket, action class), average HP change over the next 5 turns
from the eight game files. Learns what Option 1 hand-sets. Risk: dangerous
buckets may be sparse (not counted; settling it is a cheap count). It reuses
Option 1's menu and trigger, so it is a refinement, not an independent start.

## Decision Outcome

Approved at GATE B (operator, 2026-10-03): Option 2 (TypeSafe Jev), chosen over
the loop's proposed Option 1. The operator asked for a model-based advisor and
this takes it directly. GATE A graded the record with Option 1 as the proposed
mechanism; Option 2's wiring was not graded in detail, so these are open design
points for the REQ and its GATE C, not settled here:

- the state sent to the API (whether `screen_descriptions` is included);
- the API key source (an environment variable is a proposal) and a timeout;
- the failure path when the call fails or the key is missing: skip the line, or
  fall back to a local scorer (Option 1 as fallback is a proposal);
- the HTTP client (stdlib `urllib` versus a vendor client, unconfirmed), and the
  API request shape beyond the confirmed field names;
- tests must not call the network; the call is stubbed;
- the loop's `WebFetch` allow-list lacks `docs.typesafe.ai`, and any real call
  from the loop is an external network call that Boundaries says escalates, so
  the loop does not make real API calls; a human supplies the key and runs one.

The advice and its 5-turn outcome are written as one note per call, as in
Judging afterwards, so Option 3 can later learn from the notes.

## Consequences

- One new note type (`advice`) in the per-game jsonl (ADR-02 shape); outcome is
  computed from existing `logs` lines, so no new persistent field beyond the
  note.
- The Discipline rows S5, S30, S31 stay; the advisor does not enforce or replace
  them, it adds a suggestion beside them.
- Hand-set weights can be wrong; the HP-change-per-class record is how the
  analyst finds out, with the confounds listed under Judging afterwards.
- The advisor likely would not have changed the 006 death itself (the pit is
  unreadable); the case for it is the record it produces.
- The `item` and `move` classes are coarse; the advice cannot separate dig from
  zap or retreat from explore.
- Option 2 would need a key and a new network allow-list entry, a human action.

## Gate A Findings

Round 1: Revise (3 blocking, addressed). Round 2: Revise (3 blocking, below,
addressed under a fresh operator-given budget). Round 3: Pass, 8 non-blocking
notes, the cheap ones applied; parked as Proposed at GATE B.

Round 2 blocking findings (closed in round 3):

1. The "key-to-class map for keys the driver already classifies" overstates the
   code. The driver classifies only TURN_KEYS, DIRECTIONS, digits and F
   (`claude_play.py:40-51`, `:149-173`). Only melee-into-monster and rest/search
   are derivable; retreat is geometry; pray, zap, apply, quaff and Elbereth are
   unclassified. The class map is new code, and most of the 006 actions (dig via
   apply, zap, pray) would land in `unclassified`, leaving the judging record
   mostly blank for the motivating case. The "multi-call keys span calls" claim
   is unverified (G8 comment `:167-169` says one action is several keys in one
   call).
2. Stale Brier references: Decision Outcome ("if hand weights prove miscalibrated
   by the Brier score") and Consequences ("the Brier score is how the analyst
   finds out") contradict the revised judging; Option 1 has no calibration
   measure, so the Option 2 upgrade trigger is undefined.
3. Delivery timing contradicts "before each batch": printing in the step result
   shows advice after keys are sent. It must be computed from the post-step obs
   (e.g. printed beside `nav_hints` in `print_screen`, `claude_play.py:390-400`)
   as advice for the next call, with a stated pairing of the next call's keys to
   that advice.

Non-blocking: menu mask inputs unnamed (`inv_strs`, `inv_oclasses` are in obs,
`nle_daemon.py:27-29`; as written the distribution is a lookup over three
scalars, so the 006 pit case gets the same advice as any one-adjacent-hostile
case); Decision Drivers says S5/S30/S31 are "replaced" but Consequences says
they stay; judging edge cases (death line has t=0 at 006:2551, prayer or healing
confounds the 5-turn window, selection bias); trigger fires on nearly every call
near a monster, so state the volume or a cap; the 006:2416 quote is a paraphrase
(file text: "S5 disengage-or-Elbereth threshold (2x largest hit) undersells
cumulative grapple+choke damage per turn"); count Option 3's dangerous buckets
across the eight game files; name the prayer-scan source (the `msg` field,
"You begin praying", 006:2412 and :2550).

Rubric coverage: complete.
