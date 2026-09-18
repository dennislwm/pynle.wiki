---
status: Rejected
date: 2026-09-18
deciders: loop-governing agent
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

## Decision Drivers

* `nle/env/base.py:373` -- `def step(self, action: int):` -- the full turn
  contract already exists with no forking/subprocess/pipe machinery inside
  NLE itself (grep for `fork|pipe|subprocess|Popen` in `base.py` returns
  nothing -- it is a plain in-memory object today).
* `nle/env/base.py:430` -- `def reset(self, seed=None, options=None):`
* `nle/env/base.py:480` -- `def seed(self, core=None, disp=None, reseed=False, lgen=None):`
* `nle/env/base.py:512` -- `self.nethack.set_initial_seeds(core, disp, reseed, lgen)`
* `nle/env/base.py:515` -- `def get_seeds(self):` -- deterministic
  seed-based replay is a real, already-wired capability, not speculative.
* `13pynle.wiki/CLAUDE.md:9` -- "NetHack's own save-and-restore logic already
  exists in the vendored source, so exposing it through NLE's API is flagged
  as a contained change, not a rewrite, but unverified end to end."
* `../claude-code-nethack/run:36-58` -- `send_input()`, the out-of-process
  precedent for a persistent-session, one-action-per-call exchange (tmux
  paste-buffer standing in for a named pipe).
* `../claude-code-nethack/run:167-210` -- every `./run` call re-captures the
  full pane state fresh each turn (`tmux capture-pane`), the out-of-process
  analogue of "no unnecessary full-state serialization" being a real cost
  worth avoiding in-process.

## Considered Options

* Option 1: Persistent daemon + named pipe
* Option 2: NLE's own save/resume gap
* Option 3: Persistent daemon + deterministic action-log replay

### Option 1: Persistent daemon + named pipe

This option reframes `claude-code-nethack`'s `./run` without tmux or
screen-scraping. One long-running foreground Python process holds the `NLE`
env object in memory. A FIFO or named pipe carries one action in and one
observation out per external call. It needs no NLE or NetHack source
changes, because `step()` and `reset()` already form the complete turn API.

* Good, because per-turn latency is the lowest of the three options, through
  a zero-copy, zero-serialization exchange.
* Good, because it requires no NLE/NetHack-side code changes.
* Bad, because a crashed or killed daemon loses the whole in-memory episode,
  with no recovery path.

### Option 2: NLE's own save/resume gap

This wiki's `CLAUDE.md` Project context already names this option. Each turn
runs as a fresh, short-lived process. State persists to disk between calls,
through NetHack's native save file.

* Good, because crash or kill robustness is trivial. The next process
  invocation restores state from the on-disk save.
* Bad, because it pays full game-state serialization to disk on every single
  turn, even for one keystroke.
* Bad, because the wiki flags this exposure work as unverified end-to-end.
  The per-turn I/O cost is a real, unmeasured drawback.

### Option 3: Persistent daemon + deterministic action-log replay

This option uses the same in-memory persistent process and per-turn IPC as
Option 1, for speed. It does not rely only on the process staying alive. A
supervisor appends each *validated* action, plus the episode's seed pair, to
a small append-only log after every turn. If the process crashes or is
killed, the supervisor starts a fresh env with the same seed. It then
replays the logged actions through `step()` to reconstruct the current
state, instead of restoring a full NetHack save file.

* Good, because it survives a crashed or killed process, through replay from
  the log. It also rejects a malformed action before the log records it, so
  replay never re-executes a bad action.
* Good, because the per-turn cost is appending one small integer to the log.
  This costs less than Option 2's full-state write on every turn. The
  expensive full-state recovery path only runs after a rare crash.
* Bad, because replay time grows with episode length, unless bounded by
  periodic checkpoints, for example a native save-file snapshot every N
  actions. This checkpoint design still needs a decision at implementation
  time.

## Decision Outcome

Chosen option: Option 3, persistent daemon plus deterministic action-log
replay. It is the only option that meets both evaluation criteria at once.
It matches Option 1's per-turn latency, through an in-memory daemon with no
per-turn full-state serialization. It also matches Option 2's crash
robustness, since it recovers after a kill. Unlike Option 2, it avoids a
full disk write on every single action.

### Consequences

* Good, because the per-turn cost stays cheap: it appends one action to a
  log. The episode remains recoverable after a crash.
* Good, because it reuses NLE's already-wired seeding primitives
  (`seed`/`get_seeds`) rather than requiring new NLE/NetHack-side code.
* Bad, because replay time grows without bound as episode length increases,
  unless a periodic checkpoint is designed in, for example a native
  save-file snapshot every N actions. This design point remains open.
* Bad, because the malformed-action rejection path must reject before it
  appends to the log. An incorrect implementation breaks the replay
  guarantee.

## Gate A Findings

**Verdict: Reject**

1. Miscited Decision Driver: `../claude-code-nethack/run:167-210` is cited to support "every `./run` call re-captures the full pane state fresh each turn (`tmux capture-pane`)." The only `tmux capture-pane` call inside that line range (line 202) is truncated with `| head -1` (a single line, used only for pending-prompt detection) and is itself conditional on `if [ "$#" -gt 0 ]` -- it is neither "the full pane state" nor "every `./run` call." The actual unconditional, untruncated full-pane capture that would support this claim is at `run:296-297` (`tmux capture-pane -p -t "$SESSION_NAME" | python3 "$SCRIPT_DIR/helper/cursor_probe.py" "$SESSION_NAME"`), outside the cited span. Re-cite the correct line range (or the correct claim for lines 167-210, which is the pending-prompt-detection behavior) before this Decision Driver can stand as verified evidence.
2. Non-blocking: add a Realization/Review trigger for the open "periodic checkpoint cadence" design point named in Consequences (e.g., tie it to a follow-on REQ or state it must be resolved before/at implementation), per the ADR methodology's Definition-of-Done criterion 5.
3. Non-blocking, for implementation planning: consider whether Option 1 (daemon) plus a periodic-only native `save.c` checkpoint (bounded turn loss on crash, no bespoke action-log/replay engine) meets the same drivers with less new code than Option 3's full deterministic-replay subsystem.

Rubric coverage: complete
