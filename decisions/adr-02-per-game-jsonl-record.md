---
status: Rejected
date: 2026-09-19
deciders: loop-governing agent
notes: "loop: research brief from loop-inbox 2026-09-19 (operator: one jsonl file per game, resume appends, minimal skeleton offered as a starting point, discover proposes the schema); GATE A Reject 2026-09-19, see Gate A Findings"
---

# User (the analyst, and the player through notes) wants each claude-play game recorded in exactly one jsonl file that survives save/resume, stays compact, and can be mined with jq

## Context and Problem Statement

Today `game_state/001_nle_daemon.jsonl` (untracked, `13pynle/.gitignore:219`)
is written by the player by hand, after the fact: 46 lines, 20,705 bytes,
1 schema, 1 run, 7 mistake, 17 insight, 7 hint, 3 level, 5 item_id and 1 tool
record. It holds no per-turn data and nothing links it to a game across a
resume. The analyst cannot ask "HP by turn", "which batches hit a prompt" or
"cause of death" without reading prose.

Operator requirements for this record: exactly one jsonl file per game; a
resumed game appends to the same file (REQ-001); in-game data is first class;
protocol violations are logged (detecting a batch into a prompt or near a
peaceful is in scope only as far as logging needs it); the operator's minimal
skeleton `{"game":{"name","metadata"},"logs":{},"event":{"death","note"}}` is
a starting point, not a constraint; `001_nle_daemon.jsonl` is a placeholder
until a schema lands. NLE's built-in ttyrec cannot be the one file (its name
embeds the process id, see Decision Drivers).

## Decision Drivers

Carried verbatim from `loop-discover`, brief citations corrected where wrong.
Checked again by the loop at drafting: `nle_daemon.py:98`, `229-299`,
`236-243`, `281-291`, `294-295` and `base.py:494-496`.

### Reference precedent (`claude-code-nethack`)

