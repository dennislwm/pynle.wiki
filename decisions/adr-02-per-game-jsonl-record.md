---
status: Accepted
date: 2026-09-19
deciders: loop-governing agent
notes: "loop: take -- operator directed a revision on 2026-09-19 after the first GATE A Reject: ttyrec merged into Option 1, knowledge.jsonl dropped (no demand evidence), the verifier's evidence findings fixed. GATE A round 2 returned Revise; revised once (identity decided after reset, max+1 exclusive create, violation kind dropped, Option 2 given the reference shape, seeds dropped, cites corrected); GATE A re-grade Pass; GATE B accept 2026-09-19: Option 2 chosen by the operator, filed as REQ-004; implemented and GATE C passed 2026-09-19, Accepted -- see loop-work@c28289cd5. Findings of all rounds kept below."
---

# User (the analyst, and the player through notes) wants each claude-play game recorded in one jsonl file per game that survives save/resume and can be mined with jq

## Context and Problem Statement

Today `game_state/001_nle_daemon.jsonl` (untracked, `13pynle/.gitignore:219`)
is written by the player by hand, after the fact: 46 lines, 20,705 bytes,
made of 1 schema, 1 run, 8 mistake, 18 insight, 9 hint, 3 level, 5 item_id
and 1 tool record (counted with `grep -o '"type":"[a-z_]*"' | sort | uniq -c`).
It holds no per-turn data and nothing links it to a game across a resume. The
analyst cannot ask "HP by turn", "which actions were rejected" or "cause of
death" without reading prose. The gap has a cost on record: line 7 (run 1,
turn 2519) is a death caused by a key batch that answered `y` to "Really
attack the guard?", and line 46 embeds the only driver, which its own record
says "was in session scratchpad, not saved".

Operator requirements for this record: one jsonl file per game as a minimum (a
second file kind needs its own demand evidence, and none exists, so none is
proposed); a resumed game appends to the same file (REQ-001); in-game data is
first class; protocol violations are logged, with detection in scope only as
far as logging needs it; the operator's skeleton
`{"game":{"name","metadata"},"logs":{},"event":{"death","note"}}` is a
starting point, not a constraint; `001_nle_daemon.jsonl` stays as it is until
this schema lands.

## Decision Drivers

Reference and pynle citations come from `loop-discover`, with its corrections;
the loop re-checked the ones marked (checked) against the source.

### Reference precedent (`claude-code-nethack`)

* `helper/turn_log.py:144` -- `def log_turn(keys: str, output: str, log_path: str = None, pending_prompt: str = "") -> dict | None:`
* `helper/turn_log.py:193-194` -- `with open(log_path, "a") as f: f.write(json.dumps(entry) + "\n")`
* `helper/turn_log.py:86-90` -- entry is `{"t","dlvl","hp","hp_max","pw","pw_max","ac","xp","gold"}` plus `row`/`col`. `turn_log.py:152,153,163-165,177,191-192` add `keys`, `subgoal`, `protocol_violation[_prompt]` + `pending_prompt`, and `died`.
* `run:134-136` -- `mkdir -p game_state`, then `attempt=$(( $(ls game_state/turn_log_*.jsonl ... | wc -l) + 1 ))`, then `echo "game_state/turn_log_$(printf '%03d' "$attempt").jsonl" > game_state/.current_turn_log`. Only `--init` writes the pointer; the pointer is read at `turn_log.py:103-110`.
* `helper/turn_log.py:11-16` (checked) -- `GAME_STATE_DIR = os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "game_state")`, anchored to the file's location, not the caller's CWD, after a relative path silently failed.
* `run:305-321` -- `.stat_gate`, a pass/fail check of St/Dx/Co against 18/13/17 on a tmux character-reroll menu.
* `helper/cursor_probe.py:443-453` -- `current_frame_path` builds `last_frame` / `last_frame_dlvl{dlvl}`, resolved through `attempt_path` (`:424-437`): a per-attempt, per-Dlvl `.txt`, overwritten, not appended. `helper/cursor_probe.py:734` -- `game_view` HTML, a derived render; skipped.

### pynle facts

