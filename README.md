# Sisyphi

A two-player Unity game about pushing boulders through prompt-generated environments.

Create or join a lobby, enter environment prompts, and race to get your boulder to the finish. The game uses Unity Netcode for multiplayer and a remote generation service to turn prompts into tile layouts.

## Highlights

- **Two-player matches**: host a public or private lobby, or join an existing one.
- **Prompt-based maps**: generate tile layouts from text, with fallback layouts when requests fail.
- **Boulder physics**: push a networked boulder toward the finish before the timer runs out.
- **Building**: place structures such as ramps and platforms.

## Requirements

- Unity Editor 2022.3.18f1, as recorded in `ProjectSettings/ProjectVersion.txt`.
- Git, including SSH access to this repository. Unity packages also include Git dependencies.
- Network access to Unity Authentication, Lobby and Relay services for multiplayer. The project also sends map-generation requests to an external service.

<!-- TODO: Document the Unity Services project configuration needed to host and join lobbies. -->

## Quick start

Clone the repository:

```sh
git clone git@github.com:moneyrudh/sisyphi.git
```

1. Open the cloned project in Unity Hub with the editor version above and allow Unity to import its packages and assets.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.
3. Select **Play** in the main menu. Create a public or private lobby; on a second game instance, join the lobby from the list, by code, or with quick join.
4. Once both players have joined, mark both ready. Enter prompts when asked, then push your boulder to the finish.

The game requires two connected players to ready up. For the available controls, open **How To Play** from the main menu or inspect `Assets/Prefabs/PlayerControls.inputactions`.

## Map generation

The server sends environment settings to the generation service and converts the returned tile arrays into game objects. `TileSetter` supports the `OpenAI`, `Anthropic` and `Groq` provider values; its code defaults to `Groq`. The service endpoint is specified in `Assets/Scripts/APIManager.cs`. The generation code includes fallback tile layouts if a request or response fails.

> [!WARNING]
> The generation requests use a certificate handler that accepts every server certificate. Review this before using the project in an environment where connection security matters.

## Development

The enabled build scenes are listed in `ProjectSettings/EditorBuildSettings.asset`. Open the project in Unity to work on scenes, scripts and prefabs. Multiplayer uses anonymous Unity Authentication, Lobby, Relay and Netcode for GameObjects.

| Path | Purpose |
| --- | --- |
| `Assets/Scenes/` | Main menu, lobby, character selection, game and end scenes. |
| `Assets/Scripts/SisyphiGameManager.cs` | Networked game states, prompts and timers. |
| `Assets/Scripts/SisyphiGameLobby.cs` | Lobby creation, joining and Relay setup. |
| `Assets/Scripts/BoulderController.cs` | Networked boulder physics. |
| `Assets/Scripts/BuildingSystem.cs` | Building previews and placement. |
| `Assets/Scripts/TileSetter.cs` and `Assets/Scripts/APIManager.cs` | Generation requests and tile spawning. |
| `Assets/Prefabs/` | Game objects, managers and input actions. |
| `Packages/manifest.json` | Unity package dependencies. |
| `ProjectSettings/` | Unity editor and build settings. |

<!-- TODO: Confirm the project's license. -->
