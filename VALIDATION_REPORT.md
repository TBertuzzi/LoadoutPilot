# Validation report — Loadout Pilot 2.2.1

Date: 2026-12-03
Target: World of Warcraft Retail 12.1.7, Interface 120107.
Baseline: LoadoutPilot-v2.2.0-Release-Source.zip, recovered from the previously delivered release.

## Scope

Compatibility metadata, documentation and validator update. Core.lua, Localization.lua and media are byte-identical to the 2.2.0 release. Data.lua changes only version and interface. SavedVariables schema remains 5. No switching timers, context rules, import format or Blizzard action paths changed.

Core.lua SHA-256: `c6e79e5cd6c55980d66e9f8630885ebe7ae02f4a558e51a13b212716995f853f`

## Local checks completed

| Check | Result |
| --- | --- |
| Repository static validator | PASS |
| Lua syntax for Localization, Data, Core and smoke harness | PASS |
| Mocked WoW API smoke/regression suite | PASS |
| Core, localization and media byte comparison against 2.2.0 | PASS |
| Release ZIP single LoadoutPilot root and TOC file references | PASS |
| Release/source ZIP integrity and packaged-byte comparison | PASS |

The unchanged mock scenarios cover normal contexts, completed-Delve reward-phase retention, Lair-to-Raid and exit behavior, dungeon overrides, encounter Loot Spec rules, AUTO/NOTIFY/OFF, assigned-role protection, combat queues, import preview/confirmation and backup restoration. They simulate the game and do not test a live 12.1.7 client.

## API inspection

The public mirror of Blizzard-generated client API documentation was inspected on 2026-12-03. The talents document still includes CanEditTalents, LoadConfig, SwitchToLoadoutByIndex, GetConfigIDsBySpecID and GetLastSelectedSavedConfigID; specialization includes SetSpecialization; Delves UI includes IsInLair and HasActiveDelve. Presence checks are not a complete API diff or proof that every secure action succeeds live. Equipment-set documentation was not recovered in this inspection; equipment behavior is covered only by the existing mocked suite here.

Sources:
- https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/ClassTalentsDocumentation.lua
- https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/SpecializationInfoDocumentation.lua
- https://github.com/Gethe/wow-ui-source/blob/live/Interface/AddOns/Blizzard_APIDocumentationGenerated/DelvesUIDocumentation.lua
- https://news.blizzard.com/en-us/article/24317868/midnight-echoes-of-the-worldcore-content-update-notes

## Live checks still required

1. Login, `/lpilot`, persisted settings after `/reload` and no Lua errors on 12.1.7.
2. Normal Delve entry, talent bar completion outside combat, reward phase and World restoration.
3. Raid/Lair transitions, one encounter Loot Spec override, Dungeon and PvP transitions.
4. Labyrinth classification remains unverified. This update does not add or certify it.
5. Talebound automation is not supported/validated by this update. No new Talebound runtime guard or context was implemented.

The user's October approval applied to 2.2.0; it is not carried forward as live approval of patch 12.1.7. No publication, repository modification or player configuration reset was performed.

## Distribution approval

On December 3, 2026 the user requested the final CurseForge package, release notes and GitHub source for distribution. The finalization changes only release documentation; TOC, Data, Core, Localization and media match the previously delivered local-test 2.2.1 package byte for byte. Prior automated validation results remain applicable. No additional specific in-game test outcomes were supplied with this approval.
