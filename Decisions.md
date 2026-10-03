# Decisions

Index of Architectural Decision Records (ADRs). Full records live in `decisions/`.

| ADR | Title | Status |
|---|---|---|
| [adr-01](decisions/adr-01-live-episode-turn-driver.md) | User wants Claude to drive a live NetHack episode turn by turn, in-process, without losing or corrupting the run if a single call crashes or sends a bad action | Accepted |
| [adr-02](decisions/adr-02-per-game-jsonl-record.md) | User (the analyst, and the player through notes) wants each claude-play game recorded in one jsonl file per game that survives save/resume and can be mined with jq | Accepted |
| [adr-03](decisions/adr-03-gate-registry.md) | User (the player, Claude) wants what each game teaches turned into gate rows, with the ones code can detect enforced by the driver, so a mistake made once is not made again | Accepted |
| [adr-04](decisions/adr-04-turn-classification-breakdown.md) | User (the analyst, and secondarily the player, Claude) wants to see where a claude-play game's turns went, per dungeon level | Rejected |
| [adr-05](decisions/adr-05-frontier-navigation-aid.md) | User (the player, Claude) wants a computed navigation aid -- the nearest unexplored direction and the nearest safe dead end -- so moving through a level doesn't require re-deriving frontier locations or retreat routes from a raw ASCII screen by eye on every move | Accepted |
| [adr-06](decisions/adr-06-pre-action-judge.md) | User (the player, Claude, and the analyst) wants breaches of rules the existing gates do not check to be caught before a batch is sent, with every refusal or flag recorded for the analyst | Rejected |
