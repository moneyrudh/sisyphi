# Sisyphi

A two-player Unity game about racing boulders through prompt-generated terrain.

Create or join a lobby, choose a character, and provide prompts for the environment. Once the terrain is generated, push your boulder to the finish before the other player or the timer runs out.

## Highlights

- **Two-player matches**: Host or join through Unity Lobby and Relay.
- **Prompt-generated terrain**: Player prompts are sent to a generation service and converted into tiles.
- **Boulder physics**: Push networked boulders with different sizes and properties.
- **Building**: Collect wood and place structures such as ramps and platforms.
- **Character selection**: Customize your character and boulder before the match.

## Requirements

- Unity 2022.3.18f1, as recorded in `ProjectSettings/ProjectVersion.txt`.
- Git and network access to resolve the Git-based packages in `Packages/manifest.json`.
- Unity Authentication, Lobby and Relay services for multiplayer. The project signs players in anonymously.
- Access to the configured terrain-generation service for generated responses; the code includes fallback terrain when requests fail.

## Quick start

Clone the repository:

```sh
git clone git@github.com:moneyrudh/sisyphi.git
```

1. Add the cloned folder as a project in Unity Hub and open it with Unity 2022.3.18f1. Allow Unity to import the assets and packages.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.
3. Select **Play**, then create a public or private lobby. A second player can use the lobby list, quick join, or a lobby code.
4. Both players ready up in character selection, enter their terrain prompts, and race their boulders to the finish.

The match requires two players. Use the main menu's **How To Play** screen for in-game guidance.

<!-- TODO: Document the verified Unity Services project linking and service configuration steps. -->

## Terrain generation

During the prompt-generation phase, the server sends each prompt to the configured generation service. The response contains a grid of tile values that the game spawns as networked terrain. `TileSetter` defaults to the Groq provider, and the code also supports OpenAI and Anthropic. The service address is configured in `Assets/Scripts/APIManager.cs`.

If a request or response fails, the generation code can use a built-in fallback grid. Availability of the external service is not established by this repository.

> [!WARNING]
> The generation requests use a certificate handler that accepts all certificates. Review this before deploying or sending sensitive information.

## Project structure

| Path | Purpose |
| --- | --- |
| `Assets/Scenes/` | Main menu, lobby, character selection, gameplay and ending scenes. |
| `Assets/Scripts/SisyphiGameLobby.cs` | Lobby creation, joining, authentication and relay allocation. |
| `Assets/Scripts/SisyphiGameManager.cs` | Networked match states, prompts and timers. |
| `Assets/Scripts/TileSetter.cs` and `Assets/Scripts/APIManager.cs` | Terrain generation requests and tile spawning. |
| `Assets/Scripts/BoulderController.cs` | Networked boulder properties and movement. |
| `Assets/Scripts/BuildingSystem.cs` | Placement and preview of buildable structures. |
| `Assets/Prefabs/` | Reusable game objects, including players and boulders. |
| `Packages/` and `ProjectSettings/` | Unity dependencies, editor version and build settings. |

## Development

Open the project in Unity to edit the scenes and scripts. The enabled build scenes are listed in `ProjectSettings/EditorBuildSettings.asset`.

<!-- TODO: Add verified test and build procedures when available. -->