* `nle/env/base.py:174-175` -- `save_ttyrec_every=0,` / `savedir=None,`
* `nle/env/base.py:312` -- `ttyrec_prefix = "nle.%i.%%i" % os.getpid()`; file name `nle.<pid>.<episode>.ttyrec<ver>.bz2` (`base.py:311-314`).
* `nle/env/base.py:451-452` -- `reset()` increments the episode counter and records only when `episode % save_ttyrec_every == 0`; a resumed process starts at episode 0 again. `base.py:265` `os.makedirs` has no `exist_ok`; a repeat is caught by `except FileExistsError` (`base.py:272`).
* `nle/scripts/nle_daemon.py:236-243` (checked) -- the daemon never passes `save_ttyrec_every` or `savedir`, so ttyrec is off today.
* `nle/env/base.py:494-496` (checked) -- "A later NLE constructed with the same `vardir` and the same `character` resumes this episode automatically on its first reset()". The daemon passes `vardir=pipe_dir` (`nle_daemon.py:242`); `pipe_dir` is "the daemon's real identity" (`nle_daemon.py:98`). Run 1 used `/tmp/nle-daemon` (jsonl line 2), reused by every game, so it cannot name a game file.
* `src/restore.c:901-902` (checked) -- `if (!wizard && !discover) (void) delete_savefile();`: a successful restore consumes the save file.
* `nle/tests/test_nle_daemon.py:120-130` (checked) -- a plain `stop()` leaves `<pipe_dir>/save/` empty (`os.listdir(save_dir) == []`), so the save file exists only between `stop(save=True)` and the next successful `reset()`.
* `nle_daemon.py:275-278` (checked) -- the `reset` branch calls `env.reset()`; the daemon can inspect `<pipe_dir>/save/` before that call.
* `nle_daemon.py:229-299` (checked) -- `_run()` is a single-process loop; `obs, reward, done, truncated, info` are in scope at `:288`, before the response is written at `:296`. Invalid-action rejection is at `:281-287`. `nle_daemon.py:107-117` (checked) -- `is_alive()` is only a PID-file liveness check; `nle_daemon.py:122-123` (checked) -- `start()` refuses a second daemon while one is alive.
* `nle_daemon.py:200-218` (checked) -- `_send` builds `{"cmd", "action"}` and nothing else: the daemon never sees a caller's batch boundaries. A batch into a prompt is visible only as an action arriving while the previous obs had `misc[0]` (`in_yn_function`) or `misc[1]` (`in_getlin`) set. `misc` is in `DEFAULT_OBSERVATION_KEYS` (`nle_daemon.py:34`); mapping per ADR-01 (`win/rl/winrl.cc:290-292`).
* `ADR-01` lines 183-185 -- "nothing in this project has more than one caller driving an episode at once".
* `nle/env/base.py:437-481` (checked) -- `reset()` navigates the first menus itself by sending space until in the move loop; there is no character-reroll menu, so the reference's `.stat_gate` has no pynle counterpart. Only the starting stats carry over, as data. `base.py:367-371` (checked) -- `_get_information` sets `info["end_status"]`.
* `include/nletypes.h:35-36` -- `#define NLE_BL_ENE 14`, `#define NLE_BL_ENEMAX 15` (pw/pw_max are in `blstats`). Position `NLE_BL_X 0` / `NLE_BL_Y 1` (`:21-22`). Also `HP 10`, `HPMAX 11`, `depth 12`, `gold 13`, `AC 16`, `XP 18`, `TIME 20`, `HUNGER 21`.
* `nle/env/base.py:326` and `:494-500` (checked) -- the player name is `"Agent-" + self.character`; a save resumes only for the same `vardir` and `character`, and does not survive a crash or kill before `save()` is called. `nle/nethack/nethack.py:212-214` (checked) -- the `<vardir>/save` directory is created at construction with `exist_ok=True`. The repo venv has `_nle_editable.pth` (an editable install).
* `helper/turn_log.py:160-188` (checked) -- the reference's `protocol_violation` is a caller-side classification: a lone Space, a movement batch that did not advance `T:`, a 3+ key batch that revealed nothing new, and a pending prompt (`:163-165`).
* Size: a sample per-step `logs` line (14 fields, a 45-character message) is 181 bytes, measured with `wc -c`. Steps per game are not measured; one step is one action (`base.py:373`).
* `DATASET.md:145` is only a `TtyrecDataset` usage example and `nle/scripts/ttyrec.py` handles ttyrec files: neither is a game-record schema, nothing to reuse.

## Considered Options

* Option 1: jsonl written by `NLEDaemon._run()`, with an optional ttyrec sidecar
* Option 2: jsonl written by a driver script

### Option 1: jsonl written by `NLEDaemon._run()`, with an optional ttyrec sidecar

The daemon appends one top-level key per line to one file per game. In the
`reset` branch (`nle_daemon.py:275-278`) it decides resume versus fresh from
what `env.reset()` did to the save directory, not from what it found before:

1. Before `env.reset()`, note whether `<pipe_dir>/save/` is non-empty (the
   directory always exists, `nethack.py:212-214`).
2. Call `env.reset()`, then look again.
3. Non-empty before and empty after: the save was consumed by a successful
   restore (`restore.c:901-902`), so this is a resume. Read the pointer file
   `<pipe_dir>/game.log` (one line: the absolute jsonl path) and append a
   `session` line with `resumed: true`. If the pointer is missing, or names a
   file that no longer exists, start a new file and record
   `pointer_lost: true`.
4. Anything else (no save before, or a save that was not consumed): a fresh
   game. Allocate `game_state/NNN_nle_daemon.jsonl` with NNN one above the
   highest existing number, created in exclusive mode (`open(path, "x")`) so a
   collision fails instead of appending; the placeholder `001` is never
   appended to. Write the pointer, the `game` line, then a `session` line with
   `resumed: false`.

Both branches write after `env.reset()`, so `start_turn` is the turn the game
actually resumed at. Assumption: one `character` per `pipe_dir`. NLE resumes a
save only for the same `vardir` and `character` (`base.py:494-496`; the player
name is `"Agent-" + character`, `base.py:326`); a save left unconsumed under a
different character is treated as fresh, and its old file is not found again
(a known limit). A hard kill leaves no save (`base.py:498-500`), so the next
start is fresh and the old file simply ends with no death event.

