# Requirements

Tracked requirements. Status is open; common values are `Open`, `In Progress`, `Done`, and `Deferred`. A `Deferred` requirement has a corresponding `## REQ-NNN` section in `Deferred.md`.

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | NLE has no save/resume API, unlike `claude-code-nethack`'s `./run`, whose persistent tmux session gives it resume-after-restart for free. Close this parity gap by exposing NetHack's existing native save/restore logic (`src/save.c`) through NLE's Python API -- reusing the vendored mechanism, not reimplementing state serialization. | Open | Surfaced during ADR-01 discussion (`decisions/adr-01-live-episode-turn-driver.md`, Option 2, deprecated there in favor of this REQ); independent capability gap, not gated on ADR-01's own outcome. Native save/restore logic exists in the vendored source (`src/save.c`, confirmed present) but is not exposed through NLE's env API. This wiki's `CLAUDE.md` Project context flags exposing it as "a contained change, not a rewrite, but unverified end to end." Not an ADR candidate: the only plausible alternative (reimplementing state serialization from scratch) is dominated outright by reusing the existing native mechanism, so there is no genuine second option to weigh. loop: take. |
