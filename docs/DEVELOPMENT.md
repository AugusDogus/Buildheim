# Development

## Build

Install .NET SDK 8 and Bun 1.4.1 or newer. Run `bun install --frozen-lockfile`
from the repository root to install the release tooling. Use your Valheim
installation and BepInEx 5 profile:

```sh
dotnet build src/Buildheim/Buildheim.csproj -c Release \
  -p:GameDir="/path/to/Valheim" \
  -p:BepInExDir="/path/to/profile/BepInEx"
```

Output: `src/Buildheim/bin/Release/net48/Buildheim.dll`.

`GameDir` defaults to a standard Steam installation on Linux or Windows.
`BepInExDir` defaults to `GameDir/BepInEx`; set it explicitly for r2modman.
Override `ManagedDir` for a dedicated server or another game data directory.
`Environment.props` is ignored by Git and may store local MSBuild properties:

```xml
<Project>
  <PropertyGroup>
    <GameDir>/path/to/Valheim</GameDir>
    <BepInExDir>/path/to/profile/BepInEx</BepInExDir>
  </PropertyGroup>
</Project>
```

## Check

After building, run the mod's checks with the same references:

```sh
MANAGED_DIR="/path/to/Valheim/valheim_Data/Managed" \
BEPINEX_DIR="/path/to/profile/BepInEx" bash scripts/check.sh
bun run typecheck
bun test tests/
```

The TypeScript package checks and JavaScript version checks use Bun's test runner.

## Package

Add `-t:Package` to the Release build command. The TypeScript script creates and validates
`artifacts/<PackageName>-<Version>.zip`. Import this ZIP with r2modman's
**Import local mod**. Build and package commands do not install or publish anything.

`package/manifest.json` defines the Thunderstore identity and dependencies.
Only the plugin DLL, package assets, README, changelog, and available license
notices enter the ZIP. Game, BepInEx, and NuGet dependency DLLs are excluded.
README image links use raw GitHub URLs pinned to the package version tag.
The repository and that tag must be public for Thunderstore to display images;
bundling images in the ZIP alone does not host them on the mod page.

## GitHub Actions

The identical **Build and publish** workflow in each mod builds on pushes to
`main`, pull requests, manual runs, and `vMAJOR.MINOR.PATCH` tags. It downloads
current public Valheim dedicated-server assemblies using anonymous SteamCMD
(app 896660), and the BepInEx version from `package/manifest.json`.
No Steam credentials or local game files are needed.

