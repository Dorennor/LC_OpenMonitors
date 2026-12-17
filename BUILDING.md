# Building (unofficial V81 fix fork)

Fork of [julian-perge/LC_OpenMonitors](https://github.com/julian-perge/LC_OpenMonitors) (Thunderstore: JulianMods-OpenMonitors 1.1.1, built for v50).

V81 fixes (1.1.2):
- `DunGen.CoroutineHelper` no longer exists in the game: `PlayersLifeSupportMonitor` now starts its coroutine on itself,
  the `ConnectClientToPlayerObject` postfix on `StartOfRound.Instance`. Before, every player connect / damage / death
  threw `TypeLoadException` and the Life Support monitors stopped updating.
- `SetMapScreenInfoToCurrentLevel` postfix: challenge-moon saves show the week name (`GetNameForWeekNumber`) like vanilla V81.
- Checked against V81 (LCModRefChecker): all type/member refs resolve; every Harmony postfix parameter still exists
  in the V81 signatures (V81 added parameters only); no custom RPCs, so no NetcodePatcher needed (client-side mod).
  Ship object names used by `Setup` (`MonitorWall`, `Canvas (1)`, `MainContainer`, `HeaderText (1)`, `BG (1)`) exist in `level3`.

Pull upstream updates: `git fetch upstream && git merge upstream/main`

Build (the upstream `OpenMonitors.csproj` uses the v50 GameLibs NuGet package and copies to a hardcoded r2modman path):

    dotnet build _build/OpenMonitors.Build.csproj -c Release
    # -> _build/bin/Release/netstandard2.1/OpenMonitors.dll

References: game `Lethal Company_Data/Managed` (Assembly-CSharp publicized), BepInEx core from Vortex staging
(`E:\Vortex Mods\lethalcompany\BepInEx-BepInExPack-5.4.2305`).

Package (official layout, zip root): `OpenMonitors.dll`, `manifest.json`, `README.md`, `CHANGELOG.md`, `icon.png`
(from `OpenMonitors/` and `OpenMonitors/docs/images/`). Release zip goes to `release/` (ignored).
