# Hex Strategy Game

Plan orders for your units on a hex grid, then watch both sides resolve their moves and attacks in the same turn. Play a scenario solo or host a multiplayer battle from the game menu.

## Run the game

Use **Godot 4.6**. Open [hex-strategy-game/project.godot](hex-strategy-game/project.godot) in the Godot Project Manager, let the first import finish, then press **F5**. Godot handles both the client and the server. You can skip Node.js and npm.

For the command line, run these commands from the repository root. On macOS, if you installed Godot in Applications and your shell cannot find `godot`, first run `export PATH="/Applications/Godot.app/Contents/MacOS:$PATH"`.

```sh
godot --headless --path hex-strategy-game --import
godot --path hex-strategy-game
```

Repeat the import after a fresh checkout or if you clear the project's `.godot/` cache. It registers the GDScript classes used by the game and tests.

## Play a battle

Choose **Single player**, pick a scenario such as **Zerg vs Terran**, then select **Start Battle**. Plan your units' actions. **Execute Turn** becomes available when planning is complete. Use **Replay Turn** to review the result.

### Multiplayer on a local network

1. **Host** — Choose **Host server**, enter your name, and select **OK**. Pick a scenario and select **Create game**. Share the IP address shown in the lobby.
2. **Guest** — Choose **Join game**, enter the host's IP address and port `8081`, and select **Connect**. Enter your name, select **OK**, then choose the game from the lobby list.
3. **Host** — Check the player list and select **Launch battle**. Each player uses **Submit** to lock in orders. The turn resolves once everyone submits.

To try both roles on one computer, run the game in two windows and connect the guest to `127.0.0.1`. The built-in server uses ENet over UDP on port `8081`.

## Run the tests

After importing the project, run the headless suite from the repository root.

```sh
bash hex-strategy-game/tests/run_tests.sh
```

The [test guide](hex-strategy-game/tests/README.md) describes the suites. The [CI workflow](.github/workflows/tests.yml) runs the import and test scene on pushes and pull requests to the main branches.

## Where to make changes

All paths below are inside the active [hex-strategy-game/](hex-strategy-game/) project. The separate root-level `godot/` folder contains an older prototype.

| Area | Starting point |
| --- | --- |
| Main menu and game modes | [src/main_menu.gd](hex-strategy-game/src/main_menu.gd) |
| Scenarios and starting units | [src/global/scenarios.gd](hex-strategy-game/src/global/scenarios.gd) |
| Battle scenes and turn controls | [src/battle/](hex-strategy-game/src/battle/) |
| Lobby and player connections | [src/multiplayer/multiplayer_lobby.gd](hex-strategy-game/src/multiplayer/multiplayer_lobby.gd) |
| Hosting and turn execution | [src/server/](hex-strategy-game/src/server/) |
