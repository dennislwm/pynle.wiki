---
status: Rejected
date: 2026-10-03
deciders: loop-governing agent
notes: "loop: research brief from loop-inbox 2026-10-03 (operator: a model-based pre-action check is wanted, do not drop it on YAGNI or 'gates already exist' grounds, the mechanism is open, choose rules from the player's records). GATE A rounds 1 to 4 returned Revise; round 5 is under a fresh revise budget given by the operator."
---

# User (the player, Claude, and the analyst) wants breaches of rules the existing gates do not check to be caught before a batch is sent, with every refusal or flag recorded for the analyst

## Context and Problem Statement

ADR-03 turned what the player learned into a gate table and enforced the rows
code can detect. The code repo `CLAUDE.md` gate table now has 38 rows: 8
Mechanical, 2 Soft and 28 Discipline (counted by the tick from the Enforcement
column, `CLAUDE.md:40-77`). A Discipline row depends on the player applying it.

The records show five breaches that today's gates do not check in full
(locations in Decision Drivers): a melee trade with a Grey-elf from HP 39 to 17
(002:2034), a 20-turn rest at HP 17/40 in an open room that a rothe interrupted
(002:918; G4 now refuses a rest over 10 turns or with a hostile in view, so only
the low-HP, open-room part is unchecked), a sleep cast at a statue
never farlooked (002:2793), a pit dug beside a "nurse" that ended in the
Dlvl 22 death (006:2554), and a cast at a leprechaun with 318 gold carried
(007:3272). Whether the rule already held when it was broken varies. Held:
007:3272 states "S6 says drop gold first", and a vaguer S5 row ("HP critical
with a hostile adjacent") existed before 002:2034, which says "I set my exit at
HP 22" (an inference: game events carry no timestamps, and the 002:2036 hint,
"no new row", implies it). Written afterwards: S28 was filed after 006:2554, and
G4 and S30 cite 002:918 (G4's cap came from it; S30's evidence cell cites the
"002 rothe mistake"). Not checked or no row: whether S4's rest rule existed
before 002:918, and no row says to farlook before a cast.

`check_batch(pairs, obs)` is the one pre-send hook. It reads key codes,
monster description prefixes, the hunger words on screen line 23 and the
`peaceful` and `tame` prefixes (the HP-loss, `--More--` and `[yn` stops belong
to `stop_reason`, after a step), and "the driver keeps no state between calls"
(`claude_play.py:132-135`). A rule that needs anything else is not checked
today. Part of that is reading more of `obs` (carried gold, a statue or warning
glyph, a per-monster damage figure); part is history across calls (an earlier
farlook). The operator has decided that a model-based pre-action check is in
scope; what is open is the mechanism, which rules it covers, and whether it
enforces or only advises.

The player is Claude: the check would refuse or flag a batch before it is sent.
The analyst gains one record per refusal or flag (rule, probability if a model
judged), queryable in the same `jsonl` as the existing `violation` notes. Only a
flag in shadow mode (logged, batch still sent) can be compared with what
happened next; after a refusal nothing is sent, so the next step cannot show
whether the breach would have hurt.

## Decision Drivers

EVIDENCE (from `loop-discover`; the tick re-verified the items marked
"verified"):

