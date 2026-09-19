---
status: Accepted
date: 2026-09-19
deciders: loop-governing agent
notes: "loop: research brief from loop-inbox 2026-09-19 (operator: the reference is a starting point, not a limit; three decisions: where mechanical gates live, where the table lives, how invariants are extracted after each game)"
---

# User (the player, Claude) wants what each game teaches turned into gate rows, with the ones code can detect enforced by the driver, so a mistake made once is not made again

## Context and Problem Statement

The player learns rules from its own games and reads them back at the start of
each session (`13pynle/CLAUDE.md:9-12`). A rule that lives only in those notes
did not hold: game 002 line 296 records "Stepped onto a human corpse lying with
items ... caught in a bear trap ... The rule was already in my notes and I did
not apply it", the same rule game 001 recorded at line 8. Game 001 ended in a
death its own record marks `"preventable":true` (line 11), from a key batch
sent next to a peaceful guard (line 10).

ADR-02 recorded games and took detection only as far as logging needed it
(its rejected Option 1 called a batch into a prompt "Enough for logging, not
enforcement"; the caller-side Option 2 was chosen). Today the driver
stops a batch only after a step, on HP loss, `--More--`, the text `[yn`, or a
hunger word (`nle/scripts/claude_play.py:48-64`), only while keys remain
(`:80`), and checks nothing when a call starts (`:127-128`).

The operator's brief makes the reference a starting point, not a limit: this
record may add gates and steps the game records justify, each with its
evidence and its enforcement tier.

## Decision Drivers

Carried from `loop-discover`; the loop re-read the ones marked (checked) at
drafting. Line numbers of game 001 are those of the converted file
(`13pynle/game_state/001_nle_daemon.jsonl`).

### Game records

* 001:3 (mistake, severity 5): "Never use F on a square unless the target is confirmed hostile by farlook ..."
* 001:4 (mistake): "Check the top line for 'Where do you want to travel to?' before sending cursor hotkeys (d o m < > _)".
* 001:5 (mistake): "Fainted from hunger while batch-searching ... Ran 300-search batches and only watched HP".
* 001:6 (mistake): "Bumped into the shopkeeper: 'Really attack Kabalebo?' ... Answered n by luck".
* 001:7 (mistake): gas spore taken for a floating eye; "Always farlook (;m. ) any e, F, or unfamiliar letter before moving adjacent".
* 001:8 (mistake): rolling boulder traps; "An orc/human corpse lying with weapons ... is a trap victim: do not step on it".
* 001:10 (mistake, fatal): "Sent a batch of keys 'sy' repeatedly while a guard was adjacent ... The next batch key y then answered YES", rule "Send one key per call whenever a peaceful ... is within 2 squares".
* 001:11 (death, `"preventable":true`). 001:33 (insight): a 300-search batch took HP down to 2. 001:24 and 001:33: 20-25 searches per spot, "batches of 20-40 searches are enough between checks". 001:37 (hint): HP above 70 percent and hunger clear before descending.
* 002:295 and 002:296 (checked): 295 is a driver `violation` stop (HP loss, unsent `,`); 296 is the repeated corpse rule. Game 002 is a live file; at GATE A it had 921 lines, 5 `violation` notes, 2 `mistake` notes and no death event (checked with `grep -c`).
* 002:918 (checked): the player rested with `20s` at HP 17/40; a rothe took HP to 6 (the record does not show whether it was in view; 002:893 shows an earlier "You stop searching" interrupt at t=907, whose cause is unverified against source) and cost two healing potions. Its own lesson says 5 to 10 turns.

### Code

* `nle/scripts/claude_play.py:48-64` (checked) `stop_reason`; `:67-92` (checked) `run_keys`, stopping only `if reason and i + 1 < len(pairs)` (`:80`) and writing tag `violation`; `:127-128` (checked) `daemon.status()` then `run_keys(daemon, argv[0])`.
* `nle/scripts/nle_daemon.py:19-35` `DEFAULT_OBSERVATION_KEYS` include `glyphs`, `screen_descriptions`, `blstats`, `misc`, `tty_chars`; `step(self, action)` carries one action (`nle_daemon.py:211-212`), so the daemon cannot see a batch.
* `nle/scripts/game_log.py:150-175` `log_step` writes `action` and `prompt` (`misc[0]` or `misc[1]`) per step; `:81-89` `current_game(pipe_dir)`.
* `win/rl/winrl.cc:508-511` (checked) fills `screen_descriptions` per map cell from `do_screen_description`; `src/pager.c:283-297` (checked) prefixes the description with "tame " or "peaceful " when the player is not hallucinating (and "tail of" for a long worm's tail). Verified by reading source, not by running a game. The description names only the top thing in a cell.
* `nle/nethack/actions.py` (checked): `WAIT = ord(".")` (`:86`), `SEARCH = ord("s")` (`:155`), `FIGHT = ord("F")` (`:119`), compass keys `y` (`:47`) and shift-run `Y` (`:71`). A gate counts by key code in `parse_keys` pairs before indices are looked up. `number_pad` is not set (`nle/nethack/nethack.py:63-78`), so digits are NetHack count prefixes: `20s` parses to the pairs `2`, `0`, `s`, and a gate must read the count (`300s` is the 001:5 shape), not count `s` keys.
* `screen_descriptions` is (21, 79, 80) uint8, NUL-padded, empty cells "" (`pynethack.cc:247`, `winrl.cc:510-514`); the hero's cell is `descr[blstats_Y][blstats_X]` (`winrl.cc:365, 494, 535`) and reads "human monk called Agent", unprefixed (`pager.c:93-96, 412-417`), so any monster gate must skip it. `nethack.glyph_is_monster` (`pynethack.cc:762`) separates monster cells from terrain and objects.
* `win/rl/winrl.cc:289-292`: `misc[0]`, `misc[1]`, `misc[2]` are `in_yn_function`, `in_getlin`, `xwaitingforspace`.

### Reference (`claude-code-nethack`)

* `run:200-210` pending prompt logged as `protocol_violation`; `run:218-223` `>` refused unless `NETHACK_CHECKLIST_DONE=1`; `run:251-254` cap of 3 rest/search per call; `run:261-264` refusal while a hostile is alive; `run:265-276` a streak reset by a monster look.
* `.claude/skills/nethack-navigation/SKILL.md:24-82` the checklist table (columns Category, Trigger, Required action, Section, Enforcement: Mechanical, Soft, Discipline); `:690-747` "Upon death" (capture the fatal sequence, classify process gap against coverage gap, escape-route and unused-resources checks, 5 whys, the smallest edit to the existing rule).
* Reference mechanics that exist only because it is out-of-process (state files for a fresh process per call, auto-Space, `/ m` text parsing, the tmux reroll stat gate) have no pynle problem and are dropped.

## Considered Options

Three decision points, each with two real options. They are coupled by one
idea, a registry of rows with an enforcement tier, so one record decides them.

### Decision point (a): where mechanical gates live

* **Option A1: a pre-send check in `claude_play.py`.** Before the first `daemon.step` in `run_keys`, over the `parse_keys` pairs and the current `daemon.obs` (already refreshed at `:127`). A refusal happens before any key is sent and is recorded with `game_log.note(tag="violation")`.
  * Good, because the driver is the only place that sees the whole batch.
  * Good, because hostile, peaceful and prompt state come from the current observation, so no state file survives between calls.
  * Bad, because only the saved driver is covered; a future driver must call the same check.
* **Option A2: a check inside `NLEDaemon._run`.**
  * Good, because it would cover any driver and keep a counter in the persistent process.
  * Good, because per-action rules (G5, G7) are expressible there.
  * Bad, because `step` carries one action, so a rule about a batch (one key near a peaceful, a cap per call) cannot be expressed.

### Decision point (b): where the table lives

* **Option B1: a "Lessons (gate table)" section of the code repo `CLAUDE.md`,** already read every session.
  * Good, because the row sits where the rule is already read, with one file and an Enforcement column.
  * Bad, because the player-only file grows with the table.
* **Option B2: a skill file** (`13pynle/.claude/skills/nethack-lessons/SKILL.md`, the reference's shape).
  * Good, because it has room to grow and loads on demand.
  * Bad, because it costs a new file and a `.claude/` directory in the code repo, not needed at about ten rows.

### Decision point (c): how a game's invariants are extracted after it ends

* **Option C1: the player reads its own game file.** The notes tagged `mistake` and `violation` plus the `death` event (which records `end_status`) become rows of Trigger, Required action, Enforcement and Evidence, using a trimmed "Upon death": capture the fatal sequence from the `logs` tail, classify process gap against coverage gap, check unused inventory and the escape route, then draft the smallest edit to the existing row. The player only proposes: it prints one line per lesson, `Gate-table check: Mechanical / Soft / Discipline / no row, generic / pynle-specific -- <reason>` (a silent check is indistinguishable from a forgotten one), and saves the draft row as a `hint` note, which the operator can query with the same `jq` filter as `CLAUDE.md:12`. The operator files the REQ with `loop: take`, in its operator-directed form (not the re-grade-only marker of `loop.md` lines 91-95), as REQ-005 to REQ-008 were; this approval covers only the first REQ, and a later row is not pre-approved. The row then lands in `CLAUDE.md` on `loop-work`, consistent with `loop.md` Boundaries, and a Mechanical row also needs its driver gate in that REQ. A generic (NetHack) rule may also fit the reference table; writing to the sibling repo is the operator's call. A row is Mechanical only when its trigger is detectable from keys, `misc`, description text, or the top and bottom screen lines.
  * Good, because it reuses data already recorded and adds no code.
  * Bad, because it is itself Discipline: it depends on the player doing it at the end of a game, the same failure the corpse rule showed.
* **Option C2: an analyst-side script** that scans `game_state/*.jsonl` for `mistake` and `violation` notes and proposes rows.
  * Good, because it mines every game without relying on the player.
  * Bad, because it is a new script that proposes rows without the player's reasons.

## Decision Outcome

Approved at GATE B 2026-09-19 (operator): A1, B1 and C1. GATE A passed at round 3, then two edit rounds returned Revise on evidence wording; those fixes are applied and the record was not re-graded before approval (operator's choice). Cap 10 and the first cut G2, G4, G7 are the loop's recommendations, not answered by the operator. Each is the lowest rung that holds:
the driver already exists, `CLAUDE.md` is already read, and the game file is
already written. A2, B2 and C2 stay as fallbacks with add-when triggers: a
second driver (A2), a table too large for `CLAUDE.md` (B2), and evidence that
game-end extraction is being skipped (C2).

### Proposed first rows

Mechanical (refused before any key is sent, logged as a `violation` note):

| Row | Trigger | Evidence |
|---|---|---|
| G2 | A batch of more than one key while a monster cell within 2 squares of the player (`blstats` X, Y, own cell skipped) has a description starting "peaceful " | 001:10, 001:6 |
| G3 | `F` toward a "tame " or "peaceful " cell, or a move into a "peaceful " cell (a move into a "tame " pet is a harmless swap) | 001:3, 001:6, 001:10 |
| G4 | A rest or search call (`s`, `.`, with its count prefix read, so `300s` counts as 300) with a hostile monster cell in view (monster glyph, own cell skipped, no "tame " or "peaceful " prefix), or a total above a cap per call | 001:5 and 001:33 (why a cap); 001:24 and 001:33 (25 was enough per spot); 002:918 (a 20-turn rest was hit by a rothe; whether it was in view is not recorded, so the cap number is open) |
| G5 | A rest or search call while the status line shows Hungry, Weak or Fainting | 001:5 |
| G7 | A move or `F` into a monster cell described "gas spore" | 001:7 (the player lost 7 or more HP to one, taking it for a floating eye) |

Soft or Discipline (not reliably detectable):

* S1: a corpse lying with items on the target square. The strongest "rule was in my notes and I ignored it" case (001:8, 002:296). The description shows only the top object, so the item list is not visible; the driver prints a warning and the rule stays Soft.
* S2: melee into a "floating eye" (no incident in our games; 002:833-843 shows the player correctly throwing shuriken). Discipline, as in the reference (`SKILL.md:51`).
* S3: shift-run below 60 percent HP (001:8). Dropped as a gate: both traps in 001:8 began above 60 percent of the recorded max HP of 26 (an inference, since max HP at T1821 is not recorded), so it would not have blocked either.
* S4: before `>`, HP above 70 percent and status clear (001:37). Not Mechanical, because `>` is also used on purpose on a trap door or to flee.
* Rest: hidden-door search location (001:24), the vault procedure, and the reference's Elbereth and prayer rows (no evidence in our games, skipped).

G1 (a prompt already open at call start) and G6 (cursor hotkeys outside a
travel prompt, 001:4, severity 2) are left out: no cited record shows a prompt
left open across two calls (001:10 and 001:6 arise mid-batch, where the existing
`[yn` stop applies), and 001:4 is G6's shape, not G1's. The reference logs a
pending prompt rather than refusing (`run:200-210`).

### Consequences

* Good, because a refusal happens before a key is sent, so the fatal 001:10 shape (a batch `sy` beside a peaceful) is stopped by G2, and G3 stops the prompt from ever existing.
* Good, because every refusal is a `violation` note, so the analyst can query which gates fired.
* Bad, because the driver gains new stop behaviour; a refusal must be printed and logged or the player will be confused by it.
* Bad, because hostility and peacefulness come from description text: the prefix is suppressed while hallucinating (`pager.c:283`), and a description shows only the top thing in a cell. A gate can therefore miss, or block, in edge cases.
* Bad, because Option C1 is Discipline. If game-end extraction is skipped, rows stop growing (add-when for C2).
* Bad, because the table (prose) and the driver (code) can drift: a row tagged Mechanical with no gate implemented, or the reverse. The implementing REQ should give each gate an id the driver prints in its refusal.
* Bad, because each gate needs tests built on fake observations with `screen_descriptions`, and a row edit costs an operator-filed REQ after each game.
* Bad, because the player-side procedure (the "Gate-table check" line, the `hint` draft, the gate id printed in each refusal) is real `CLAUDE.md` work; it ships in the first REQ. Draft-row `hint` notes are also read back at session start (`CLAUDE.md` line 12), which is harmless or useful.
* Changed by the operator after acceptance (code repo `main@3c35ddf21`, `CLAUDE.md`): Option C1's "the player only proposes, the operator files the REQ" no longer holds. The post-game paragraph now has the player run `ponytail:ponytail-review` on a draft row, save it as a `hint` note, then file it in the gate table in the same check, with no operator-filed REQ and no GATE C on the row. The approval scope stated under C1 (first REQ only, later rows not pre-approved) is superseded for Soft and Discipline rows. Not settled by that edit: a Mechanical row still needs its driver gate (`check_batch` code and a test), so a player-filed Mechanical row would recreate the table and driver drift named above. Correction (2026-09-19): the player runs no git commands, so a filed row is left uncommitted in the code repo working tree; the operator reviews it with `git diff` and commits or discards it, and until then `land loop` refuses. The row is live for the next session before that review.
* Changed by REQ-014 (2026-09-19, code repo `loop-work@208ff9302` and `@b73906da5`): G3 and G5 are built. G7 also refuses a move or `F` into a floating eye, which supersedes S2 (Discipline). A new gate, G8, refuses more than one action with a hostile adjacent; it applies only to a batch of moves, `F`, `s`, `.` and digits, with `F` and its direction counted as one, because a cast, throw or quaff is one action of several keys. G4 and G5 count a rest only for a batch of digits, `s` and `.`, so a travel confirm inside `_<.` is not a rest, and G4's refusal names the nearest hostile and its distance. Game 002 showed the limit of a stateless driver: all 10 lone-`.` refusals were a farlook confirm sent in its own call, so the player ends a farlook with Esc.
* Not verified: that the saved driver's `[yn` stop, alone, would have prevented 001:10. It fires right after the `y` step when a key follows, but a prompt left open at the end of one call is not checked at the next call's start (`claude_play.py:127-128`), and the stop matches only the text `[yn`.

### Open points for GATE B

1. **Cap number.** 001:24 and 001:33 say 20-40 searches per spot are enough; 002:918 says 20 turns at HP 17/40 was already too many, and its lesson says 5 to 10. A cap of 25 would not have stopped 002:918. Whether the monster-in-view trigger would have is not recorded: the second `20s` followed a "You stop searching" interrupt (002:893-896), whose cause was not checked against source. The recommendation is 10; the operator may prefer another number, or a cap tied to HP.
2. **First cut.** Which rows the first REQ implements; the recommendation is G2, G4 and G7 (gas spore), each with an incident and a precise trigger. G3 and G5 are cheap and can join. The first REQ also carries the `CLAUDE.md` gate-table section and the player-side procedure from C1.
