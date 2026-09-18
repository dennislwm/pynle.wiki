---
status: Accepted
date: 2026-09-18
deciders: loop-governing agent
notes: "loop: take -- human directed narrowing Option 3 to lifecycle ownership (no replay), closing the named-pipe/input-space/observation gaps, and restoring Option 2 as a real considered option on 2026-09-18; GATE A passed, Approved; implemented and GATE C passed 2026-09-18, Accepted -- see loop-work@fff419353"
---

# User wants Claude to drive a live NetHack episode turn by turn, in-process, without losing or corrupting the run if a single call crashes or sends a bad action

## Context and Problem Statement

pynle's NLE env exposes a synchronous turn API (`step`/`reset`) as an
in-process Python object. Nothing yet lets separate Claude tool invocations
drive one continuous episode against it. Each invocation is a fresh process.
`claude-code-nethack`'s `./run` solves this out-of-process, through tmux and
screen-scraping. Its real mechanism is a persistent process that holds live
game state across calls. Each call sends one action and reads state back.
pynle needs an in-process equivalent. That equivalent must survive a crashed
or killed process, a malformed action, and a stuck episode. It must also keep
per-turn latency low and avoid unnecessary full-state serialization.

Two distinct failure modes were conflated in the first draft of this record.
A **caller disconnect** (Claude simply stops calling) is not the same event
as a **daemon crash** (the process holding the live env dies outright). A
persistent daemon that owns its own lifecycle, independent of any single
caller, absorbs the first for free -- the same way tmux's server keeps a
NetHack pty alive whether or not `./run` is currently invoked. Only the
second failure mode needs a dedicated recovery mechanism, and this record
narrows its scope accordingly.

## Decision Drivers

* `nle/env/base.py:373` -- `def step(self, action: int):` -- the full turn
  contract already exists with no forking/subprocess/pipe machinery inside
  NLE itself (grep for `fork|pipe|subprocess|Popen` in `base.py` returns
  nothing -- it is a plain in-memory object today).
* `nle/env/base.py:430` -- `def reset(self, seed=None, options=None):`
* `13pynle.wiki/CLAUDE.md:9` -- "NetHack's own save-and-restore logic already
  exists in the vendored source, so exposing it through NLE's API is flagged
  as a contained change, not a rewrite, but unverified end to end."
* `../claude-code-nethack/run:36-58` -- `send_input()`, the out-of-process
  precedent for a persistent-session, one-action-per-call exchange (tmux
  paste-buffer standing in for a named pipe).
* `../claude-code-nethack/run:296-297` -- every `./run` call re-captures the
  full pane state fresh each turn, unconditionally
  (`OUTPUT=$(tmux capture-pane -p -t "$SESSION_NAME" | python3
  "$SCRIPT_DIR/helper/cursor_probe.py" "$SESSION_NAME")`), the out-of-process
  analogue of "no unnecessary full-state serialization" being a real cost
  worth avoiding in-process.
* `../claude-code-nethack/run:147` -- `tmux has-session` liveness check
  before every send, and `run:102,110` -- `tmux kill-session` on cleanup --
  the precedent for an explicit, checkable session-liveness contract that
  the daemon side of this record must match.

### Input-space gaps (NLE action integer vs. `./run`'s literal keystrokes)

* `nle/nethack/actions.py:247-251` -- the default action list
  (`USEFUL_ACTIONS`) strips every `TextCharacters` member except `SPACE`:
  digits `0`-`9`, `+`, `-`, `'`, `"`, `$`. NetHack's quantity-prefix commands
  (e.g. `10s` to search ten times) are unreachable under this default.
  `./run`'s `send_input()` has no such filter -- it sends any literal
  character.
* `nle/nethack/actions.py:215-222` -- the base `ACTIONS` tuple never
  includes `UnsafeActions` (`HELP`, `PREVMSG`) or `WizardCommand` members at
  all. A custom `actions=` list passed to the `NLE()` constructor could in
  principle include them, since `step()` only does a list lookup
  (`base.py:394`), but whether NetHack's C layer accepts those codes outside
  wizard mode is unverified here.
