# Deferred

Correct but not ready to build. Each entry has an "Add when:" trigger.

## Reroll to the stat medians (ref: Character creation)

The reference rerolls a new Valkyrie until St, Dx and Co all clear their medians. pynle has no reroll mechanism: a grep of `src` and `nle` for "reroll" found nothing (the reference's is a custom build option), and `CHARACTER` is fixed at `mon-hum-neu-mal` (`nle/scripts/claude_play.py`).

Add when: the driver lets the player choose a character or a reroll mechanism exists. Then add a Setup row to the code repo `CLAUDE.md` gate table.

## Excalibur check at a fountain (ref: Loot rows)

Before `#dip` at a fountain, check for a long sword: Excalibur needs a lawful character at level 5 or higher with a long sword. `CHARACTER` is neutral, so the row cannot fire.

Add when: `CHARACTER` becomes a lawful role. Then add a Loot row to the gate table.

## Move the gate table into a play skill

REQ-005 kept a play skill deferred until the checklist outgrows one file. REQ-013 grows the gate table to 24 rows in `CLAUDE.md`, which the player loads every session; the reference keeps its table in a skill.

Add when: a rule in the table is missed because the file was too long to consult, or the Category filter no longer keeps it readable.
