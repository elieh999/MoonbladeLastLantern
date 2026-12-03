# Moonblade: Last Lantern

[![Game tests](https://github.com/elieh999/MoonbladeLastLantern/actions/workflows/tests.yml/badge.svg)](https://github.com/elieh999/MoonbladeLastLantern/actions/workflows/tests.yml)

Moonblade is a defense game for Windows. You control a ronin, fight enemies, summon allies, and protect the village gate.

![Moonblade battle](docs/battle.png)

The game is inspired by *Samurai vs Zombies Defense*. That game is no longer available on modern stores, so this project tries to bring back the same kind of fun with new code and original art.

## What is playable

* 15 campaign waves with persistent progress and star ratings
* wave previews that show the enemy composition before each battle
* Endless Night mode after the main menu, with a saved personal record
* Story, Normal, and Nightmare difficulty settings
* controllable sword and bow combat
* four summonable allies, including the Gate Captain
* summon cooldowns and a regenerating spirit resource
* Storm and Rally active abilities
* six enemy roles, including Iron Revenants and recurring bosses
* detailed art for the ronin, every ally, and every skeleton enemy
* a bestiary with enemy roles and combat stats
* four rotating wave conditions
* combat combos with coin bonuses
* achievements with career statistics and coin rewards
* five permanent upgrade paths
* automatic local saving
* mouse and keyboard support
* controller support

## Bestiary

![Moonblade bestiary](docs/bestiary.png)

The bestiary explains each enemy's role, starting wave, health, and damage.

## Controls

* Move with `A`, `D`, or the arrow keys
* Attack with the sword using `Space` or the left mouse button
* Fire the bow with `F`
* Summon allies with `1`, `2`, `3`, and `4`
* Cast Storm with `Q`
* Use Rally with `E`
* Pause or return with `Esc`
* Restart the current wave with `R` while paused
* On a controller pause screen, use `A` to resume, `B` to restart, or `X` to return to the village
* Use the controller D-pad to navigate menus and choose waves
* Toggle sound with `M`
* Change sound volume with `[` and `]`
* Toggle screen shake with `N`
* Toggle full screen with `F11`

Controller buttons are listed inside the How to Play screen.

## Run from source

Install Python 3.11 or newer, then run:

```powershell
python -m pip install -r requirements.txt
python game.py
```

Run the automated checks with:

```powershell
python -m unittest discover -s tests -v
```

## Build the Windows application

Run `build.ps1` from PowerShell. It installs the two required packages when needed and creates `release/application.exe`.

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

The packaged game stores progress in `%LOCALAPPDATA%\MoonbladeDefense\save.json`. Save files carry a schema version and older saves are upgraded when loaded.

## Project status

The game is still in development. It has a full campaign, upgrades, bosses, difficulty options, achievements, and an endless mode. More allies, maps, animation, music, and sound will come later.

Read the [roadmap](ROADMAP.md) for planned work. If you want to help, read the [contribution guide](CONTRIBUTING.md).

## License

The source code is available under the MIT License. The painted battlefield image in `assets/` is included for use with this project; please do not redistribute it as a standalone asset pack.

The skeleton designs use [KayKit Skeletons](https://kaylousberg.itch.io/kaykit-skeletons) by Kay Lousberg. The pack is released under CC0 1.0. See `THIRD_PARTY_ASSETS.md` for details.

Moonblade is not connected to Glu Mobile or Electronic Arts.
