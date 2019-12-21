# Usage
As of skillswapper 2.0, skills can now (and only be) changed mid-run via chat commands (note: chat, not the console). These skills will persist throughout the run, and can be swapped repeatedly.

## Notes
* Since some skills have the same name as other skills, using `/swap` may not result in the correct skill. To get around this, use `/swapi` along with the skill index
* Skill slots can be referred to by various aliases
* Some skills may cause it's skill slot to break, and prevent further replacement; restarting the game may be required to fix it

## Commands
### /swap
Swaps out `<skill_slot>` for the first skill found with name `<skill_name>`

usage: `/swap <skill_slot> <skill_name>`

### /swapi
Swaps out `<skill_slot>` for the `<skill_index>`th skill

usage: `/swapi <skill_slot> <skill_index>`

### /reset
Resets `<skill_slot>` back to it's original skill

usage: `/reset <skill_slot>`

## Skill slots
Using any of the following values will suffice for the `<skill_slot>` parameter

Left click/Primary:
* 0 (zero)
* left
* p
* primary


Right click/Secondary:
* 1
* right
* s
* secondary

Shift/Utility:
* 2
* shift
* u
* utility

R/Special:
* 3
* r
* sp
* special