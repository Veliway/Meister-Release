# Meister

**Meister** is an in-development 3D game engine and project hub. It includes a desktop Hub for managing projects, a Vulkan-based editor, scene editing and saving, a simple Play mode, C# scripting, and an early standalone game build workflow.

> **Development status:** This project is actively evolving. Some features are implemented and have passed automated tests, while others have not yet been manually verified on Windows. Read the testing notes below before relying on a feature.

## Features

### Meister Hub
- Create and load projects.
- Add existing projects to the project list.
- Search the project list.
- Open a project folder.
- Remove a project from the Hub list.

The Hub uses SDL3 and Dear ImGui. The project list is stored in `projects.json` in SDL's per-user preferences directory.

### 3D editor
- Vulkan 1.3 rendering.
- Fly camera: right mouse button to look, `WASD` to move, `Q`/`E` to move vertically, `Shift` to move faster, and `F` to reset.
- Ground grid.
- Hierarchy and Inspector panels.
- Object position, rotation, scale, visibility, and color controls.
- Cubes, spheres, and planes.
- Select objects by clicking in the 3D view.
- Move selected objects with X/Y/Z move arrows.
- Duplicate objects with the button or `Ctrl+D`.
- Undo and redo with the buttons, `Ctrl+Z`, `Ctrl+Y`, and `Ctrl+Shift+Z`.
- Save scenes with the Save button or `Ctrl+S`.
- Unsaved-changes prompt.

### Play mode and scripting
- Play and Stop controls.
- Gravity and ground bounce, configurable per object.
- Basic box-based object collisions and stacking.
- C# scripts compiled when Play starts.
- Script access to position, rotation, vertical speed, and keyboard input.
- Basic touch callbacks with `OnTouch(name)`.
- Script visibility control.
- On-screen text using `Screen.Top` and `Screen.Center`.
- Sound playback through `Sound.Play("name")` for WAV files in the project's `Assets` folder.
- Multiple levels and level switching through `Level.Load("Level2")`.
- Starter scripts include coin and goal examples.

### Standalone game builds
The editor's **Build game** workflow creates a game folder under:

```text
<project>/Build/<name>/
```

The build includes the game executable, SDL3 runtime library, scene data, compiled scripts, and copied sound assets. The built executable starts directly in Play mode; press `Esc` to quit.

Other Windows PCs may need the Microsoft Visual C++ 2022 runtime and the .NET 10 runtime for projects that use scripts. There is currently no installer, code signing, or automatic updater.

## Install Meister (Windows)

**You do not need to build the engine or use a command prompt to install Meister.**

1. Open the [Meister Releases page](../../releases).
2. Download **`Meister.Setup.exe`** from the latest release.
3. Run the installer and follow the on-screen instructions.
4. Launch Meister from the installed app shortcut.

That's it. The installer is the normal way for players and creators to install Meister.

The release may also include a `Meister-vX.Y.Z-windows.zip` archive. This is an alternative download for users who specifically want the packaged files rather than the installer. Most users should choose `Meister.Setup.exe`.

## Requirements

For normal installation, use the Windows installer provided on the GitHub Releases page. You do **not** need Visual Studio, the Vulkan SDK, or source-code build tools.

Games made with Meister may have additional runtime requirements depending on the features they use. The current development notes say that other Windows PCs may need the Microsoft Visual C++ 2022 runtime and the .NET 10 runtime for games that use C# scripts.

## Build from source (developers)

Building from source is only for developers working on Meister itself. It is **not** required to install or use the released engine.

The recorded development environment includes:

- Visual Studio 2022 Build Tools.
- Vulkan SDK (the recorded Windows test environment used Vulkan SDK 1.4.370.0).
- SDL 3.2.0.
- Dear ImGui 1.91.8-docking.
- nlohmann/json 3.11.3.
- .NET 10 SDK/runtime for C# scripting.

On Windows, open **Developer PowerShell for VS 2022**, change to the repository's project directory, and run:

```powershell
.\build.cmd
```

The build script is documented as building, testing, and launching the Hub. If the command fails, check that the required Visual Studio tools and Vulkan SDK are installed and available to the build environment.

## Project layout

The current package includes these main areas:

```text
core/       Project creation/loading, catalog parsing, engine lookup,
            and project-list storage
hub/        Meister Hub application
editor/     Vulkan editor and scripting integration
probe/      Development and system probe utilities
tests/      Core and feature tests
packaging/  Release packaging files
.github/    GitHub Actions workflow configuration
docs/       Full project specification (docs/SPEC.txt)
build.cmd   Windows build, test, and launch script
```

The exact contents may change as development continues.

## Current development and testing notes

The development status supplied with this package identifies it as **package version 0.23.0**.

- Core tests pass in the recorded Linux container environment.
- The Hub compiled and remained running on a virtual display, but its buttons and layout have not been fully tested by hand or visually.
- The Hub and early editor versions have been run on Windows.
- The user confirmed several Windows milestones, including the editor opening, correct cube rendering, fly-camera controls, panels, scene saving, and basic Play-mode gravity.
- Many later features—including object duplication, level switching, sound playback, some collision behavior, and newer editor controls—still need manual Windows verification.
- The GitHub Actions release workflow has only had its YAML syntax checked. It has not yet run; it requires a `RELEASE_TOKEN` secret.
- There is no installer, signing process, or updater at this time.

These notes are intentionally explicit: an implemented feature is not necessarily a feature that has been verified on every supported platform.

## Known limitations

Based on the current development status:

- No full scene/game scripting system beyond the documented C# API.
- No object-to-object collision response beyond the current box-based behavior; spheres use their surrounding boxes for collision.
- No sphere rolling, tipping, or sideways pushing physics.
- No collision with every type of plane/shape combination.
- No materials or dynamic lighting; object colors are fixed per object.
- Undo/redo history is limited to the current editor session and is not retained after closing.
- No clicking objects to select them beyond the documented 3D-view picking behavior.
- No installer, application signing, or automatic updates.
- Several Hub pages and project-management features remain unimplemented.

## Roadmap / next steps

The current development notes call out these priorities:

1. Manually test the 0.7.0–0.11.0 feature range on Windows.
2. Continue validating per-object color and newer editor features.
3. Verify the release workflow with the required GitHub secret.
4. Continue development of the Hub, editor, renderer, runtime, and packaging.

## Contributing and reporting issues

Meister is under active development. If you find a bug or want to suggest a feature:

1. Include your operating system and version.
2. Include the Meister package/version you are using.
3. Describe the steps that reproduce the issue.
4. Include relevant build output, logs, or screenshots where possible.
5. State whether the issue is reproducible every time.

Please avoid assuming a feature is fully supported on a platform until it has been tested there.

## License

Meister is distributed under the MIT License. See [`LICENSE`](LICENSE) for the full license text.

---

*This README reflects the development status document supplied with package 0.23.0 and may become outdated as the project changes.*
