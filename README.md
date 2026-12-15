# Sisyphi

A two-player Unity game about pushing boulders through prompt-generated environments.

Create or join a lobby, enter environment prompts, and race to get your boulder to the finish. Unity Netcode synchronizes the match, and a remote generation service turns prompts into tile layouts.

## Highlights

- **Two-player matches**: host a public or private lobby, or join an existing one.
- **Prompt-based maps**: generate tile layouts from text, with fallback layouts when requests fail.
- **Boulder physics**: push a networked boulder toward the finish before the timer runs out.
- **Building and boats**: place structures such as ramps and platforms, and place boats on water.
- **Checkpoints**: player and boulder positions can be recorded at checkpoints.

## Requirements

- Unity Editor 2022.3.18f1, as recorded in `ProjectSettings/ProjectVersion.txt`.
- Git, including SSH access to this repository. Unity packages also include Git dependencies.
- Network access to Unity Authentication, Lobby and Relay services for multiplayer. Map generation sends requests to an external service.

<!-- TODO: Document the Unity Services project configuration needed to host and join lobbies. -->

## Quick start

Clone the repository:

```sh
git clone git@github.com:moneyrudh/sisyphi.git
```

1. Open the cloned project in Unity Hub with the editor version above and allow Unity to import its packages and assets.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.
3. Select **Play** in the main menu. Create a public or private lobby; on a second game instance, join from the lobby list, by code, or with quick join.
4. Once both players have joined, mark both ready. Enter prompts when asked, then push your boulder to the finish.

For example, enter `A circular pond surrounded by grass and trees` as an environment prompt. The game requires two connected players to ready up.

## Play a match

1. **Create or join a lobby.** Enter a player name in the lobby screen. A host can create a public or private lobby; the character selection screen displays the lobby code for joining by code.
2. **Get ready.** Both players must connect and mark themselves ready before the game scene loads.
3. **Describe the environment.** Each player gets two prompt rounds. The host sends the prompts to the generation service and builds tile layouts from its responses.
4. **Race to the finish.** Push your boulder into the end trigger to win. If the gameplay timer expires first, nobody wins.

The gameplay timer is initialized to 15 minutes. The project also contains building, wood inventory, boat placement and boulder size systems to help navigate the environment.

## Controls

These are the keyboard and mouse bindings in `Assets/Prefabs/PlayerControls.inputactions`:

| Action | Binding |
| --- | --- |
| Move | WASD or arrow keys |
| Look | Mouse movement |
| Jump | Space |
| Toggle building | F |
| Confirm building placement | Left mouse button |
| Toggle boat placement | B |
| Remove boat | C |

The input actions file also includes gamepad bindings. Open **How To Play** from the main menu for the in-game guide.

## Map generation and services

During prompt generation, the host sends each setting to the external service and converts the returned `tiles` arrays into networked game objects. `TileSetter` supports the `OpenAI`, `Anthropic` and `Groq` provider values; its code defaults to `Groq`. The service endpoint is specified in `Assets/Scripts/APIManager.cs`. If a request or response fails, the generation code uses a fallback tile layout.

Lobby creation and joining use anonymous Unity Authentication, Unity Lobby and Relay. Unity Netcode for GameObjects manages networked scene loading and game objects. See `Packages/manifest.json` for package dependencies.

> [!WARNING]
> The generation requests use a certificate handler that accepts every server certificate. Review this before using the project in an environment where connection security matters.

## Troubleshooting

- **Cannot start from character selection:** both players must be connected and ready before the game scene loads.
- **Cannot create or join a lobby:** check connectivity and the Unity Services configuration. Lobby and Relay errors are logged by `SisyphiGameLobby`.
- **The generated map does not reflect a prompt:** check the Unity Console for generation or response errors. The code substitutes a fallback layout on failure.

<!-- TODO: Document verified Unity Services setup and troubleshooting steps. -->

## Development

Open the project in Unity to work on scenes, scripts and prefabs. The enabled build scenes are listed in `ProjectSettings/EditorBuildSettings.asset`: MainMenu, LobbyScene, CharacterScene, GameScene and EndScene.

| Path | Purpose |
| --- | --- |
| `Assets/Scenes/` | Main menu, lobby, character selection, game and end scenes. |
| `Assets/Scripts/SisyphiGameManager.cs` | Networked game states, prompts and timers. |
| `Assets/Scripts/SisyphiGameLobby.cs` | Lobby creation, joining and Relay setup. |
| `Assets/Scripts/Movement.cs` and `Assets/Scripts/BoulderController.cs` | Player movement and networked boulder physics. |
| `Assets/Scripts/BuildingSystem.cs` and `Assets/Scripts/BoatPlacementSystem.cs` | Building and boat placement. |
| `Assets/Scripts/TileSetter.cs` and `Assets/Scripts/APIManager.cs` | Generation requests and tile spawning. |
| `Assets/Prefabs/` | Game objects, managers and input actions. |
| `Packages/manifest.json` | Unity package dependencies. |
| `ProjectSettings/` | Unity editor and build settings. |

<!-- TODO: Confirm the project's license. -->