The pointer is not tied to the save file's lifetime: it stays for the whole
game and is overwritten at the next fresh game. `game_state/` is anchored to
the file's location, two levels up from `nle/scripts/`, not the CWD
(`turn_log.py:16`); that holds for a checkout or an editable install (this
repo's venv has `_nle_editable.pth`) and would resolve inside site-packages
for a non-editable one. Self-reported notes use a new `"note"` command in
`_run()`, exposed through `NLEDaemon.note()` (Conventions.md: `NLEDaemon` is
the only door). A driver that sees a batch problem reports it through
`note()` and the daemon still writes it, so there stays one writer.

Optional ttyrec: the daemon may pass `save_ttyrec_every` and `savedir` (two
existing NLE constructor kwargs, off today) and record `savedir` in the
`session` line. It cannot be the record itself: file names embed the process
id (`base.py:312`), so one resumed game becomes several files; the format is
bz2 binary, not `jq`-minable; and it holds no notes. What it adds is replay of
the full screen for a reader who wants it. Default off.

* Good, because there is one writer and no lock: `start()` refuses a second
  daemon on the same `pipe_dir` (`nle_daemon.py:122-123`), so one `_run()`
  process is the only writer (ADR-01 lines 183-185).
* Good, because it sees every step and owns game identity for any driver.
* Good, because replay is available with two existing kwargs, with no second
  mechanism to build.
* Bad, because it cannot see batch boundaries (`nle_daemon.py:200-218`); a
  batch into a prompt shows only as `logs.prompt` set on the next action,
  unless a driver reports it through `note()`. Enough for logging, not
  enforcement.
* Bad, because the daemon protocol grows a `note` command.
* Bad, because identity rests on the save directory changing across
  `reset()`; a lost pointer starts a new file (recorded in the `session`
  line), and a different `character` under an unconsumed save is a known
  limit.

### Option 2: jsonl written by a driver script

The shape of the reference: a caller-side helper module (`log_turn`,
`turn_log.py:144`) that the driver calls after each action, a pointer file for
the current game (`run:136`), and the operator's own notion of a protocol
violation classified caller-side (`turn_log.py:160-188`: a lone Space, a
wasted movement batch, a prompt left pending).

* Good, because it sees batch boundaries and can flag a batch into a prompt,
  the shape of the run-1 death (jsonl line 7), exactly, with no daemon change.
* Good, because a shared helper module (as `log_turn` is) avoids one writer
  per driver.
* Bad, because the only driver today is unsaved (jsonl line 46), so the helper
  and the driver would both be new code.
* Bad, because the record covers only steps that pass through that driver, and
  identity across resume needs the pointer and save-directory logic in the
  helper.

## Proposed schema (applies to either option)

Each line is `{"<key>":{...}}`, so a resume appends one line and nothing is
nested. `jq -c 'select(has("event"))'` selects by key.

* `{"game":{"name","metadata":{"schema":1,"character","vardir","creation":{...}}}}` -- once, first line. `creation` is the starting `blstats` (the data `.stat_gate` printed, without the reroll gate); the operator asked to cover what the reference persists.
* `{"session":{"pid","resumed","start_turn"}}` -- one per daemon start or resume; `savedir` appears only when ttyrec is on, `pointer_lost` only when true.
* `{"logs":{"t","dlvl","hp","hpmax","pw","pwmax","ac","xp","gold","x","y","action","msg","prompt"}}` -- one per step, no screen; `prompt` from `misc[0]`/`misc[1]`; `action` is an index into `nethack.ACTIONS`; `msg` is the message line.
* `{"event":{"kind","t","dlvl",...}}` -- `kind` is `death`, `note` or `level`. `death` and `level` carry the full screen. `note` comes from the writer's `note()` (`NLEDaemon.note()` under Option 1): a player's mistake or lesson, or a batch problem a driver reports; a violation is a `note` with `tag` `violation`.

The operator's skeleton is the base. Additions: `session`, and a `kind`
discriminator inside `event`. Extension policy: readers ignore unknown keys,
and `game.metadata.schema` is an integer version; no empty placeholder keys.

## Decision Outcome

Chosen at GATE B (operator, 2026-09-19): Option 2. Batch-level violations are
seen only by the caller (`nle_daemon.py:200-218`), and the operator wants them
recorded; steps from callers not using the helper go unrecorded (accepted).
Option 1 stays the fallback: the schema and the pointer path
(`<pipe_dir>/game.log`) are identical, so a later move relocates the writer
into `_run()` and nothing else changes. Implementation constraints, carried in
REQ-004: plain functions, the violation classifier separate from the writer,
no writer-backend interface, `NLEDaemon.has_save()` on the client side so the
helper never reads `<pipe_dir>/save/` directly, and each line written and
flushed.

### Consequences

* Good, because the analyst gets per-step data and events in one queryable
  file per game; a sample step line is 181 bytes with no screen, and full
  screens are written only at death and level events.
* Good, because save/resume appends to the same file with nothing nested to
  rewrite.
* Good, because it sees batch boundaries (`nle_daemon.py:200-218`) and leaves
  the daemon protocol unchanged; a logging bug cannot reach the game loop.
* Bad, because only steps that pass through the helper are recorded: a test, a
  status call or a second driver is not.
* Bad, because the only driver is unsaved today (jsonl line 46), so the helper
  and the driver are both new code in one REQ.
* Bad, because the resume check (save directory before and after
  `NLEDaemon.reset()`) lives in the helper, so every driver repeats it.
* Bad, because GATE C will need an idempotency test: a second start on the
  same `pipe_dir` with a save present appends one `session` line and no second
  `game` line; a fresh `reset` allocates a new file; a deleted middle number
  never makes the allocator reuse an existing game (exclusive create fails
  instead of appending); and a save that was not consumed is treated as fresh.
* Bad, because `game_state/` is untracked (`13pynle/.gitignore:219`), so the
  records are not in git history.
* Bad, because the `death` event carries `end_status` (`DEATH` or `ABORTED`,
  `nle/env/base.py:168-170`) and no `cause`: the final observation of an ended
  game is the score screen, whose `t` and `dlvl` read 0, so the analyst reads
  the cause from the event's `screen`. (Recorded after REQ-007's GATE C.)

