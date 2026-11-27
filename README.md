# ImperatorKaseMod

A broad personal overhaul of Imperator: Rome: AI, economy, units, missions, traits, GUI, Roman
dynamic events and country setup.

**Game:** Imperator: Rome · **Mod version:** 1.4 · **Workshop ID:** `1887853440`

## What it changes

198 files across `common/`, `events/`, `gui/` and `setup/`:

| Area | Paths |
| --- | --- |
| AI | `ai_diplochance`, `ai_objectives`, `ai_plan_goals` |
| Economy | `prices`, `economic_policies`, `governor_policies`, `offices` |
| Progression | `inventions`, `ideas`, `military_traditions`, `missions` |
| Military | `units`, `unit_abilities`, `combat_tactics`, `wargoals` |
| Characters, diplomacy | `traits`, `opinions`, `defines`, `subject_types` |
| Events | `events/dhe/dhe_rome_events.txt` (Roman DHEs, e.g. *Legis Actiones*) |
| GUI | `gui/*.gui` (combat window, templates, single-unit window, animated text) |
| Setup | `setup/countries/britannia` (36 files), `iberia` (104 files) |

`common/combat_tactics/00_land.txt` and `00_naval.txt` are present but empty, clearing the
vanilla tactic entries.

## Conflicts with the standalone tweaks

This overhaul ships its own `common/units/army_*.txt`, `common/defines`, `common/combat_tactics`
and `common/governor_policies`, with numbers that differ from the small single-purpose mods. Do
**not** enable it together with them:

- `ImperatorMoreFoodInvictus` (same `common/units/*` paths, different food/attrition values)
- `ImperatorPopOutputPlus` (same `common/modifiers/*` and `common/defines` territory)
- `ImperatorBetterAppeasementStance`, `ImperatorFewerCasualties`, `ImperatorAIArmyTweaks`,
  `ImperatorMinimumLevyZero`, `ImperatorArmyAi`, `ImperatorAutoEvents`

Per file, the last mod loaded wins, so a mix silently drops whichever half loads first. The bundle
that used to repackage those tweaks (`ImperatorKaseMods`) is no longer published; pick either this
overhaul or the individual tweaks.

## Notes

- `descriptor.mod` has an empty `supported_version`, so the launcher does not filter it by game
  version; it was maintained against the 2.x line.
- This is an overhaul: expect conflicts with any mod touching the same files.
- The setup files are data for existing tags (colours, `gender_equality`, `ship_names`), not a
  map expansion.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Imperator\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
