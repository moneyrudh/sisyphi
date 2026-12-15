# Sisyphi project settings

Unity editor, player, build and simulation settings for Sisyphi.

This directory contains project-wide settings used by Unity; it is not a standalone package. For shared setup and gameplay instructions, see the [root README](../README.md).

## Open the project

Open the repository root in Unity Hub using Unity Editor 2022.3.18f1, as recorded in [ProjectVersion.txt](ProjectVersion.txt). Open `Assets/Scenes/MainMenu.unity` to start from the main menu.

## Build scenes

[EditorBuildSettings.asset](EditorBuildSettings.asset) enables these scenes in order:

| Order | Scene | Purpose |
| --- | --- | --- |
| 1 | `Assets/Scenes/MainMenu.unity` | Main menu. |
| 2 | `Assets/Scenes/LobbyScene.unity` | Create or join a lobby. |
| 3 | `Assets/Scenes/CharacterScene.unity` | Character selection and player readiness. |
| 4 | `Assets/Scenes/GameScene.unity` | Match and map generation. |
| 5 | `Assets/Scenes/EndScene.unity` | End scene. |

## Settings reference

| File | What it controls |
| --- | --- |
| [ProjectVersion.txt](ProjectVersion.txt) | Unity editor version. |
| [ProjectSettings.asset](ProjectSettings.asset) | Player settings, including product name and default screen size. |
| [EditorSettings.asset](EditorSettings.asset) | Editor settings, including visible meta files. |
| [EditorBuildSettings.asset](EditorBuildSettings.asset) | Enabled scenes and their build order. |
| [TagManager.asset](TagManager.asset) | Tags, layers and sorting layers. |
| [TimeManager.asset](TimeManager.asset) | Fixed timestep and other timing settings. |
| [PackageManagerSettings.asset](PackageManagerSettings.asset) | Unity Package Manager registry settings. |
| [UnityConnectSettings.asset](UnityConnectSettings.asset) | Unity Connect service settings. |

The default player screen dimensions are 1920 × 1080, and the fixed timestep is 0.02 seconds. Package dependencies themselves are defined in [Packages/manifest.json](../Packages/manifest.json), outside this directory.

## Tags and layers

Gameplay depends on names in [TagManager.asset](TagManager.asset). For example, the game checks the `Boulder` tag for the win condition and the `Wood` tag for inventory collection. Layers include `Ground`, `Water`, `Boulder`, `Tree`, `Platform`, `Boat` and `Player`.

Changes to tags or layers may require corresponding changes to scripts, prefabs and scene references. Review those references when changing these settings.

## Unity services

The lobby code initializes Unity Services, signs in anonymously, and uses Lobby and Relay to connect players. The settings files do not establish the full configuration needed to reproduce the services setup.

<!-- TODO: Document the verified Unity Services project configuration for multiplayer. -->