### Open points for GATE B

1. **Placeholder keys.** This proposal rejects empty pre-declared keys,
   overriding the operator's stated preference; readers ignore unknown keys.
2. **One key per line** replaces the operator's single nested object, which
   cannot be appended to on resume.
3. **ttyrec default.** Off today (`nle_daemon.py:236-243`); the operator's call
   whether the sidecar is on by default.
4. **Protocol violations.** The reference's `protocol_violation` is a
   caller-side classification (`turn_log.py:160-188`: a lone Space, a wasted
   movement batch, a prompt left pending). The daemon cannot see batches, so
   this proposal logs `logs.prompt` and driver-reported `note` events, and
   drops a daemon-side `violation` kind for invalid actions (the caller
   already gets a `RuntimeError`, `nle_daemon.py:216-217`). The operator's call
   whether that meets "protocol violations are logged", or whether Option 2's
   caller-side logging is needed.

### Resolved at GATE B (operator, 2026-09-19)

1. Placeholder keys: dropped; none in the schema.
2. One key per line: accepted.
3. ttyrec sidecar default: off. The sidecar belongs to Option 1 and stays off
   unless the writer later moves there.
4. Protocol violations: "not enough", so Option 2 (caller-side).

## Gate C Findings

### 2026-09-19 -- Pass (Accepted)

First round, on commit `loop-work@c28289cd5` (REQ-004). `make test` passed (262
passed, 7 skipped), `make check-pins` passed, and the `check scaffold`
checklist including the 5-point README structure passed. Idempotency is proven
on a real save/resume: one `game` line, one `session` line per start with
`resumed` False then True, a plain stop opens a new file, and a deleted middle
number is never reused. Source checks: `reset_game` matches this record's
mechanism moved to the caller; `STATE_DIR` resolves to the repo's
`game_state/`; every blstats constant exists; the stop reasons and the
`violation` note match the line-46 driver; `has_save()` and `pid()` are
client-side only, with no change to `_run()` or the protocol. `pid()` goes
beyond REQ-004's scope text because this record's `session` schema needs it.

Non-blocking, unfiled: (1) no test proves the exclusive-create failure path
(`FileExistsError`), though the source is correct; (2) `claude_play.py` differs
from the line-46 driver beyond the helper calls: three verbs, keys validated
against `nethack.ACTIONS` before any step, a trailing `^` or `&` gives
`SystemExit`, and no new stop behaviour; (3) `make play` with empty `ARGS`
prints the screen instead of usage, README step 3 chains a few actions, and
the `Requires:` line carries a trailing rationale.

Coverage: complete. Duplication: none found. Simplicity: N/A. Rubric coverage:
complete.

## Gate A Findings

### 2026-09-19 -- Pass (re-grade after one Revise)

Verbatim from `loop-verifier` (GATE-A mode). The record text was not edited after this grade; the minor findings below are carried to GATE B as they stand.

Permission prompts: none. Every call matched an allow pattern (Read, grep, wc and find under the 13pynle and claude-code-nethack trees, and Read of wiki files).

No blocking or Revise-level findings remain. All seven round-2 items are resolved against source. Four minor, non-blocking findings follow, worst first.

1. Minor (evidence): the "different character under an unconsumed save" limit is stated more conservatively than the source supports.
   - `base.py:326` passes the player name `"Agent-" + character`.
   - `unixmain.c:249` calls `plnamesuffix()`, which at `role.c:1732-1733` cuts the name at the first `-`, so `plname` becomes "Agent".
   - `files.c:969` builds the save file name from `plname` (`save/<uid><plname>`). So the file name does not depend on `character`.
   - A save made under a different character would probably still be restored and consumed. The ADR's post-`reset()` consumption check then labels it a resume, and appends to the old file. The old `game.metadata.character` would not match the running character.
   - The ADR's docstring quote (`base.py:494-496`) is accurate, and the one-character-per-`pipe_dir` assumption is stated. The mechanism is correct either way. Only the description of the limit could be tightened.

2. Minor (citation): "one step is one action (`base.py:373`)" points at `print_action_meanings`. `step()` is at `base.py:380`. The claim itself is trivially true.

3. Minor (completeness): the `open(path, "x")` failure path (`FileExistsError`) is not stated. The Consequences say it "fails instead of appending", but not whether the daemon reports it or crashes. That belongs in the GATE C test. Given the single-writer guard, the collision is near-unreachable.