* `nle/scripts/claude_play.py:127-174`: `check_batch` holds gates G10, G2, G3, G4/G5, G7 and G8, all reading key codes, description prefixes and the line-23 hunger words (the stop texts belong to `stop_reason`, after a step). Docstring: "Reads monster hostility from description prefixes, so it can miss while hallucinating". Verified.
* `claude_play.py:208-215`: the pre-send refusal writes `game_log.note(..., tag="violation", gate=gate, unsent=keys)`. This is the existing hook and the existing analyst record. Verified.
* `13pynle/CLAUDE.md:40-77`: 38 gate rows, 8 Mechanical, 2 Soft, 28 Discipline. Examples: S5 "A hostile adjacent and HP at or below twice its largest hit"; S28 "Starting to dig a pit or hole downward | Never start it with a monster or sensed digit within 2 squares". Verified. (The discover report said 14 Soft or Discipline rows; that count was wrong.)
* Player `mistake` notes, verbatim fragments, each located by the tick: `002_nle_daemon.jsonl:2034` "Traded melee blows with a Grey-elf (Dlvl 12, 2 weapon attacks, about 13 damage a round) from HP 39 down to 17 ... I set my exit at HP 22, but one round nearly did that"; `006_nle_daemon.jsonl:2554` "Died on Dlvl22, T2529: killed by a nurse while praying. Root cause chain: dug a pit downward while a 'nurse' (sensed as digit 3) was adjacent"; `002_nle_daemon.jsonl:2793` "Cast sleep twice at a remembered m next to the downstairs (Dlvl 17) without farlooking it first; it was a statue of a small mimic"; `002_nle_daemon.jsonl:918` "Rested with 20s at HP 17/40 in an open room ... a rothe (3 attacks, up to 14 damage per turn) arrived"; `007_nle_daemon.jsonl:3272` "cast sleep at an adjacent leprechaun with 318 gold carried (S6 says drop gold first)".
* Rule history, verified by the tick: the S5 row existed in code repo commit `5dcc8231c` as "HP critical with a hostile adjacent | Disengage or engrave Elbereth first", and the hint at `002_nle_daemon.jsonl:2036` ("Filed edit S5 ... no new row") tightened its trigger afterwards; S28 is filed at `006_nle_daemon.jsonl:2556`, after the death at :2554; the S4 and S30 evidence cells cite 002:918; the only farlook row, S25, is about ending a farlook with Esc (`CLAUDE.md:70`), so the farlook-before-cast rule exists only in the note at 002:2793.
* `include/display.h:407-429`: `glyph_is_monster` covers normal, pet, ridden and detected monsters only; `glyph_is_statue` (:417) and `glyph_is_warning` (:438) are separate macros. `_monsters` uses `glyph_is_monster` (`claude_play.py:102`), so it does not see a statue or a sensed digit today. Verified.
* The `logs` lines carry a `gold` field, so carried gold is readable without new code. Verified from the game files.
* `src/monst.c:689-691`: rothe attacks are 1d3 claw, 1d3 bite and 1d8 bite, so 14 damage at most per round, matching the player's note. Verified: a per-monster damage figure is readable from the vendored source.
* `decisions/adr-03-gate-registry.md`: Soft and Discipline rows were left because they are "not reliably detectable". That heading covers ADR-03's own S1 to S4 and the rest; the table has since grown to 28 Discipline rows (S5 onward were added after ADR-03).
* TypeSafe `https://docs.typesafe.ai/api.md`: `POST https://api.typesafe.ai/v1/systemone`, `Authorization: Bearer <API_KEY>`; request fields `state`, `model` (example `jev-latest`), `questions`; a `noul` answer is `{"type":"noul","noul":0.95}`; a `choice` answer carries `probabilities` and `confidence`. Calibration of a `noul` is not stated (the page says only that it is a number from 0 to 1). Pricing and latency are not stated in what the tick read. Offline use and any NetHack competence: UNVERIFIED. Verified by the tick.
* TypeSafe fan-out page (`docs.typesafe.ai/patterns/fan-out.md`): "All questions are evaluated in parallel, so adding more questions usually has little effect on response time." Verified by the tick; a vendor statement, not measured here. A "12.2x cheaper and 10.0x faster" figure in the discover report is unsourced (it is not on this page) and is dropped.
* `20playradar.wiki/radar/tools/JevUltrafast.md:27,31`: the Jev-based demo "depends on an external hosted model service", Assess ring, no first-person use. Verified.
* `20playradar.wiki/radar/techniques/DeterministicToolAgentPartition.md:18`: "push anything with one correct answer into a plain tool function". Verified.
* Not reached by discovery (no `WebSearch`): RL shields and action masks, LLM-as-judge products, Gymnasium and NLE docs. A grep of `claude-code-nethack` for judge, verifier, shield and guardrail found only game-strategy text; the tick did not re-run it. The brief asked for the whole category, so this is a discovery gap, not a finding. A general-purpose LLM-as-judge call is not weighed as a numbered option: it shares Option 1's hook and refusal path, but it differs in vendor, answer shape (a free-text or verbalized answer, not a typed probability), credential and data-egress consequences, and its model, calling mechanism, calibration and NetHack competence are all unchosen and unsourced. GATE B could substitute it for the vendor in Option 1; the hook, shadow mode and history input would not change.

## Considered Options

