# Conventions

Code-level and implementation decisions. Flat reference table -- no triage, no lifecycle.

| Convention | Reason | Location |
|---|---|---|
| Interact with a live daemon through `NLEDaemon` exclusively. The client-side wire protocol (PID-file liveness, spawn/shutdown, framed request/response) lives directly in `NLEDaemon`'s methods -- there is no `start`/`stop`/`call`/`is_alive` module-level function to reach it through instead. | The first cut had these as free module functions, public by accident of build order (no class existed yet), never a reviewed design decision -- GATE C for REQ-002 tested wire protocol and daemon behavior, never Python symbol shape. A `_`-prefixed rename was tried first but rejected: Python doesn't enforce that convention, so `nle_daemon._start(...)` remained exactly as callable as `start(...)` was -- naming alone doesn't stop drift between two calling conventions. Moving the logic (not duplicating it -- the free functions were deleted) into the methods makes `NLEDaemon` structurally the only path to this logic. The low-level wire-format helpers (`_read_framed`, `_write_framed`, `_action_fifo_path`, etc.) stay as module functions since the daemon process itself (`_run()`) also needs them -- those have two real callers, not one. | `13pynle` `nle/scripts/nle_daemon.py`, `nle/tests/test_nle_daemon.py`, `README.md` |