4. Carried non-blocking: Definition of Done #5 (Realization and Review Plan) is absent, as in rounds 1 and 2.
   - Frontmatter `status: Rejected` with `loop: take` versus "Proposed (pending GATE B)" in Decision Outcome is intentional per the caller. The tick reconciles it.

Round-2 findings, each checked against source:

(1) Resume vs fresh: RESOLVED.
- Step order confirmed against source. Non-empty save dir before `env.reset()` and empty after means the save was consumed. `restore.c:901-902` deletes the save inside a successful restore, and `unixmain.c:295-311` shows `dorecover(fd)` gates `resuming = TRUE`.
- Anything else is treated as fresh.
- `nethack.py:212-214` creates `<vardir>/save` with `exist_ok=True`, so listing it before the first reset is safe.
- The same-`character` assumption and the unconsumed-save limit are stated (see finding 1 for the softer point).

(2) Allocation: RESOLVED.
- Max+1 plus `open(path, "x")` handles the deleted-middle-number case. With 001, 002 and 003, deleting 002 gives max 003, so the next file is 004, not an existing game.
- Deleting the highest number reuses that number, but no existing file collides, so this is harmless.
- The placeholder 001 counts toward the max, so it is never appended to.
- The GATE C wording is present. It covers the deleted middle number, exclusive create, an unconsumed save treated as fresh, and one `session` line with no second `game` line on a second start.

(3) Scenario walk: RESOLVED. Each case is consistent with source and `test_nle_daemon.py:102-130`.
- Stop with save, then restart: resume, pointer read.
- Stop without save: save dir empty, fresh.
- Reset on a live daemon after a resume: empty before and after, fresh, pointer overwritten.
- Hard kill: no save (`base.py:498-500`), fresh, old file ends with no terminal event. This is now stated.
- Pointer missing, or naming a missing file: new file with `pointer_lost`.
- Pointer stored absolute: stated.
- Unconsumed save: fresh.

(4) Schema: RESOLVED.
- The daemon-side `violation` kind and `seeds` are gone.
- Open point 4 surfaces the protocol-violation substitution, with the `turn_log.py:160-188` classification cited. Read at `turn_log.py:160-188`, the classification is caller-side, as stated.
- The schema is four keys (`game`, `session`, `logs`, `event`) with three event kinds (`death`, `note`, `level`). The `level` kind has evidence, since `game_state/001_nle_daemon.jsonl` has 3 `level` records. This is no longer Mega-ADR territory.

(5) Option 2: RESOLVED.
- It is given the reference shape: `log_turn` at `turn_log.py:144` (confirmed), the `run:136` pointer (confirmed), and the classification at `:160-188`.
- It has real pros (sees batch boundaries, so it catches the jsonl line 7 death shape) and cons (new driver and helper both unsaved; covers only steps that pass through the driver).
- Options 1 and 2 remain distinct in who writes, what they see, and where identity lives.
- Status quo is not a numbered option.

(6) Single-writer cite: RESOLVED. It now points at `nle_daemon.py:122-123`. `start()` raises "daemon already running" at :123, and `_run()` is one process.

(7) Editable-install caveat: RESOLVED. It is stated. `_nle_editable.pth` and `_nle_editable.py` exist in `.venv/lib/python3.13/site-packages`. `nle/scripts` two levels up is the repo root.

Regression checks:
- Counts: `game_state/001_nle_daemon.jsonl` has 46 lines and 20,705 bytes (wc). Per type: schema 1, run 1, mistake 8, insight 18, hint 9, level 3, item_id 5, tool 1, which sums to 46.
- Item-6 provenance holds. Line 7 is the run 1, turn 2519 "Really attack" batch death; line 2 is the run summary naming `/tmp/nle-daemon` and the peaceful-guard death; line 46 contains "not saved". These are cited as line plus run, read at grading time.
- Other citations checked:
  - `nle_daemon.py`: `DEFAULT_OBSERVATION_KEYS` with the `misc` entry at :34, `_send` at :200-218, `_run` at :229-299, the `reset` branch at :275-278, the `except Exception` at :294-295, the response write at :296, the constructor kwargs at :236-243, and `is_alive` at :107-117.
  - `base.py`: `:174-175`, `:265`, `:272`, `:312`, `:339`, `:451-452`, and the `:437-481` menu navigation.
  - The `.gitignore:219` `game_state/` entry, ADR-01 lines 183-185 (the quote is on 184 in `adr-01-live-episode-turn-driver.md`), and the `run:134-137` `mkdir`, attempt count and pointer lines.
- Title is from the user's view. It names the analyst and the player and is implementation-laden only because the operator specified jsonl and jq.
- Deferred certainty test: not applicable, since the ADR is not proposed as Deferred.
- Anti-Practices: no Dummy alternative. Sprint or rush is cleared, because the trigger is runtime save-dir state rather than a literal. Mega-ADR and Free lunch are cleared.

Rubric coverage: complete (ponytail, playradar Anti-Practices and Definition of Done, status-quo and at-least-two-options rule, evidence verification against pynle, NetHack C and reference source, title framing, provenance with local game_state citations read at grading time, Deferred certainty test; UI and Invariants checks skipped per the rubric).

Pass

