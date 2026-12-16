# ASE-ItemIdDump

Writes the game's master item list (item names and their ID numbers) to item-ids.json once the server has loaded. Read-only.

For ARK: Survival Evolved (ArkApi 3.56). Work in progress - not in the confirmed-working set yet.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `ItemIdDump.Run` (RCON, admin)

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/ItemIdDump/` and run `plugins.load ItemIdDump` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
