# Offroad · Project handbook

Offroad is designed for one to four people racing together on a single PC. Each player pairs a vehicle with a driver. The group races a collection of tracks, scores each finish and can start a rematch with the same crews.

![Main menu concept with a desert sunset and a right-hand action column](https://raw.githubusercontent.com/Ruben-Avagyan/Vehicle-game/fd114df8875399f7c1024168939d498f2d66d06d/Docs/UX/IssueVisuals/home-1.jpg)

*Design reference from the project UX branch. Dune Rush is the working title on those boards. The Unreal project and runtime module are named `VehicleGame`.*

## Where to start

| Goal | Read first | Then |
| --- | --- | --- |
| Open the project | [Build and run VehicleGame](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Getting-Started) | [Maps, configuration and startup](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Startup) |
| Understand the local game | [Local racing game design](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Game-Design) | [Local players, garage and grid rules](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Garage) · [Results, practice and rematches](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Scoring) |
| Find a car or a driver | [Vehicle catalog](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Vehicles) | [Character and ability catalog](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Characters) · [Asset production and integration](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Asset-Pipeline) |
| Extend a widget | [Build and debug a menu widget](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/UI-Framework) | [Native API and inheritance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/API-Reference) · [Epic C++ coding and documentation standard](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Coding-Standard) |
| Plan or test a feature | [Roadmap and issue index](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Roadmap) | [Local QA and automation matrix](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Test-Matrix) · [Known gaps and open decisions](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Known-Issues) |

## What works in this revision

The reviewed native path creates the menu, binds three buttons and requests travel to `DesertRallyRace` on Play. Options has no action. Exit requests an immediate quit. The configured game default map differs from the editor startup map. Start with [Maps, configuration and startup](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Startup) before diagnosing a missing menu.

**Source review** describes code, configuration or serialized references at [development · 511442df](https://github.com/Ruben-Avagyan/Vehicle-game/tree/511442dfad44b0fd49665f92cb682558903cc07e). **Local release target** covers rules from [the backlog](https://github.com/Ruben-Avagyan/Vehicle-game/issues/1). **Design proposal** covers names, art, timing, handling and implementation choices that still need review. A screenshot of the UX design is concept evidence. A packaged build needs its own results and captures.

## Complete index

### Start here

[Build and run VehicleGame](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Getting-Started) · [Maps, configuration and startup](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Startup)

### Game design

[Local racing game design](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Game-Design) · [Screen navigation and input ownership](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Navigation) · [Local players, garage and grid rules](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Garage) · [Grid, driving, checkpoints and AI](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Race-Flow) · [Split-screen cameras and HUD](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/HUD) · [Driver charges, pickups and boost](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Abilities) · [Results, practice and rematches](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Scoring) · [Pause, settings and recovery](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Pause-Settings)

### Art and content

[Art direction, motion and accessibility](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Art-Direction) · [Vehicle catalog](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Vehicles) · [Character and ability catalog](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Characters) · [Collections and track atlas](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Tracks) · [Asset production and integration](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Asset-Pipeline) · [UX reference gallery · 44 boards](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/UX-Atlas)

### Vehicle sheets

[Spark · Buggy](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Spark) · [Typhoon · Pickup](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Typhoon) · [Comet · Coupe](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Comet) · [Titan · Off-roader](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Titan)

### Driver sheets

[Nova · Turbo Trail](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Nova) · [Sol · Barrier](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Sol) · [Kira · Vortex](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Kira) · [Vega · Mirage](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Vega)

### Engineering

[Runtime module and dependencies](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Architecture) · [Native API and inheritance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/API-Reference) · [Epic C++ coding and documentation standard](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Coding-Standard) · [Build and debug a menu widget](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/UI-Framework) · [Series data and map travel](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Session-State) · [Future online series design](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Online)

### C++ reference

[ABaseMenuScriptActor](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/BaseMenuScriptActor) · [UVehicleGameInstance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/VehicleGameInstance) · [UPrimitiveWidget](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveWidget) · [UPrimitiveScreen](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveScreen) · [UMainScreen](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/MainScreen) · [EButtonVisualState](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/ButtonVisualState) · [UPrimitiveButton · FPrimitiveButtonVisualStateData · FOnButtonClicked](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/PrimitiveButton) · [UMainScreenButton · FMainScreenButtonVisualStateData](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/MainScreenButton) · [UButtonNavigationManager · FButtonNavigationEntry](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/ButtonNavigationManager)

### Production and QA

[Known gaps and open decisions](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Known-Issues) · [Local QA and automation matrix](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Test-Matrix) · [Performance capture plan](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Performance) · [Packaged build and reviewer guide](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Release) · [Roadmap and issue index](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Roadmap) · [Maintaining the handbook with Codex](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Maintenance) · [Documentation history and scope](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Changelog)

## Evidence

The [source snapshot](https://github.com/Ruben-Avagyan/Vehicle-game/tree/511442dfad44b0fd49665f92cb682558903cc07e/Source), [art snapshot](https://github.com/Ruben-Avagyan/Vehicle-game/tree/fd114df8875399f7c1024168939d498f2d66d06d/Docs/UX/IssueVisuals) and [Roadmap and issue index](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Roadmap) anchor this edition. The default branch holds the earlier coursework version. See [Maintaining the handbook with Codex](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Maintenance) for updates and [Documentation history and scope](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Changelog) for scope.