* `nle/nethack/actions.py:224-244` -- twenty further `Command` members
  (`SAVE`, `QUIT`, `TRAVEL`, `OPTIONS`, `REDRAW`, `VERSION`, `WHATIS`,
  `WHATDOES`, and others) are stripped as `NON_RL_ACTIONS`.
* `nle/env/base.py:218-219` -- the `actions` constructor parameter defaults
  to `None` (which resolves to the filtered `USEFUL_ACTIONS`), but accepts
  any explicit list -- passing `nethack.ACTIONS` directly restores digits
  and the other `TextCharacters`. This closes the gap through existing
  constructor configuration, not new code.

### Observation/prompt-interception gaps

* `nle/env/base.py:595-628` (`_perform_known_steps`, called from `step()` at
  `base.py:399-401`) -- NLE auto-resolves three prompt types before Claude
  ever sees them: `xwaitforspace` (`--More--`, auto-sends Space),
  `in_getlin` (a free-text prompt -- naming an item, wishing -- always
  auto-sent ESC, per the code's own comment "Game asking for a line of
  text. We don't do that."), and `in_yn_function` (auto-declined via ESC
  unless the message matches `SKIP_EXCEPTIONS`). `./run` has no such
  interception layer -- every keystroke reaches the real game.
* `nle/env/base.py:33` -- `SKIP_EXCEPTIONS = (b"eat", b"attack",
  b"direction?", b"pray")` -- the fixed allow-list of y/n prompts NLE does
  not auto-decline by default.
* `win/rl/winrl.cc:37-42` -- confirms `xwaitforspace` required a patch to
  NetHack's own `getline.c` to expose the flag to the agent at all. This is
  vendored, working code, not a gap to close.
* `nle/env/base.py:224-230` -- `allow_all_yn_questions=True` and
  `allow_all_modes=True` are existing constructor kwargs.
  `allow_all_modes=True` skips `_perform_known_steps` during non-terminal
  play (`base.py:397-401`: `if is_game_over or not self._allow_all_modes:`)
  -- it still runs on game-over regardless of this flag, to auto-resolve
  end-of-game menus -- restoring free-text input, y/n prompts, and
  MORE-prompts to Claude's own control during normal play. This closes the
  observation/prompt gap through existing configuration, not new NLE code.
* `../claude-code-nethack/helper/cursor_probe.py:48-56` -- `./run`
  reconstructs player position from the tmux terminal cursor
  (`tmux display-message #{cursor_x},#{cursor_y}`), with a documented
  caveat that this breaks while a map-cursor prompt is still open. NLE's
  `tty_cursor` observation field carries the same information as
  structured data, unconditionally, with no such caveat.
* `../claude-code-nethack/helper/cursor_probe.py:94-108` (`is_door`) --
  `./run` disambiguates a closed door from a `+`-rendered floor item (e.g.
  a spellbook) with wall-adjacency heuristics, and the file's own comments
  record a real false positive from this session (a shop spellbook and a
  real door sharing a rendered color). NLE's `glyphs` observation field
  gives the actual internal glyph ID directly, with no text-rendering
  ambiguity to resolve. NLE's raw observations are richer than `./run`'s
  screen-scrape reconstruction, not poorer, outside the prompt-interception
  gap above.

## Considered Options

* Option 1: Persistent daemon + named pipe, lifecycle unspecified
* Option 2: NLE's own save/resume gap
* Option 3: Persistent daemon, lifecycle owned independently of any caller

### Option 1: Persistent daemon + named pipe, lifecycle unspecified

One long-running foreground Python process holds the `NLE` env object in
memory. A FIFO or named pipe carries one action in and one observation out
per external call. It needs no NLE or NetHack source changes, because
`step()` and `reset()` already form the complete turn API. This option
leaves the daemon's own operational lifetime unspecified -- nothing ties it
to surviving independent of whatever process started it.