### 2026-09-19 -- Revise (round 2)

Verbatim from `loop-verifier` (GATE-A mode), on the operator-directed revision. Revised once in response; re-grade follows.

Permission prompts: none. Every call matched an allow pattern: Read of the 13pynle and claude-code-nethack trees, grep, find, wc, the repo venv python -c, and WebFetch on github.com.

Findings, worst first.

1. REVISE-level (evidence-verification, core identity mechanism): "save dir non-empty before `env.reset()` means resumed" is asserted, not verified.
   - The ADR quotes `base.py:494-496`: a later NLE resumes "with the same `vardir` and the same `character`". Option 1's detection ignores the `character` precondition.
   - I read `sys/unix/unixmain.c:241-249, 290-323`. The restore is conditional. It is attempted via `restore_saved_game()` and counts only if `dorecover(fd)` returns true.
   - `base.py:326` passes `playername="Agent-" + character`, and `plnamesuffix()` strips the suffix. I could not determine from source whether a different `character` still finds the same save file. The ADR does not either.
   - The save is deleted only inside a successful restore (`restore.c:901-902`, verified). If the restore is not taken, the save stays. Detecting before `reset()` would then write `resumed: true`, append to the old game's file, and label a fresh game as a resume.
   - Verified fix, already available from the ADR's own citation: decide after `reset()`. If the save dir was non-empty before and is empty after, it was consumed, so it was a resume. Otherwise treat it as fresh.
   - Also state whether the mechanism assumes an unchanged `character`.

2. REVISE-level (identity/idempotency): "counting existing files so the placeholder `001` is never appended to" is copied from `run:135` (`ls | wc -l` + 1).
   - Counting can collide after any deletion. With 001, 002 and 003, deleting 002 makes the count 2, so the next allocation is 003, an existing game.
   - The ADR's own guarantee ("never appended to") fails. Use max+1 or exclusive create (`open(..., "x")`), and add that to the GATE C idempotency test.

3. Scenario walk-through of the identity mechanism, against source:
   - Stop with save then restart: save is non-empty, so it resumes and reads the pointer. Consistent (test_nle_daemon.py:102-118).
   - Stop without save: the save dir is empty, so it is a fresh game. Verified by `test_nle_daemon.py:120-130`.
   - Reset on a live daemon after a resume: the save was consumed at `restore.c:901-902`, so it is fresh, new file, pointer overwritten. Consistent.
   - Hard kill: no save exists (`base.py:499-500` docstring), so it is fresh. The old file simply ends with no terminal marker. This is acceptable but unstated.
   - The save directory is created at `Nethack` construction (`nethack.py:212-214`, `exist_ok`), so `os.listdir` before the first reset will not raise. Good.
   - Pointer missing: covered, new file with `pointer_lost`.
   - Not covered: a pointer that exists but names a missing file, and whether the pointer path is stored absolute. Both minor.
   - Not verified: that `<pipe_dir>/save/` stays empty in a live mid-game daemon. It is verified only after a plain stop.

4. YAGNI (ponytail, rung 1) on the proposed schema:
   - The `violation` event kind, narrowed to invalid-action rejections (`nle_daemon.py:281-287`), has no demand evidence. Nothing in `001_nle_daemon.jsonl` records one, and the caller already receives a `RuntimeError`.
   - It is also no longer the operator's "protocol violation". The reference's `protocol_violation` is a batching or wasted-movement classification (`turn_log.py:160-188`). The substitution should be surfaced as an Open point for GATE B. Drop it or justify it.
   - `game.metadata.creation`, `seeds`, `logs.x`/`y` and the optional ttyrec sidecar have no demand evidence.
   - The ttyrec sidecar is operator-directed and its default is an Open point, so it is not blocking. Its claims verify: `base.py:174-175`, `:265`, `:272-273`, `:312`, `:451-452`.
   - The schema section is close to Mega-ADR territory (four event kinds, `session`, `game.metadata`) for one decision.

5. Option distinctness: Options 1 and 2 are genuinely distinct mechanisms. They differ in who writes (`_run()` versus a caller), in what they see (every step versus batch boundaries) and in where identity lives. This is not the ADR-01 defect of two options differing by an add-on; ttyrec is now a sidecar of Option 1 only. However, Option 2 is thin.
   - It gives no identity mechanism and a single "Good".
   - Its Bad "every driver reimplements the writer" ignores that a shared helper module is exactly the cited reference precedent (`log_turn`, called caller-side).
   - The decisive trade-off is buried in the Decision Outcome: Option 2 sees the batch-into-prompt failure that caused the jsonl line-7 death, and Option 1 only logs `logs.prompt`.
   - Name the reference precedent as Option 2's shape and give it a real pro/con. Non-blocking.

6. Mis-anchored citation: Option 1's Good "the `_run()` process is the only writer (`nle_daemon.py:107-117`)". Lines 107-117 are `is_alive()`, which the round-1 finding said serializes nothing. The relevant guard is `start()` refusing a second daemon at `nle_daemon.py:122-123`. Correct the cite. Minor.

7. `game_state/` anchor "two levels up from `nle/scripts/`" works here because the venv install is editable (`_nle_editable.pth`). It would resolve wrongly for a non-editable install. The ADR does not say this. Minor.

