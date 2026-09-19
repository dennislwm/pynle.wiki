# Decisions

Index of Architectural Decision Records (ADRs). Full records live in `decisions/`.

| ADR | Title | Status |
|---|---|---|
| [adr-01](decisions/adr-01-live-episode-turn-driver.md) | User wants Claude to drive a live NetHack episode turn by turn, in-process, without losing or corrupting the run if a single call crashes or sends a bad action | Accepted |
| [adr-02](decisions/adr-02-per-game-jsonl-record.md) | User (the analyst, and the player through notes) wants each claude-play game recorded in exactly one jsonl file that survives save/resume, stays compact, and can be mined with jq | Rejected |
