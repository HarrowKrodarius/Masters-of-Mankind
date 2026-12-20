# Development and Validation

## Module Type

The active Masters of Mankind distribution is a content-only
RimWorld 1.7 module.

It contains no C# source and loads no local C# assemblies. No
dotnet build or assembly deployment is required.

Shared runtime functionality is supplied by GrimWorld Framework,
Core Imperialis and Vanilla Expanded Framework.

## Active Content

- 1.7/Defs: XML definitions (relic apparel, relic and Legion of
  the Damned weapons, Vulkan's autoforge and its recipes,
  research, abilities, set bonus hediffs and Legion of the Damned
  pawn kinds).
- Common/Textures: shared resources.
- About: module metadata and preview resources.
- loadFolders.xml: active and historical loading configuration.

Core Imperialis patches Masters of Mankind by its package ID
(autoforge build category and research prerequisites). Keep the
package ID and those definition names stable.

## Inactive Content

- Unused original textures in Common/Textures, retained
  unchanged.
- The Rally the Legion ability definition, which no pawn
  currently receives.
- The historical 1.6 directory, including its backup hediff file,
  retained unchanged.

## Development Requirements

- Local RimWorld 1.7 installation.
- Harmony.
- Vanilla Expanded Framework.
- Accepted GrimWorld Framework and Core Imperialis
  distributions.
- Angels of Death, Save Our Ship 2, Combat Extended and the
  official expansions for optional integration testing.
- Git.
- XML editing and validation tools.

## Validation Workflow

Use targeted validation according to the affected functionality.

1. Inspect modified XML definitions and references.
2. Preserve package IDs and existing definition identities.
3. Check new definition names against Framework and Core so
   that no definition silently overrides another module.
4. Do not reference definitions from modules that are not
   declared dependencies.
5. Verify applicable conditional mod and DLC loading.
6. Validate affected assets and patch targets.
7. Run relevant isolated runtime profiles.
8. Perform targeted gameplay and save checks where required.
9. Verify protected distributions and original player data.
10. Commit accepted changes and integrate into staging.

Reuse previously accepted evidence when the changed scope does
not invalidate it.

Documentation-only changes do not require runtime testing.

Changes to the Emperor set bonus need a gameplay check that
equips the full set on a saved colony, because the original
team fixed a crash there.

Changes under 1.7/Mods/CombatExtended need a startup and
gameplay check with Combat Extended active. These patches add
values with PatchOperationAdd; if Combat Extended ever ships its
own Masters of Mankind patch, review them first, because both
would apply.

## Automated Runtime Testing

Use the independent GrimWorld RuntimeTestRunner.

From the runner repository:

    bash run.sh --profile gw010-masters-original \
        --check startup-only --timeout 900 --preflight

    bash run.sh --profile gw010-masters-original \
        --check startup-only --timeout 900

The runner and its diagnostic module are development tooling,
not player dependencies or production distribution content.

## Module Versioning

The native modVersion field in About/About.xml records the
independent module release version.

Supported RimWorld versions are declared separately.

Do not introduce enforced exact or minimum GrimWorld module
dependency versions.

Release tags and applicable release documentation should match
the released module version.

## Branching

- main: protected stable baseline.
- staging: accepted development integration.
- feature/*: scoped feature or migration work.
- fix/*: scoped corrections.
- docs/*: independent documentation changes.

Stable main promotion is a separate release decision.

Review and synchronize the relevant Framework collection
documentation after each accepted module update.

## Release Safety

Technical acceptance is not redistribution clearance.

Do not reuse the original Workshop publication identifier.

Preserve original credits and applicable license notices.

Do not include local game assemblies, diagnostic fixtures,
development backups, private test saves or historical unused
texture folders in Workshop packages.
