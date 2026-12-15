# Sisyphi

A two-player Unity game about racing boulders through prompt-generated terrain.

Create or join a lobby, choose a character, and provide prompts for the environment. Push your boulder to the finish before the other player or the timer runs out.

## Highlights

- **Multiplayer**: Host or join using Unity Lobby and Relay.
- **Generated terrain**: Player prompts become networked terrain tiles.
- **Building**: Collect wood and place ramps and platforms.
- **Customization**: Choose your character and boulder appearance.

## Requirements

- Unity 2022.3.18f1, as recorded in `ProjectSettings/ProjectVersion.txt`.
- Git and network access for the Git-based packages in `Packages/manifest.json`.
- Unity Authentication, Lobby and Relay services for multiplayer. Players sign in anonymously.
- Access to the configured terrain-generation service for generated responses; fallback terrain is included.

## Quick start

Clone the repository:

```sh
git clone git@github.com:moneyrudh/sisyphi.git
```

1. Add the cloned folder in Unity Hub and open it with Unity 2022.3.18f1. Allow Unity to import the assets and packages.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.
3. Select **Play** and create a public or private lobby. A second player can join from the lobby list, through quick join, or with a lobby code.
4. Both players ready up, enter terrain prompts, and race their boulders to the finish. The main menu's **How To Play** screen has in-game guidance.

The match requires two players.

<!-- TODO: Document the verified Unity Services project linking and service configuration steps. -->

## Terrain generation

The server sends player prompts to the service configured in `Assets/Scripts/APIManager.cs` and spawns the returned tile grids. `TileSetter` defaults to Groq and also supports OpenAI and Anthropic. The code uses a fallback grid if a request or response fails; the service's availability is not established by this repository.

> [!WARNING]
> The generation requests use a certificate handler that accepts all certificates. Review this before deploying or sending sensitive information.

## Project structure

| Path | Purpose |
| --- | --- |
| `Assets/Scenes/` | Menu, lobby, character selection, gameplay and ending scenes. |
| `Assets/Scripts/SisyphiGameLobby.cs` | Authentication, lobbies and relay allocation. |
| `Assets/Scripts/SisyphiGameManager.cs` | Match states, prompts and timers. |
| `Assets/Scripts/TileSetter.cs` and `Assets/Scripts/APIManager.cs` | Terrain requests and tile spawning. |
| `Assets/Scripts/BoulderController.cs` and `Assets/Scripts/BuildingSystem.cs` | Boulder physics and building placement. |
| `Assets/Prefabs/` | Reusable game objects. |
| `Packages/` and `ProjectSettings/` | Unity dependencies, version and build settings. |

Open the project in Unity to edit scenes and scripts. Enabled build scenes are listed in `ProjectSettings/EditorBuildSettings.asset`.

<!-- TODO: Add verified test and build procedures when available. -->
