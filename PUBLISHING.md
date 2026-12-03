# Publishing Loadout Pilot 2.2.1

Target: WoW Retail 12.1.7 / Interface 120107. SavedVariables schema 5.

## CurseForge

Upload `LoadoutPilot-v2.2.1-CurseForge.zip` as **Release**, select game version **12.1.7**, and paste `RELEASE_NOTES_v2.2.1.md` as the changelog. The ZIP contains one top-level `LoadoutPilot` directory.

## GitHub

Extract `LoadoutPilot-v2.2.1-Source.zip` and copy the contents of its `LoadoutPilot-v2.2.1` folder into the repository root.

Suggested tag: `v2.2.1`.
Suggested commit: `Release Loadout Pilot 2.2.1 with WoW 12.1.7 compatibility`.

The source includes the release workflow, `.pkgmeta`, package scripts, tests and documentation. No repository or CurseForge publication was performed during packaging.

## Validation record

Local syntax, static and mocked regression checks passed. See `VALIDATION_REPORT.md` for their scope. The user approved distribution on December 3, 2026; that approval does not assert that every live-client scenario was tested. Labyrinth and Talebound remain unvalidated. `TESTING.md` retains the regression checklist for future reports.