8. DoD #5 (Realization and Review Plan) is still absent. It is carried non-blocking, as in round 1. The frontmatter still says `status: Rejected` while `Decision Outcome` says "Proposed (pending GATE B)"; the tick must reconcile it.

Regression check (round-1 items still verified, none broken):
- Record counts: 8 mistake, 18 insight, 9 hint, 3 level, 5 item_id, 1 tool, 1 run, 1 schema = 46. The file is 46 lines and 20,705 bytes. Match.
- jsonl line 7 is run 1, turn 2519, the peaceful-guard batch death.
- Line 2 has `/tmp/nle-daemon`.
- Line 46 is the tool record and says "was in session scratchpad, not saved".
- Source cites verified: `nle_daemon.py:34, 98, 200-218, 229-299, 236-243, 242, 275-278, 281-287, 288, 294-296`; `base.py:174-175, 265, 272, 312, 326, 339, 437-481, 451-452, 494-496`; `restore.c:901-902`; `nletypes.h` `NLE_BL_*` and `NLE_MISC_SIZE 3`; `.gitignore:219`; ADR-01 line 184.
- Reference: `turn_log.py:11-16`; `run:135-136`.
- The 181-byte sample line is plausible: my reconstruction with the same 14 fields is 173-181 bytes depending on values. The ADR honestly says steps per game are unmeasured.
- The `.stat_gate` replacement claim, the `is_alive` serialization claim and the "two callers race" claim are gone.
- Status quo is not a numbered option, and there are two genuine options.
- Title is from the user's view (analyst and player). It is implementation-laden ("jsonl", "jq"), but the operator specified those.

Item-6 provenance: satisfied. Demand evidence cites `/Users/dennislwm/fx-git-pull/13pynle/game_state/001_nle_daemon.jsonl` line 7 (run 1, turn 2519, peaceful-guard batch death) and line 46 (unsaved driver). Both were read at grading time, and both are cited as path:line plus a game (run 1). The reference's `turn_log.py` and `run` add sibling precedent. Per-step HP/turn demand rests on the reference precedent, not on a local record.

Deferred certainty test: not applicable (the ADR is not proposed as Deferred).

Anti-Practices (playradar ADR, fetched): no Dummy alternative, since both options work in context. Sprint or rush: cleared; the trigger is `<pipe_dir>/save/` state, not a literal, but finding 1 shows it needs the post-reset consumption check. Mega-ADR: borderline (finding 4). Free lunch: the Consequences are honest.

Rubric coverage: complete (ponytail, playradar Anti-Practices and DoD, status-quo/>=2 options, evidence verification against pynle/NetHack C/reference source, title framing, provenance including a local `game_state` citation read at grading time, Deferred certainty test; UI and Invariants checks skipped per the rubric).

Revise

### 2026-09-19 -- Reject

Verbatim from `loop-verifier` (GATE-A mode).

Permission prompts: none. Every call matched an allow pattern (Read of the 13pynle and claude-code-nethack trees, grep, ls, wc, WebFetch on github.com).

Findings, worst first.

1. BLOCKING (evidence-verification, Reject-worthy): the Context's record counts for `game_state/001_nle_daemon.jsonl` are wrong. The ADR says "46 lines, 20,705 bytes, 1 schema, 1 run, 7 mistake, 17 insight, 7 hint, 3 level, 5 item_id and 1 tool".
   - The 46 lines and 20,705 bytes are right (checked with wc).
   - The per-type counts are wrong. Anchored greps at grading time give mistake=8, insight=18, hint=9, level=3, item_id=5, tool=1, schema=1, run=1. That sums to 46.
   - The ADR's own list sums to 42, so it also contradicts its own "46 lines".
   - Its 7/17/7 for mistake/insight/hint are each off, and the demand evidence is written as flat fact.
   - Also, the ADR never cites `path:line` plus a game identifier for the demand evidence. The strongest evidence is line 7 (the peaceful-guard batch death, turn 2519, run 1) and line 2 (run 1, `/tmp/nle-daemon`). The Context only names the file and counts. Item 6 would be satisfied by a line 7 citation. Instead the counts are what got asserted.

2. BLOCKING (evidence-verification): "It lives and dies with the save file, since both sit in `pipe_dir`" (Option 1) is unverified and wrong.
   - The daemon's save file lives in `<pipe_dir>/save/` (`nle/tests/test_nle_daemon.py:129-130`). The pointer would sit in `pipe_dir` itself, so the two are not colocated as the ADR implies.
   - `src/restore.c:816, 902, 1644` call `delete_savefile()`. I did not trace which of these fires on the normal restore path. Files also call it at `files.c:1085` and `save.c:161, 204, 253`.
   - So the save file may be consumed on resume while the pointer persists. The ADR itself half-admits this: it needs the "a reset while no save file exists allocates a new NNN" rule precisely because the two lifetimes diverge.
   - The mechanism is also internally inconsistent. The pointer is "created by `_run()` on first start", yet allocation happens "at reset". The `session` line's `"resumed"` field needs save-file detection at start, and nothing says how detection works, where the file lives, or that detection must run before `env.reset()` consumes the file.
   - DoD #1 (Evidence: "confident this design will work?") is not met. The core identity mechanism, the one that carries the title's "survives save/resume", is unspecified and unverified.

