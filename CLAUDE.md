# REPOPathfinder

REPOPathfinder is a client-side BepInEx 5 plugin for R.E.P.O. by Mentalize and Pez. It draws a dot trail on the
floor along the walkable path to the current extraction point, or to the truck. F4 toggles it, F5 switches the
target, F6 opens a panel for color, size, speed and spacing. `README.md` documents the path math and rendering
in detail; keep it true when the code changes.

## Parts

- `src/Plugin.cs`: config binding, the config-version migration, startup.
- `src/GameAccess.cs`: typed accessors for the game's internal fields, and the control hold for the panel.
- `src/PathfinderManager.cs`: path cache, per-frame projection, dot pool and rendering.
- `src/PathfinderCustomizeUI.cs`: the F6 IMGUI panel.
- `tools/make_package.py`: builds the Thunderstore zip in `dist/`.

## Commands

- Build: `dotnet build -c Release` (needs a local game install; pass `-p:REPOPath="<game root>"` if elsewhere).
- Package: `python tools/make_package.py` (builds first; `--no-build` and `--readme-only` exist).
- There are no automated tests. A change to the trail is checked in the game.

## Rules for every change

1. **Nothing is patched.** No Harmony patches on the game or on Unity. HarmonyX is used only for
   `AccessTools.FieldRefAccess`. Input is held with the game's own switches in `GameInput`, not with patches.
2. **Client-side only.** No RPCs, no Photon traffic. Nobody else in the lobby needs the mod.
3. **The NavMesh is read, never changed.** Only `NavMesh.CalculatePath` and sampling; no baking or edits.
4. **The path stays cached.** It is recomputed only when there is no path, the target changes, or the player
   drifts past `OffPathRecomputeThresholdMeters`. Searches stay rate-limited (0.2 s, 0.75 s after a miss).
   A per-frame recompute brings back the jitter that 0.5.0 removed.
5. **A missing game field turns the trail off cleanly.** `GameAccess.Bind` names what is missing and sets
   `Ready` false. Drawing errors are logged once, and the trail turns off after 5 failures in a row.
6. **User settings survive.** Keep the GUID in `Plugin.cs` and the existing config keys. When a default
   changes, bump `CurrentConfigVersion` and migrate only values that exactly match an old default.
   Config writes stay batched: once at startup and once when the panel closes.
7. **One version.** The version lives only in `version_number` in `manifest.json`; the csproj generates
   `PluginVersion`. A release adds a `CHANGELOG.md` entry.
8. **README markers.** `<!-- github-only:start/end -->` blocks must pair up, and no thunderstore.io link may sit
   outside them; `make_package.py` fails otherwise. The manifest description stays at 250 characters or fewer.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- A new config entry with a numeric value gets an `AcceptableValueRange`, like the existing trail settings.
- Credit both authors as the README does; the Thunderstore team name is MentalizePez.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Name the rule a finding breaks, with the file and line.
- There are no tests here: ask how a trail or panel change was checked in the game.
- Skip style and naming, and problems that were there before the pull request.