* **Option 1: a typed-judgment model gate (TypeSafe Jev, `noul` per rule).** At the tail of `check_batch`, after G8, one request carries one yes/no question per rule over the same state (key string, top and bottom screen lines, HP and max HP, gold, the descriptions `_monsters(obs)` builds). A probability at or above a threshold refuses the batch and writes a `violation` note with a gate id, the probability and the model id.
  * Good, because a `noul` is a number from 0 to 1 a threshold can act on; whether it is calibrated is unverified, so the threshold would be tuned from the logged records, not assumed.
  * Good, because several rules ride one parallel request (per the fan-out page).
  * Bad, because it adds a hosted dependency, an API key and a network call per batch; latency, pricing and NetHack competence are unverified.
  * Bad, because screen text goes to a second hosted service (the player is itself a hosted model, so this is a new party, not a first exposure), and a service failure needs a stated policy (fail open and log).
  * Bad, because the judge sees only the inputs listed above. A statue or a warning digit (the nurse) is absent from `_monsters`, so it needs the same new glyph input as Option 2; a rule that needs history (an earlier farlook) needs a history input added, such as the recent calls read from the game file.
* **Option 2: code only, a knowledge table plus rules over existing inputs.** A table of per-monster maximum damage per round built from the `ATTK` dice in `src/monst.c`, compared with HP inside `check_batch`; rules over description text, `blstats` and the logged `gold` (gold with a leprechaun, a dig with a monster or digit within 2 squares, a statue in a cast target).
  * Good, because it is deterministic, free, offline and uses the same hook and the same `violation` note.
  * Good, because the attack dice are in the vendored source (verified for the rothe).
  * Bad, because the statue and nurse-digit halves need new glyph code (`glyph_is_statue`, `glyph_is_warning`), and a damage table for every monster is unbuilt (only the rothe was checked).
  * Bad, because a dice-only table undercounts weapon users: the Grey-elf is a single `ATTK(AT_WEAP, AD_PHYS, 2, 4)` (`src/monst.c:2161-2163`, so 8 at most from the dice), and weapon damage comes on top. The player's note says "2 weapon attacks, about 13 damage a round"; the source shows one attack. Which is right, and what the table would hold for elves and soldiers, is unverified.
  * Bad, because history rules ("was this letter farlooked") need state, and the driver keeps none between calls; the per-game file or a new store would have to hold it.
  * Bad, because each rule is hand-coded, and a description prefix is suppressed while hallucinating (ADR-03's own caveat).
* **Option 3: Options 1 and 2 in sequence (a sequencing, not a third mechanism).** Option 2 first for the rules code can read; Option 1 added, in shadow mode, for the rules it cannot.
  * Good, because the cheap, deterministic part ships first and the model's value is measured on logged flags before it can refuse anything.
  * Bad, because it carries both mechanisms to test and keep in step with the gate table, and `check_batch` has no log-only return today, so shadow mode needs a new return shape.

## Decision Outcome

Rejected at GATE B, 2026-10-03 (operator): superseded by an advisor direction, in which the model reads the game state before the player sends a key and advises the next move instead of refusing a batch. The record was not judged on its merits. GATE A had passed on round 5. It is kept as the record of the refusal-gate idea; Option 2 (code gates) stays a valid answer to rule breaches. No option was chosen.

Candidate rules, chosen by the discover agent from the records and open for GATE B (the operator asked that none be fixed in advance):

* J1 (from S5): continuing melee or digging with a hostile adjacent while HP is at or below twice that monster's largest hit (S5's wording; the maximum round, such as the rothe's 14, is a variant and not the same number).
* J3 (from S30): a rest at HP below 70 percent away from the upstairs or a dead end. G4 already refuses a rest over 10 turns or with a hostile in view, so only the low-HP, location part is open; whether code can read "the upstairs or a dead end" is unverified (the `paths:` hint in `print_screen` computes dead ends, not checked for this use).
* J2 (from S28 and S6, and the farlook-first rule that exists only in the player's note 002:2793, not in the gate table): a dig, cast or throw whose target is a statue, a nurse, a leprechaun while gold is carried, or a letter never farlooked.

Loop recommendation, by the ponytail ladder (code and native before a model), without dismissing the operator's decision. What each option needs, as verified:

* Option 2 covers the gold half of J2 with no new input. J1 needs a damage table for every monster, and a dice-only table undercounts weapon users such as the Grey-elf that motivated J1, so "Option 2 covers J1" is not shown. J3 needs a location check not verified to be code-readable. The statue and nurse-digit halves of J2 need new glyph code, and so does Option 1.
* The farlook rule needs history that neither option has as drafted. Option 1 can take it as an extra input; Option 2 needs a stored set. Without that, the farlook rule is unaddressed by both.

So the recommendation is Option 3 (Options 1 and 2 in sequence): Option 2 first for the gold and dig halves of J2 (with the new glyph code), and for J1 and J3 only if their open points above are settled, and Option 1 for what a table cannot express, with the history input as part of Option 1 (such as the recent calls read from the game file), run first in shadow mode (log the probability, do not refuse) until a threshold is set from the logged outcomes. GATE B may pick either option alone.

Review plan: realize through a filed REQ after GATE B. Review after the next two games. Compare each shadow-mode flag with the next step's HP change (a refusal cannot be compared, because nothing is sent after it); revise or retire a rule whose flags do not track outcomes.

## Consequences

* Good, because a refused batch is stopped before a key is sent, on the same path and note shape as the `check_batch` gates (G2 to G10; G9 is `reset_refusal`, and G11 and G12 are notes written elsewhere).
* Good, because each refusal or flag is one row the analyst can query, and a shadow-mode flag can be compared with the next step's HP change, so the gap against the Discipline rows (and, for Option 1, the judge's calibration) becomes a query.
* Bad, because shadow mode (log, then send) needs a log-only return that `check_batch` does not have today.
* Bad, because Option 1 puts a second hosted service in the player's loop: unmeasured latency on each batch, an API key, and screen text sent to it (the loop's own Boundaries escalate external service credential use).
* Bad, because no labelled screens exist: the `logs` lines hold no screens (the `death` event keeps one full screen, REQ-007) and only the notes are positives, so any threshold is a guess until shadow data exists.
* Bad, because Option 3 has two mechanisms to test and keep in step with the gate table.
* Not verified: model latency, pricing, NetHack competence, whether the damage table scales to all monsters (only the rothe was checked, and a dice-only table undercounts weapon users), and whether code can read "the upstairs or a dead end" for J3.