3. BLOCKING (evidence-verification / rung 6 "strip out-of-process mechanics"): "`creation` (blstats at start ...) replaces `.stat_gate`" imports a `claude-code-nethack` mechanism that has no in-process counterpart.
   - `.stat_gate` is `run:305-321`, a pass/fail check of St/Dx/Co on a tmux character-reroll menu.
   - pynle's `reset()` auto-navigates character creation from a fixed `character=` string (`base.py:437-481`, docstring "We attempt to manually navigate the first few menus"). There is no reroll menu.
   - The ADR cites `run:305` as reference precedent, then claims it is replaced, without showing that a gate exists in pynle to be replaced. Cut it or verify it.

4. Evidence-verification, false capability claim: Option 1's Good "`is_alive()` and the FIFOs already serialize callers". `is_alive()` (`nle_daemon.py:107-117`) is a PID-file liveness check and serializes nothing. Only the single `_run()` process is the single writer.
   - Option 2's Bad "two callers could race on the append" contradicts accepted ADR-01 and its Conventions position that nothing has more than one driving caller (`nle_daemon.py:101`, ADR-01 lines 183-185). This is a weak, partly manufactured con used to knock down Option 2.

5. Options quality (Anti-Practices "Dummy alternative", "Sprint or rush"): Option 3 (ttyrec as the record) is rejected by the ADR's own text as unable to be the record ("can only be an optional sidecar to Option 1"). That is a presented option that "does not work in context", not a competing mechanism. The genuine floor is met only by Options 1 and 2, and Option 2's Bad points are thin (finding 4, plus "play.py is unsaved scratch").
   - Ambiguity: the repo already has `nle/scripts/play.py`, and the ADR's "play.py" means an unrelated scratch driver embedded in jsonl line 46. Line 46 does embed play.py source (4 lines match). Disambiguate it.

6. Ponytail (YAGNI on the proposed mechanism):
   - The optional ttyrec sidecar flag, and its `session.ttyrec` list, has no demand evidence and an undecided default (Open point 4). Cut it. Option 3's own Bad already says the format is not jq-minable.
   - `knowledge.jsonl` (Open point 1) is a second file kind that is not requested and contradicts "exactly one jsonl per game".
   - The `violation` event kind is vacuous as specified. "Action arrived while the previous obs had `misc[0]`/`misc[1]` set" fires on every legitimate y/n answer, so it cannot separate a blind batch key from a deliberate answer. The per-step `prompt` field already carries the same signal, so `violation` duplicates it. The real failure (jsonl line 7) is not detectable daemon-side, which the ADR half-admits. Drop `violation`, or state it is a logging convenience over `logs.prompt`.
   - "Compact (about 4.84MB avoided per 2,500 turns)" compares against a per-step full-screen baseline nobody proposed storing. It also uses 2,519 = `end_turn`, a game turn, not a step count (NLE steps are keystrokes). The size of the proposed log is never estimated, so the "Good" is a sales-pitch metric.
   - Simplest shape: the per-step `logs` line, the death and note events, and the pointer file. This is about a third of what is specified.

7. Minor, verified correct (no action needed):
   - `nle_daemon.py:98`, `229-299`, `236-243`, `281-291`, `294-295`, `296` and `34`.
   - `base.py:174-175`, `265`, `272`, `311-314`, `312`, `451-452`, `494-496`, `539`, and `339` (`_episode = -1`, so a resumed process restarts at 0).
   - `winrl.cc:290-292`.
   - `nletypes.h` `NLE_MISC_SIZE 3` (line 13), `NLE_BL_ENE` and `NLE_BL_ENEMAX` at lines 35-36, X/Y at lines 21-22, and HP/HPMAX/depth/gold/AC/XP/TIME/HUNGER.
   - `turn_log.py:86-90`, `103-110`, `144`, `152`, `153`, `163-165`, `177`, `191-194`.
   - `run:134-137`, `305`, `305-321`.
   - `cursor_probe.py:424`, `443-453`, `734`.
   - `DATASET.md:145` and `nle/scripts/ttyrec.py` exist.
   - `.gitignore:219` is `game_state/`.
   - Line 1 of the jsonl contains "Read all mistake+hint records", and line 2 has `/tmp/nle-daemon`.
   - The ADR's `except Exception` consequence (`nle_daemon.py:294-295`) is accurate.
   - Status quo is not listed as a numbered option.
   - The title is from the user's view, naming the analyst and the player, but it is implementation-laden ("jsonl", "jq") because the operator specified them.
   - `Decision Drivers` opens with process narration ("Carried verbatim from `loop-discover`, brief citations corrected"). Cosmetic, and it is not a Blueprint or Mega-ADR problem.

8. DoD #5 (Realization and Review Plan) is absent. This is the general gap already carried non-blocking across ADR-01's GATE A rounds, so it is not blocking on its own here either.

Deferred certainty test: not applicable, since the ADR is not proposed as Deferred.

Rubric coverage: complete (ponytail, playradar Anti-Practices and DoD, status-quo/>=2 options, evidence verification against pynle and claude-code-nethack source, title framing, provenance including the `game_state` jsonl read at grading time, and the deferred test; the skill/agent frontmatter check does not apply and the UI and Invariants checks are skipped per the rubric).

Reject