* Good, because per-turn latency is lower than Option 2's: no full-state
  disk write happens on every turn. Crossing the pipe still needs an
  in-memory encoding step (e.g. `pickle`), so this is not a
  zero-serialization exchange.
* Good, because it requires no NLE/NetHack-side code changes.
* Bad, because with no explicit supervision, a crashed or killed daemon (or
  a daemon whose lifetime was accidentally tied to a single caller) loses
  the whole in-memory episode, with no recovery path.

### Option 2: NLE's own save/resume gap

This wiki's `CLAUDE.md` Project context already names this option. Each turn
runs as a fresh, short-lived process. State persists to disk between calls,
through NetHack's native save file (`src/save.c`, confirmed present in the
vendored source).

* Good, because crash or kill robustness is trivial. The next process
  invocation restores state from the on-disk save.
* Bad, because it pays full game-state serialization to disk on every single
  turn, even for one keystroke.
* Bad, because the wiki flags this exposure work as unverified end-to-end.
  The per-turn I/O cost is a real, unmeasured drawback.

### Option 3: Persistent daemon, lifecycle owned independently of any caller

Same in-memory daemon and per-turn IPC as Option 1, narrowed to make one
property explicit and load-bearing: the daemon is started and supervised as
a standalone background process (e.g. detached via `nohup`/its own process
group, not spawned as a child of a single Claude tool call), the same way
tmux's server persists independent of any single `./run` invocation. This
closes the dominant failure mode -- Claude disconnecting and reconnecting
later -- for free, since the daemon's in-memory state was never touched. It
does **not** attempt to survive the daemon process itself dying (crash,
OOM-kill, host reboot). That recovery is explicitly out of scope for this
option -- Option 2 covers it instead, at the cost of a full-state disk
write on every turn -- or accepted as a known, documented limitation in the
meantime, symmetric with what already happens today if tmux's own server
dies. No action-log, no replay engine, no seed-based state reconstruction.

IPC mechanics, closing the three gaps identified against `./run`'s tmux
approach, using only the standard library:

* Serialization: `pickle` the observation dict, framed with a 4-byte
  length-prefix per message. Exact round-trip for numpy arrays, no bespoke
  wire format.
* Liveness: the daemon writes its PID to a small file on startup. The
  caller checks `os.kill(pid, 0)` before writing to the pipe -- the stdlib
  equivalent of `tmux has-session` (`run:147`).
* Reader/writer discipline: two FIFOs, one per direction, each with exactly
  one reader and one writer, which is what POSIX already guarantees for
  that shape. A cross-process lock (`fcntl.flock`) is not added, because
  nothing in this project has more than one caller driving an episode at
  once. Add it if that ever becomes real.

