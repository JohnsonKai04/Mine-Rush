# Server split notes (SERVER-SPLIT branch)

The files are sorted by what loads them:

| Folder        | Mounted into                         | Loaded by        |
|---------------|--------------------------------------|------------------|
| `src/shared/` | `plugins/Skript/scripts/shared`      | lobby + run1–4   |
| `src/lobby/`  | `plugins/Skript/scripts/lobby`       | lobby            |
| `src/run/`    | `plugins/Skript/scripts/run`         | run1–4           |

Each server keeps its own `env.sk` (DB login, gitignored) and `server.sk` (`{server.name}`), outside the mounts.

So far the files have only been moved. No code has changed.

## Calls that cross folders (these fail to parse once the servers are split)

A server only loads `shared/` plus its own folder. Any call into the other folder errors with "function doesn't exist".

| File | Calls | Defined in |
|------|-------|------------|
| `shared/state.sk` | `giveMenuItem`, `setSpawnTab` (in `setState(p, 0)`) | `lobby/lobby.sk` |
| `shared/generalCommands.sk` | `retNextRunID`, `setGamerules` | `run/world.sk` |
| `shared/onEvents/onDissconnect.sk` | `deletePlayerVariables` | `run/endGame.sk` |
|  | `deleteRun`, `returnWorldID` | `run/world.sk` |
| `shared/onEvents/onInventoryClick.sk` | all the `purchase*` and `open*Shop` functions | `run/shop.sk` |
| `shared/onEvents/onLoad.sk` | `loadAllWorlds` (in `on skript start`) | `run/world.sk` |
| `lobby/lobby.sk` | `shortNum` | `run/points.sk` |
| `lobby/startGame.sk` | `givePoints`, `updatePointsBar` | `run/points.sk` |
|  | `difficultyBegin`, `loopMusic` | `run/timers.sk` |
|  | `loadRun`, `retNextRunID`, `retRunLoc`, `returnWorldID` | `run/world.sk` |
| `run/customItems.sk` | `asyncAircheck` | `lobby/startGame.sk` |

## Shared files whose behaviour should differ per server

- `onEvents/onJoin.sk`: on join it runs `setState(player, 0)`, which teleports to `{lobbySpawnLoc}` and gives lobby items. On a run server, joining should start the run instead.
- `onEvents/onDissconnect.sk`: run cleanup only matters on run servers. The settings save matters on both.
- `onEvents/onInventoryClick.sk`: settings/booster menus (lobby) and shop menus (run) are in one handler.
- `onEvents/onLoad.sk`: shared data (colors, custom items, cards, prices) plus world loading and queue resets (run/lobby only).
- `boosterCards.sk`: opening packs and `/booster` are lobby features. The card effects (`speedCard` and the rest) are applied in a run.
- `startGame.sk`: `/start` stays in the lobby, but the part that builds the run (load world, teleport, give items, start timers) has to happen on the run server after `connect player to server "runN"`.
- `queue.sk`: today it waits for a free world on this server. With priority fill, the lobby picks a run server instead.

## Plugins

The new servers run without skript-yaml. Its only use is in `run/world.sk` `deleteRun`, where `load yaml "flags/<id>.flag"` creates a flag file for the host's move script. Replace it with the run server deleting `run_<id>_overworld` itself. The live server keeps skript-yaml until the switch.

## Suggested way to fix each kind

- Small helpers used on both sides (`shortNum`, `asyncAircheck`): move them into a `shared/` file.
- Run-only cleanup inside shared events: move that part into a `run/` event of its own. Skript allows more than one `on disconnect:` and they all run.
- One file doing both jobs (`onInventoryClick`, `boosterCards`, `onLoad`, `startGame`): split it into `shared/` + `lobby/` + `run/` parts.

## Git

`git status` shows the old paths as deleted and the folders as new. After `git add -A`, git sees them as renames.
