# GrimWorld 40,000 - Masters of Mankind [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Unofficial Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Masters of Mankind](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Masters of Mankind brings the relics of the Imperium's highest
rulers to the GrimWorld collection: the armour and weapons of the
Emperor, Constantin Valdor and Malcador the Sigillite, Vulkan's
autoforge to make them, and the Legion of the Damned.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

- Three relic armour sets, each with armour, headgear and (for the
  Emperor and Valdor) shoulders: the One True Armor and Emperor's
  laurels, the Corinthine Warplate, and the Robes of Malcador with
  Malcador's hood. Paintable and pre-painted variants, recolourable
  through the three-channel colour mask.
- Set bonuses for a full set: Holy Light (a golden aura that
  inspires nearby allies), Valdor's shield, and the Wisdom of
  Malcador with the Will of the Sigillite ability.
- The One True Armor can only be worn by pawns with high psychic
  sensitivity.
- Relic weapons: the Emperor's Lightning Claw, the Apollonian Spear
  and the Staff of Malcador. The spear and staff switch between
  melee and ranged modes; the spear grants experience on kills.
- Vulkan's autoforge, an automated workbench that makes the relics
  and converts between the paintable and pre-painted variants.
- Research: Vulkan's autoforge (needs a studied DAoT STC at a
  cogitator), One True Armor, The Chief Custodian and The Sigillite.
- The Legion of the Damned: Firstborn, Primaris, Gravis and Xth
  pawn kinds with their armour, helmets and weapons.
- Combat Extended support: the module's own patches give all
  armour, relic weapons, Legion weapons and Legion pawn kinds
  Combat Extended values. They load only when Combat Extended is
  active.

Shared resources come from Core Imperialis, and the colour masks,
set bonuses, switchable weapons, autoforge and Legion summoning
code come from GrimWorld Framework.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | [Version 1.0.0](https://steamcommunity.com/sharedfiles/filedetails/?id=3860696957), 2026-12-22 |

Historical RimWorld 1.6 files remain preserved but are not
actively maintained or newly validated.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Harmony | Required through Framework |
| Angels of Death | Optional research integration |
| Royalty, Biotech, Odyssey | Optional stats and xenotypes |
| Combat Extended | Optional, own compatibility patches |
| Save Our Ship 2 | Optional vacuum stats |

All three mod requirements are explicitly declared as module
dependencies.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `grimworld.HighestRulers`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. Combat Extended, if used.
5. GrimWorld Framework.
6. Core Imperialis.
7. Angels of Death, if used.
8. Masters of Mankind.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

Subscribe to [Masters of Mankind on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3860696957)
and its required items, or get all modules from the
[GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).
See [CHANGELOG.md](CHANGELOG.md) for what is in version 1.0.0.

Questions and feedback are welcome on our [Discord server](https://discord.gg/us55kPb4YE).

## RimWorld 1.7 Migration

### Repository Standardization

- Declared the Vanilla Expanded Framework dependency, which the
  original metadata did not list, and pointed the Framework and
  Core dependencies at the maintained repositories.
- Preserved the original package ID, which Core Imperialis
  patches rely on.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Sorted the 1.7 definitions by definition type.
- Moved shared textures to Common/Textures, loaded through
  loadFolders.xml.
- Added UTF-8/LF text rules and a standard .gitignore.

All relocated assets remain byte-identical.

### Fixes

- The Legion of the Damned pawn kinds named a non-existent mod
  in the condition for their Starjack xenotype chance, so it never
  applied. It now applies when Biotech and Odyssey are active.
- Removed an inactive backup copy of a hediff file from the 1.7
  definitions (RimWorld never loaded it).

### Combat Extended Support

Combat Extended ships no patch for Masters of Mankind, so the
module now carries its own in 1.7/Mods/CombatExtended, loaded
through loadFolders.xml only when Combat Extended is active:

- Armour, helmets and shoulder pads: Combat Extended armour
  values, bulk and eye protection. Following the lore, the One
  True Armor is the strongest armour in the collection (160 mm
  RHA / 1100 MPa), ahead of Valdor's Corinthine Warplate.
- Relic weapons: Combat Extended melee values for the claw, spear
  and staff in both modes. The spear's ranged mode fires .75 bolt
  rounds; the staff's psychic flame needs no ammunition.
- Legion of the Damned: Combat Extended guns and melee weapons,
  spare magazines for the armed pawn kinds, and carry capacity in
  their armour to hold them.

Values follow Combat Extended's own patches for the matching
Angels of Death and Talons of the Emperor content.

## Repository Structure

    Masters-of-Mankind/
    |-- 1.6/
    |-- 1.7/
    |   |-- Defs/
    |   `-- Mods/
    |       `-- CombatExtended/
    |-- About/
    |-- Common/
    |   `-- Textures/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- CHANGELOG.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

## Validation

### Original Runtime Baseline

The original module passed startup acceptance with no error
markers.

Run ID: `9adca3959ee74a4bbe00830c4b8f13f2` (41 passed, 0 failed).

### Automated Runtime Acceptance

Using the same profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded
Security, Vehicle Framework, GrimWorld Framework, Core
Imperialis and Masters of Mankind), on the migrated tree:

| Validation | Result |
| --- | --- |
| Runtime checks | 45/45 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `e3bd119ef44e4e458c81f3f0e1c8ccb7`.

### Manual Gameplay and Save Acceptance

A gameplay and save/reload checklist was completed in the
maintainer's full 365-mod list, including Combat Extended,
Save Our Ship 2, Angels of Death and Talons of the Emperor.

| Test scope | Result |
| --- | --- |
| Research and Vulkan's autoforge | Passed |
| Armour rendering and recolouring | Passed |
| Full-set bonuses, including the Emperor set | Passed |
| Relic weapons and mode switching | Passed |
| Legion of the Damned pawn kinds | Passed |
| Save and reload | Passed |

That first pass showed Combat Extended warnings for weapons it
had no values for. The module's Combat Extended patches were
then added and checked in the same mod list:

| Combat Extended scope | Result |
| --- | --- |
| Startup without patch errors | Passed |
| Armour and helmet values | Passed |
| Relic weapons in melee and ranged modes | Passed |
| Legion of the Damned weapons, ammunition and spare magazines | Passed |
| Save and reload | Passed |

Manual gameplay observations are tester-reported. Technical
acceptance applies only to the tested distributions, profiles
and scenarios.

## Known Limitations

- Saves made with the original 1.6 versions should load. Keep a backup before you switch.
- Rally the Legion, the Emperor's ability that summons the Legion of the Damned, is not given
  to any pawn. The original team removed it to fix a crash. It is planned to return.
- A full crafting run at Vulkan's autoforge was not tested.
- Most gameplay testing was done with Combat Extended. Without it, the module was only
  started and spot-checked.

Report problems on the [issue page](https://github.com/HarrowKrodarius/Masters-of-Mankind/issues).

## Development

Masters of Mankind is content-only. No local C# compilation is
required. See [BUILDING.md](BUILDING.md) for development and
validation procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.

Masters of Mankind owns the relics of the Emperor, Valdor and
Malcador, Vulkan's autoforge and the Legion of the Damned.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Masters of Mankind repository](https://github.com/GrimWorld-40-000/Masters-of-Mankind)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3639007008)
- [Masters of Mankind continuation](https://github.com/HarrowKrodarius/Masters-of-Mankind)
- [Migration task GW-010](https://github.com/HarrowKrodarius/Masters-of-Mankind/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Angels of Death](https://github.com/HarrowKrodarius/Angels-of-Death)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