Constructor configuration needed to close the input-space and
prompt-interception gaps identified above -- no new NLE code, existing
kwargs only: `actions=nethack.ACTIONS` (restores digits and other
`TextCharacters`) and `allow_all_modes=True` (restores free-text input,
y/n prompts, and MORE-prompts to Claude's own control). `UnsafeActions` and
`WizardCommand` remain out of scope -- reachability of those codes through a
custom `actions=` list is unverified.

`allow_all_modes=True` stops NLE from auto-answering a prompt, but Claude
still needs to see that one is open. That signal is not in the default
`observation_keys` tuple. The daemon must also add `"misc"` to
`observation_keys` -- `NLE_MISC_SIZE` is 3 (`include/nletypes.h:13`), and
the daemon takes the whole field rather than singling out individual
values: `misc[0]`/`misc[1]`/`misc[2]` map to
`in_yn_function`/`in_getlin`/`xwaitingforspace` (`win/rl/winrl.cc:290-292`).
This record does not evaluate the separate, larger `internal` field
against anything else; `misc` alone is what this option needs.

* Good, because it survives the dominant failure mode (caller disconnect)
  with zero new machinery -- no log, no replay, no seed-determinism
  question to resolve.
* Good, because every IPC gap closes with a stdlib primitive already used
  elsewhere in this record's evidence (`pickle`, `os.kill`, POSIX FIFOs).
* Good, because the input-space and prompt-interception gaps close through
  existing constructor kwargs, not new engineering.
* Bad, because it does not survive the daemon process itself dying --
  Option 2 covers that failure mode instead, at the cost of a full-state
  disk write on every turn. This option deliberately does not take that
  trade-off.
* Bad, because typing multi-character free text (e.g. a wish) still costs
  one `step()` call per character. `./run` can batch a whole string into
  one shell invocation. This option cannot, without added batching logic
  that is not built here.

## Decision Outcome

Chosen option: Option 3, a persistent daemon whose lifecycle is owned
independently of any caller. It resolves the failure mode this record's
own evidence shows is dominant -- a caller disconnecting and reconnecting
later -- using only standard-library primitives, with no bespoke
persistence engine. Recovery from the daemon process itself dying is
explicitly out of scope for this option; Option 2 covers that failure mode
instead, at the cost of a full-state disk write on every turn, which this
record does not choose. This is a smaller commitment than an earlier draft
of Option 3 (action-log replay), which built recovery machinery for a
failure mode -- caller disconnect -- that turned out to need none.

### Consequences

* Good, because the daemon requires no new persistence subsystem: PID-file
  liveness, `pickle`-over-FIFO framing, and POSIX single-reader/single-writer
  pipes are all it needs.
* Good, because closing the input-space and prompt-interception gaps is a
  constructor-configuration concern (`actions=nethack.ACTIONS`,
  `allow_all_modes=True`), not new code.
* Bad, because a daemon crash is a real, accepted gap in this option --
  episode loss on daemon death is a known limitation. Option 2 solves this
  specific failure mode, at the cost of a full-state write every turn;
  this record does not take that trade-off.
* Bad, because `WizardCommand`, `UnsafeActions`, and multi-character
  free-text batching remain unreachable or costlier than `./run`'s
  equivalent. None of these block the stated problem (surviving a
  crashed/killed caller connection and a malformed action), but they are
  real, disclosed narrowings of what Claude can do compared to `./run`.
* Bad, because `actions=nethack.ACTIONS` remaps every action integer, not
  just adds new ones past the default's range: `len(ACTIONS)` is 121
  members against the default `USEFUL_ACTIONS`'s 86
  (`121 - 20 NON_RL_ACTIONS - 16 TextCharacters + 1 re-added SPACE = 86`,
  confirmed against the installed package), and `USEFUL_ACTIONS` is built
  by removing members from `ACTIONS` and re-appending `SPACE` at the end,
  not preserving `ACTIONS`'s own order. No current consumer of this
  project depends on a stable action-index numbering (no trained policy,
  no logged replay tooling yet), so this is disclosed here, not fixed with
  a remapping shim.

## Gate C Findings

### 2026-09-18 -- Pass (Accepted)

Second round, after a prior Reject (below) on the same diff. The prior
BLOCKING finding -- an out-of-range action crashed the daemon and hung the
caller forever -- is resolved: `_run()`'s dispatch now validates the action
and wraps step/reset in try/except, returning a structured error response
instead of dying; `call()` gained a `timeout=30` and raises on a
daemon-reported error. Independently reproduced: `action=999999` now raises
`RuntimeError` in the caller with the daemon staying alive, confirmed both
via a fresh out-of-pytest repro and the new `test_malformed_action_survives`
test. `make test` (237 passed, 7 skipped), `make check-pins`, idempotency
(`test_start_twice_raises`), and README documentation all pass.

Non-blocking: the broad `except Exception` in `_run()`'s dispatch also
swallows non-malformed-action failures (e.g. an internal engine error on a
valid action) without a `ponytail:`-style ceiling comment marking that as a
deliberate scope choice -- worth a comment in a future revision, not
required to pass.

Coverage: complete. Duplication: none found. Simplicity: N/A. Rubric
coverage: complete.

### 2026-09-18 -- Reject (daemon dies and caller hangs on a malformed action)

* BLOCKING: sending an out-of-range action (e.g. `action=999999`) crashed
  the daemon process inside an unguarded `env.step()` call in `_run()`'s
  loop, and `call()` had no timeout on its FIFO read -- the caller hung
  forever with total episode loss and no error signal. Directly contradicts
  this record's own Context ("must survive ... a malformed action") and
  Consequences ("None of these block the stated problem (surviving a
  crashed/killed caller connection and a malformed action)"). Reproduced
  directly, not inferred from reading the code. No test exercised an
  invalid action.

Rubric coverage: complete

## Gate A Findings

### 2026-09-18 -- Pass (misc/internal claim simplified; Approved)

The false "already duplicated in `blstats`" claim from the prior Reject is gone, replaced with a shorter, verified statement: `NLE_MISC_SIZE` is 3 (`include/nletypes.h:13`, confirmed exact), the daemon takes the whole `misc` field rather than singling out individual values, and `misc[0]`/`misc[1]`/`misc[2]` map to `in_yn_function`/`in_getlin`/`xwaitingforspace` (`win/rl/winrl.cc:290-292`, confirmed exact). No claim is made about `internal`'s relationship to anything else -- an explicit non-claim, not an assertion needing verification. Regression check: only the frontmatter status and this one paragraph changed since the last-committed Reject; everything else is byte-identical to the prior Pass content.

Two non-blocking findings carried forward unchanged across three GATE A rounds now: Option 1 and Option 3 remain not genuinely distinct mechanisms (the record clears the >=2-genuine-options floor only because Option 2 is present and different); this wiki's ADR practice still has no Definition-of-Done Criteria #5 (Realization and Review Plan) language anywhere, a general format gap, not unique to this record. One cosmetic note: the frontmatter `notes:` line was stale relative to this specific fix -- updated in this revision.

Rubric coverage: complete

### 2026-09-18 -- Reject (post-Pass addendum: misc/internal duplication claim unverified)

* BLOCKING: Option 3's new paragraph on the `internal` observation field claims `uhunger` and `urexp`/score are "already duplicated in `blstats`" via `NLE_BL_HUNGER` (`include/nletypes.h:42`) and `NLE_BL_SCORE` (`include/nletypes.h:30`). Verified against `win/rl/winrl.cc` and the NetHack source it wraps: this is false, not merely unverified.
  - `internal[7]` = raw `u.uhunger` (`winrl.cc:285`), an integer point counter (`include/you.h:298`, "int uhunger", decremented per turn into the thousands -- e.g. `src/eat.c:2850`). `blstats[NLE_BL_HUNGER]` is filled with `u.uhs` (`win/rl/winrl.cc:557`, `blstats_[NLE_BL_HUNGER] = u.uhs;`), a *different* field (`include/you.h:299`, "unsigned uhs; /* hunger state */") holding a small discrete state (`NOT_HUNGRY`/`SATIATED`/`FAINTING`/`STARVED`, set in `src/eat.c:120,2906,2968,3005,3071`). These are not duplicates: `uhs` is a coarse derived category of `uhunger`, losing the exact point value.
  - `internal[8]` = raw `u.urexp` (`winrl.cc:286-287`), whose own inline comment reads "score (careful! check botl_score() and end.c)" -- the source itself flags this as not interchangeable with the displayed score. `blstats[NLE_BL_SCORE]` is filled with `botl_score()` (`win/rl/winrl.cc:544`), a derived value (`src/botl.c:368-381`: gold count + `u.urexp` + a deepest-level bonus term) -- not equal to raw `u.urexp` alone.
  - This violates this wiki's own evidence-verification rule: a claim about cited code's output shape was written into a Considered Option (Option 3) checked only against the existence of the `NLE_BL_HUNGER`/`NLE_BL_SCORE` macro names, not against the actual assigned values. The claim is asserted as flat fact ("both already duplicated"), no hedge, and is wrong. This is Reject-worthy, not a nitpick.
  - The `deepest_lev_reached`/`stairs_down` disclaimer immediately after ("this record does not evaluate whether those two are redundant with anything else and makes no claim either way") is fine as written -- an explicit non-claim, not itself in error.
* Non-blocking, confirmed correct: the `len(ACTIONS)`/`USEFUL_ACTIONS`/`NON_RL_ACTIONS` Consequences bullet is fully verified against the installed package: `len(actions.ACTIONS) == 121`, `len(actions.USEFUL_ACTIONS) == 86`, `len(actions.NON_RL_ACTIONS) == 20`, 16 `TextCharacters` members in `ACTIONS`, arithmetic `121 - 20 - 16 + 1 == 86` holds, and `USEFUL_ACTIONS` does not preserve `ACTIONS`'s relative order (`SPACE` is moved to the end, after `QUOTE`/`DOLLAR`). No fix needed for this bullet.
* Two non-blocking findings from the prior Pass entry still stand uncorrected (Option 1/3 not genuinely distinct; no DoD Criteria #5 language anywhere in this wiki's ADR practice) -- carried forward again, still not required to block on their own.

Rubric coverage: complete

### 2026-09-18 -- Pass (Option 2 restored)

Option 2 restored as a genuine considered option, resolving the prior
Reject's blocking finding (record had collapsed to one genuine mechanism
after Option 2's deprecation). Two citation-accuracy findings from the
prior Reject were also fixed: the `allow_all_modes=True` claim no longer
overstates that `_perform_known_steps` is skipped "entirely" (correctly
scoped to non-terminal play now), and the `TextCharacters` strip
enumeration now includes `$` (DOLLAR). All citations re-verified fresh
against source, all confirmed exact.

Two non-blocking findings carried forward: (1) Option 1 and Option 3
remain not genuinely distinct from each other -- Option 1 is strictly
dominated by Option 3 with no offsetting benefit, and functions as an
incomplete draft of the chosen option rather than a real competing
alternative, even though the record's overall option count now clears the
floor via Option 2. Worth trimming to two options (2 and 3) in a future
revision; not required to pass this gate. (2) This wiki's ADR practice has
no Definition-of-Done Criteria #5 (Realization and Review Plan) language
anywhere -- a general gap in this wiki's ADR format, not unique to this
record.

Rubric coverage: complete

### 2026-09-18 -- Reject

* BLOCKING: Options 1 and 3 are not genuinely distinct mechanisms. Both are
  "persistent daemon + named-pipe IPC"; the only stated difference is
  lifecycle supervision specified (Option 3) vs. unspecified (Option 1),
  which is an unfinished version of the same design, not a competing one.
  Option 1's one claimed differentiator -- "the lowest [latency]... through
  a zero-copy, zero-serialization exchange" -- is unverified and almost
  certainly false for this transport: NLE's observation is a dict of numpy
  arrays (`nle/env/base.py:35-50`), and a FIFO between two OS processes
  cannot carry that without some encoding step. With that claim removed,
  the record presents one genuine mechanism post-Option-2-deprecation,
  failing this wiki's own ">= 2 genuine mechanisms" floor and matching the
  referenced ADR methodology's "Sprint or rush" anti-practice and DoD
  Criteria #2 ("decided between at least two options, and compared them
  systematically?"). Needs a real second mechanism (e.g. Unix domain
  socket transport, or an in-process thread/asyncio-task model instead of
  a separate OS daemon) before this clears GATE A.
* Decision Driver overstates `allow_all_modes=True`'s effect: the guard at
  `base.py:397-401` is `if is_game_over or not self._allow_all_modes:` --
  `_perform_known_steps` is skipped only during non-terminal play, not
  "entirely" as claimed; it still runs on game-over regardless of
  `allow_all_modes`.
* Decision Driver's `TextCharacters` strip enumeration ("digits 0-9, +, -,
  ', \"") omits `DOLLAR` (`$`, "Also SEEGOLD"), also a `TextCharacters`
  member stripped by the same code path (`actions.py:247-251`) -- the
  parenthetical reads as exhaustive and isn't.
* Minor citation drift: `_perform_known_steps` is called from
  `base.py:399-401`, not `397-400` as cited (397 is the preceding
  `is_game_over` assignment).

Rubric coverage: complete

