# SQUEAKY SQUAD Auto Splitter

LiveSplit auto splitter and load remover for **SQUEAKY SQUAD**.

## Supported categories

Currently supported:

- Warful Warehouse
- Dizzy Deck
- Swarming Sewer
- Pesky Pipelines

## Features

- Auto Start when entering a supported level
- Final Split when the boss dies
- Reset on Quick Retry
- Reset when going from Main Menu to Hub
- Load Removal for loading screens and level transitions

## Requirements

- LiveSplit
- `asl-help` placed in `LiveSplit/Components/asl-help`

`asl-help` is required because this auto splitter reads Unity scene information.

## Manual installation

1. Download `SqueakySquad.asl`.
2. Download `asl-help`.
3. Place `asl-help` here:

```txt
LiveSplit/Components/asl-help
```

4. Open LiveSplit.
5. Go to:

```txt
Edit Layout -> + -> Control -> Scriptable Auto Splitter
```

6. Select `SqueakySquad.asl`.
7. Enable:
   - Start
   - Final split
   - Reset
   - Load removal

## Load Removal

Load removal uses the following Unity scenes:

- `loading_screen`
- `transition_niveaux`

Use **Game Time** in LiveSplit to display load-removed time correctly.

## Supported scene mapping

| Category | Start scene | Final trigger |
|---|---|---|
| Warful Warehouse | `warful warehouse` | `crook_on` |
| Dizzy Deck | `Ship_deck` | `crook_on` |
| Swarming Sewer | `Deep_docks` | `crook_on` |
| Pesky Pipelines | `Squeaky_ducts` | `crook_on` |

## Current version

`v0.1.0`

Initial public test version.

## Notes

This auto splitter is currently tested on the Windows version of the game.

Recommended refresh rate: `30`.

## Credits

Auto splitter created by **Smokey34**.

Uses `asl-help` by just-ero:

https://github.com/just-ero/asl-help