### Open points for GATE B

1. **The operator's decision against the recommendation.** The operator said a model-based check is wanted and not to dismiss it; the ladder says code first. Three ways to settle it: (a) Option 1 now; (b) Option 2 now, with Option 1 deferred to `Deferred.md` under an add-when trigger, proposed as "Add when: after two games with Option 2's gates in place, the notes still show breaches of rules those gates cannot read (history or intent)"; (c) Option 3, the recommendation, with Option 1 in shadow mode. The operator's call.
2. **Enforce or advise.** Refuse at a threshold, or log only until calibrated. The recommendation is to log first.
3. **External service.** Authorize sending screen text to a hosted service and holding an API key. `docs.typesafe.ai` is also absent from the `WebFetch` allow-list in `.claude/settings.json` (only github.com, pypi.org and gymnasium.farama.org are listed, `settings.json:52-54`, verified); the loop does not edit `settings.json`, so this is surfaced, not changed.
4. **Rules and threshold.** J1, J2 and J3 are the discover agent's choice from the records (J3 added in round 5 when J1's resting arm was found to overlap G4), not the operator's. The discover report's starting threshold of 0.8 is a placeholder with no evidence behind it; under the shadow-mode recommendation no threshold is needed until logged outcomes exist.

## Gate A Notes

GATE A round 5: Pass (rounds 1 to 4 returned Revise). Non-blocking notes for the REQ author, not edited into the record above:

1. The gold half of J2 needs no new observation field, but `check_batch` parses only a move or `F` target (`_first_target`, `claude_play.py:113-124`); detecting a cast or throw aimed at a leprechaun is new key-parsing code.
2. S30's evidence cell cites the incident as "002 rothe mistake", not as 002:918; the content matches.
3. The `check_batch` gates are G2, G3, G4, G5, G7, G8 and G10; G9 is `reset_refusal`, and G11 and G12 are notes written elsewhere.
4. `log_step` also writes a `level` event carrying a full screen (`game_log.py:253-254`), besides the `death` event.
5. Under open point 1(b) (Option 2 alone) there is no shadow mode, so the review plan reduces to counting refusals.
6. J1's "digging" and J2's "a dig whose target is a nurse" overlap S28, which is a proximity condition and has no target; tighten when the REQ is filed.