* `helper/turn_log.py:144` -- `def log_turn(keys: str, output: str, log_path: str = None, pending_prompt: str = "") -> dict | None:`
* `helper/turn_log.py:193-194` -- `with open(log_path, "a") as f: f.write(json.dumps(entry) + "\n")`
* `helper/turn_log.py:86-90` -- entry is `{"t","dlvl","hp","hp_max","pw","pw_max","ac","xp","gold"}` plus `row`/`col`. `turn_log.py:152,153,163-165,177,191-192` add `keys`, `subgoal`, `protocol_violation[_prompt]` + `pending_prompt`, and `died`.
* `run:134-136` -- `mkdir -p game_state`, then `attempt=$(( $(ls game_state/turn_log_*.jsonl ... | wc -l) + 1 ))`, then `echo "game_state/turn_log_$(printf '%03d' "$attempt").jsonl" > game_state/.current_turn_log`. Only `--init` writes the pointer; there is no per-game identity beyond the file counter. The pointer is read at `turn_log.py:103-110`.
* `run:305` -- `STAT_GATE_FILE="$SCRIPT_DIR/game_state/.stat_gate"`. Pass/fail logic at `run:305-321`, reset at `run:137`; gates St/Dx/Co against 18/13/17 on a character-reroll menu.
* `helper/cursor_probe.py:734` -- `view_path = attempt_path("game_view", "html")`. A derived render; skipped.
* `helper/cursor_probe.py:443-453` (corrected from the brief's `:452`) -- `current_frame_path` builds `prefix = "last_frame" if dlvl is None else f"last_frame_dlvl{dlvl}"`, resolved through `attempt_path` (`:424-437`). The frame is a per-attempt, per-Dlvl `.txt`, overwritten, not appended: a diff cache for "new:" tiles, not an archive.

### pynle facts

* `nle/env/base.py:174-175` -- `save_ttyrec_every=0,` / `savedir=None,`
* `nle/env/base.py:312` -- `ttyrec_prefix = "nle.%i.%%i" % os.getpid()`; file name `nle.<pid>.<episode>.ttyrec<ver>.bz2` (`base.py:311-314`).
* `nle/env/base.py:451-452` -- `reset()` increments the episode counter and records only when `episode % save_ttyrec_every == 0`. A resumed process starts at episode 0 again. `base.py:265` `os.makedirs` has no `exist_ok`; a repeat is caught by `except FileExistsError` at `base.py:272`.
* `nle/scripts/nle_daemon.py:236-243` (corrected from the brief) -- the daemon never passes `save_ttyrec_every` or `savedir`, so ttyrec is off today.
* Game identity across save/resume: `nle/env/base.py:494-496` -- "A later NLE constructed with the same `vardir` and the same `character` resumes this episode automatically on its first reset()". Identity is `(vardir, character)`. The daemon passes `vardir=pipe_dir` (`nle_daemon.py:242`); `pipe_dir` is "the daemon's real identity" (`nle_daemon.py:98`). Run 1 used `/tmp/nle-daemon` (jsonl line 2), reused by every game, so it cannot name a game file.
* `nle_daemon.py:229-299` -- `_run()` is a single-process loop. `obs, reward, done, truncated, info` are in scope at `:288`, before the response is written at `:296`. Invalid-action rejection is at `:281-287`. Death is `done` plus `info["end_status"]` (`base.py:367-369`).
* The daemon sees one action int per `step`, never the caller's batch boundaries (`_send` at `nle_daemon.py:200-218` carries no call id). A batch into a prompt is detectable only as "action arrived while the previous obs had `misc[0]` (`in_yn_function`) or `misc[1]` (`in_getlin`) set". `misc` is in `DEFAULT_OBSERVATION_KEYS` (`nle_daemon.py:34`); mapping per ADR-01 (`win/rl/winrl.cc:290-292`).
* `include/nletypes.h:35-36` -- `#define NLE_BL_ENE 14`, `#define NLE_BL_ENEMAX 15` (pw/pw_max are in `blstats`). Position `NLE_BL_X 0` / `NLE_BL_Y 1` (`:21-22`). Also `HP 10`, `HPMAX 11`, `depth 12`, `gold 13`, `AC 16`, `XP 18`, `TIME 20`, `HUNGER 21`.
* Size: 24 x 80 = 1,920 bytes per screen; 1,920 x 2,519 turns (run 1) = 4,836,480 bytes, about 4.84MB.
* `DATASET.md:145` is only a `TtyrecDataset` usage example and `nle/scripts/ttyrec.py` handles ttyrec files: neither is a game-record schema, nothing to reuse.

## Considered Options

* Option 1: jsonl written by `NLEDaemon._run()`, one top-level key per line
* Option 2: jsonl written by a driver script
* Option 3: NLE's built-in ttyrec as the record

### Option 1: jsonl written by `NLEDaemon._run()`

The daemon appends to one file per game. Identity: a pointer file
`<pipe_dir>/game.log` holding the jsonl path, created by `_run()` on first
start with the next free `game_state/NNN_<name>.jsonl` and reused if it
exists. It lives and dies with the save file, since both sit in `pipe_dir`,
and copies `.current_turn_log` (`run:136`). A `reset` while no save file
exists allocates a new NNN, so a fresh game on a used `pipe_dir` never appends
to an old file; `_run()` writes a `session` line on each start or resume.
Self-reported notes need a new `"note"` command in `_run()`, exposed through
`NLEDaemon` only (Conventions.md: one door in). An optional ttyrec sidecar
(`save_ttyrec_every`, `savedir`) may run behind a flag; the `session` line
lists its file names, so the jsonl stays the single per-game index.

* Good, because there is one writer and no lock: `is_alive()` and the FIFOs
  already serialize callers.
* Good, because it sees every step and owns game identity regardless of which
  driver is in use.
* Bad, because it cannot see batch boundaries; violation detection is limited
  to "action arrived while the previous obs showed a prompt", enough for
  logging, not enforcement.
* Bad, because it changes the daemon protocol (a new `note` command).

### Option 2: jsonl written by a driver script

A `play.py`-style driver appends the record from the caller's side.

* Good, because it sees batch boundaries and can log "batch into prompt"
  exactly, with no daemon change.
* Bad, because `play.py` is unsaved scratch today, surviving only as embedded
  source in jsonl line 46; every driver reimplements the writer.
* Bad, because two callers could race on the append, and game identity across
  resume needs the pointer-file logic repeated in the driver.

### Option 3: NLE built-in ttyrec as the record

Turn on `save_ttyrec_every` and `savedir`.

* Good, because it is complete, lossless replay from code that already exists.
* Bad, because files are named by process id, so one resumed game becomes N
  files; the format is bz2 binary, not `jq`-minable, and holds no mistakes,
  notes or death text. It can only be an optional sidecar to Option 1.

## Proposed schema (belongs to Option 1)

Each line is `{"<key>":{...}}`, so a resume appends one line and nothing is
nested. `jq -c 'select(has("event"))'` selects by key.

* `{"game":{"name","metadata":{"schema":1,"character","vardir","seeds","creation":{...}}}}` -- once, first line. `seeds` from `env.get_seeds()` (`base.py:539`); `creation` (blstats at start, pw/pw_max included) replaces `.stat_gate`.
* `{"session":{"pid","resumed","start_turn","ttyrec":[...]}}` -- one per daemon start or resume.
* `{"logs":{"t","dlvl","hp","hpmax","pw","pwmax","ac","xp","gold","x","y","action","msg","prompt"}}` -- one per step; `prompt` from `misc`; `action` is an index into `nethack.ACTIONS`.
* `{"event":{"kind","t","dlvl",...}}` -- `kind` is `death`, `note`, `violation`, `level` or `mistake`. Death and level events carry the full screen; per-step logs carry none.

The operator's skeleton is the base. Additions: `session`, and a `kind`
discriminator inside `event`. Extension policy: readers ignore unknown keys,
and `game.metadata.schema` is an integer version; no empty placeholder keys.

## Decision Outcome

Proposed (pending GATE B): Option 1, with the ttyrec sidecar optional behind
a flag. It is the lowest rung that holds: stdlib `json` in an existing single
process, a pointer file copying the reference's `.current_turn_log`, no new
dependency. Option 3 cannot be the record (pid-named, N files per game,
binary). Option 2 is kept as the fallback if batch-boundary detail turns out
to matter more than a single writer.

### Consequences

* Good, because the analyst gets per-step data and events in one queryable
  file per game, compact by default (about 4.84MB avoided per 2,500 turns).
* Good, because save/resume appends to the same file with no nesting rewrite.
* Bad, because the daemon protocol grows a `note` command.
* Bad, because the write must sit outside the broad `except Exception` at
  `nle_daemon.py:294-295` (its comment says "keep the daemon and episode
  alive"): a log-write failure inside that try would come back as a fake
  rejected request. Place it outside, or catch it separately. (Discover's
  finding, reframed here from a defect to a consequence.)

### Open points for GATE B

1. **Cross-game records.** `insight`, `hint`, `tool` and `item_id` records in
   `001_nle_daemon.jsonl` are cross-game ("Read all mistake+hint records
   before playing", line 1); `mistake`, `level` and `run` map into a game
   file. Proposal: a non-game `game_state/knowledge.jsonl` holding the
   cross-game types in the same one-key-per-line shape. This adds a second
   file kind beside "exactly one jsonl per game". Alternative: leave 001 as
   is and rename it. Keep the `play.py` source in its `tool` record (line 46).
2. **Placeholder keys.** This proposal rejects empty pre-declared keys,
   overriding the operator's stated preference; readers ignore unknown keys.
3. **One key per line** replaces the operator's single nested object, which
   cannot be appended to on resume.
4. **ttyrec sidecar default**: off today (`nle_daemon.py:236-243`); on or off
   by default is the operator's call.

## Gate A Findings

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