The workflow runs `scripts/check.sh`, package tests, and version tests, then
uploads the validated ZIP as `thunderstore-package`. Tag pushes additionally
create a GitHub release and publish that same ZIP with [Thunderstore CLI](https://github.com/thunderstore-io/thunderstore-cli).
The publishing token is passed only to the publish step. Branch pushes, pull requests,
and manual runs without a release tag only build and check.

On pull requests from this repository, the workflow also posts a single PR comment
linking the test build ZIP with install steps, and updates it after each push.
Fork pull requests only build, because their workflow token cannot comment.

Repository Actions settings:

- Variable `THUNDERSTORE_NAMESPACE`: `AugusDogus`.
- Secret `TCLI_AUTH_TOKEN`: a service-account access token for that Thunderstore team.

## Release

Keep the existing version until a release is ready. Update `CHANGELOG.md` and
commit your changes first. From a clean checkout, use Node.js 22.18+ or 24.11+:

```sh
npx bumpp@12.3.0 --release patch
# Inspect the generated commit and substitute its tag below.
git push --atomic origin HEAD:main vMAJOR.MINOR.PATCH
```

Use `--release 1.0.0` to tag an unreleased `1.0.0` without incrementing it, or
supply another explicit version. The shared bump config updates the manifest,
project version, plugin constant, and assembly versions together. Existing tags
are never overwritten. Check `git remote -v` before pushing from an old checkout
that also has an upstream remote.

Tags must match the source versions exactly. Prerelease tags are not published.
Creating a release manually on GitHub does not trigger publishing. To retry an
existing version with the current workflow, run **Build and publish** from `main`
and set `release_tag` to its existing tag (for example, `v1.0.0`). This checks out
and validates that tag before publishing; the tag is never moved.
If Thunderstore publishing fails, the ZIP remains on the GitHub release.
Correct credentials or settings and rerun the failed job. If the version is
already published on Thunderstore, release a new version.

## In-game checks

Verify planner layout, modifier shortcuts, obstructed placement, inventory and chest transfers, reconnecting, and a vanilla server with an unmodded observer. Automated tests cover blueprint parsing, materials, layers, scheduling, saves, and the game methods used by input and hammer hooks. They do not run Unity.

For blueprint snapping (issue #6):

- Load a capture or `.vbuild` file without custom markers, move it near an existing floor or wall, and rotate it. Aim near the intended connection, open Build, and choose **Snap to target**. The nearest native points must coincide in all three axes while rotation and internal piece spacing remain unchanged.
- Repeat with a `.blueprint` containing `#SnapPoints`. Custom markers must take precedence. Snap twice to the same target, reconnect, and verify the position and markers remain intact.
- Aim at terrain or a piece with no snap points. The action must explain the failure and leave the hologram unchanged. Check a blueprint whose pieces have no snap points too.
- Check the Build tab at different UI scales. Snap controls, positioning hints, placement buttons, and status must not overlap. Verify manual movement and normal hammer building still work after snapping.

For placement-mode visibility and shortcut compatibility (issue #7):

- Load a blueprint, close the planner, hide HUD details with F8, and put the hammer away. The placement-active indicator must remain visible, including far from the blueprint and after all its pieces are built.
- Change the placement and planner key bindings. The indicator must show the configured keys. Disable placement and verify the indicator disappears; enable it and verify it returns. Reconnect with placement enabled and HUD details hidden to check the restored state.
- Check both HUD toggle states in the planner. Hidden details must include the hovered-material overlay, while the placement indicator stays visible. Check the two-line button at different UI scales.
- With PlantEasily enabled and a cultivator equipped, hold its configured modifier (default right Ctrl) and press each arrow key. Grid dimensions must change with Buildheim placement both enabled and disabled, including Preview only mode and HUD details hidden.
- With the hammer equipped, confirm modifiers still pause building and Ctrl/Alt + wheel positioning still consumes the wheel without camera zoom or hammer rotation. Opening menus or entering capture mode must suspend placement controls and hide the placement indicator.

For configurable positioning keys (issue #12):

- On a fresh config, confirm the `[Positioning]` section defaults (left/right Ctrl, Alt and Shift, plus X) and that positioning, rotation, larger steps and the HUD and planner hints match the previous behavior.
- Rebind the move, height, sideways and larger-steps keys, with one alternate set to `None`. Each action must follow the new keys, the old keys must do nothing, and the HUD, Build tab, Capture tab and capture HUD must name the configured keys. Changing a key through a configuration manager must apply without restarting.
- With Ctrl rebound away from the move modifier, Ctrl must crouch normally while positioning. Holding the configured move modifier must still ignore crouch, and move modifier plus sideways key must not sit.
- With the hammer equipped, holding any configured move or height modifier must pause building and consume the wheel without camera zoom or hammer rotation. Repeat the PlantEasily cultivator check above with Buildheim's move modifier rebound.
- Edit a capture box with rebound keys, including raising corner B with the height modifier. Saving a flat box must name the configured height modifier.

For HUD section spacing (issue #11):

- With placement enabled and HUD details shown, a blank line must separate the placement-active line from the positioning shortcuts. Check at different UI scales and with the stamina bar visible: the taller HUD must stay clear of the bar and of Valheim's build UI. With HUD details hidden, only the single indicator line must show.

The client plugin does not require an asset-bundle build. Editable banner and
icon sources live in `assets/artwork/`.
