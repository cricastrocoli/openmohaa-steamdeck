# OpenMoHAA Steam Deck

English · **[Português (Brasil)](README.pt-BR.md)**

**Medal of Honor: Allied Assault** on the Steam Deck, on the free
[OpenMoHAA](https://github.com/openmoh/openmohaa) engine, made for the Deck's controls: gyro
aiming, the right trackpad as a mouse, the back buttons and rumble. It comes with its own
launcher, which installs the game straight from the GOG installer and adds it to Steam, with
its artwork, to play from Game Mode.

![The launcher's home page](docs/screenshots/en-home.jpg)

> The game's files are **not** included. You need your own copy of the original game
> (for example [Medal of Honor: Allied Assault War Chest on GOG](https://www.gog.com/en/game/medal_of_honor_allied_assault_war_chest)).

This is the Steam Deck edition of [OpenMoHAA Android](https://github.com/cricastrocoli/openmohaa-android):
the same launcher and game changes, for the Deck. This repository has only the downloads; the
source code is in OpenMoHAA Android (the `desktop` folder), and each release links the exact
version it was built from.

## Highlights

- **Allied Assault, Spearhead and Breakthrough**, all three from the War Chest installer.
- **Installs from the GOG installer** on the Deck itself: no other computer needed.
- **Add to Steam** in one step, with the game's name and artwork: then it starts from Game
  Mode like any other game. A desktop shortcut for Desktop Mode, too.
- **Gyro aiming**: turn or tilt the Deck to aim, on top of the sticks. Always on, only with a
  finger on the right trackpad, or only while a button is held (L2, say, to aim down the
  sights).
- **Right trackpad as a mouse**, in trackball style (a flick keeps turning) or classic.
- **Back buttons** (L4, R4, L5, R5): any action can go on them, quick save and quick load
  included. Every button can be changed.
- **Rumble** when you fire, get hit or something explodes nearby.
- **Aim assist** in single player with a controller (optional), lean by holding or tapping, and the Garand's
  reload with a partial clip.
- Up to **90 fps** on the OLED model, graphics presets, a longer distance for detailed models, brightness picked from a scene of
  your saves, 4:3 or widescreen.
- **Settings menu inside the game**: pause and press Y to change the frame rate, aim, gyro,
  trackpad, rumble and more without leaving the mission.
- **The game's menus with the D-pad**: from button to button, through the lists and along the
  sliders. The sticks and the trackpad still move the pointer.
- **Docked or in Desktop Mode**: mouse and keyboard (with their own mouse speed), and an
  external monitor at its full resolution and refresh rate, display scaling included.
- **Saves** move between the Deck, Android and a PC (import and export on the Files page).
- **Mods and translations** (.pk3 or .zip) switched on and off in the launcher.
- English and Portuguese.

## Screenshots

| | |
|---|---|
| ![Omaha Beach](docs/screenshots/game-1.jpg) | ![Landing at Omaha Beach](docs/screenshots/game-2.jpg) |
| ![U-boat pen](docs/screenshots/game-3.jpg) | ![Sniper rifle in the snow](docs/screenshots/game-4.jpg) |
| ![A North African town at night](docs/screenshots/game-5.jpg) | ![MG42 mounted machine gun](docs/screenshots/game-6.jpg) |

Taken on a Steam Deck (LCD), in Game Mode. The launcher:

| | |
|---|---|
| ![Gyro and trackpad](docs/screenshots/en-controls.jpg) | ![Back buttons](docs/screenshots/en-buttons.jpg) |
| ![Settings](docs/screenshots/en-settings.jpg) | ![Game files](docs/screenshots/en-files.jpg) |

## Installing

1. In **Desktop Mode**, download `OpenMoHAA-….-x86_64.AppImage` from the
   [latest release](../../releases/latest). Put it somewhere it can stay, such as `~/Applications`.
2. Make it executable: right-click it → **Properties** → **Permissions** → tick **Is
   executable** (or run `chmod +x` on it).
3. From your GOG account, download the **Windows** installer of *Medal of Honor: Allied
   Assault War Chest*: the `setup_medal_of_honor_….exe` and the `….bin` files, all in
   `Downloads`.
4. Open the AppImage. On **Game files**, pick **Install from setup_medal_of_honor_….exe** (the
   launcher finds it in `Downloads`) and wait for the bar to fill up.
5. On **Settings**, pick **Add to Steam**. Steam closes for a moment and opens again.
6. Back in **Game Mode**, OpenMoHAA is in your library, under **Non-Steam**.

If you already have the game installed on a PC, you can also copy its folder to the Deck: the
Game files page can copy the game from it.

**Updates** come by themselves: once a day the launcher asks GitHub for the latest release
(nothing about you or the Deck is sent), and when there is a new one the home page offers
it, with what's new. **Update** downloads it, puts it in place of the old AppImage (same
name and place, so the Steam and desktop shortcuts keep working) and restarts. The game
files, saves and settings stay.

By hand, it's the same: replace the AppImage with the new one. If you moved or renamed it,
**Settings → Fix the Steam shortcut** points Steam to the new place.

## Requirements

- Steam Deck, LCD or OLED, on SteamOS.
- Your own copy of the game (GOG's War Chest installer, or an installed game's folder).

Other x86_64 Linux PCs may work too, but only the Steam Deck is tested.

## Credits

Steam Deck port by **cricastrocoli**, developed with the help of generative AI: **Claude**
(Anthropic) for the development, **DeepSeek** for reviewing the plan and the code.

This project only exists thanks to:

- **[OpenMoHAA](https://github.com/openmoh/openmohaa)**, by the OpenMoHAA team: the free
  engine that recreates Medal of Honor: Allied Assault.
- **[emileb](https://github.com/emileb/openmohaa)**: OpenMoHAA's Android changes, which this
  port builds on.
- **id Software** and **[ioquake3](https://ioquake3.org/)**: the Quake III Arena engine
  OpenMoHAA builds on.
- **[SDL](https://www.libsdl.org/)** and **[OpenAL Soft](https://openal-soft.org/)**: video,
  input and audio.
- **[innoextract](https://constexpr.org/innoextract/)** by Daniel Scharrer: the GOG installer
  import.

Details and licenses in the source's
[THIRD_PARTY_NOTICES.md](https://github.com/cricastrocoli/openmohaa-android/blob/main/THIRD_PARTY_NOTICES.md).

📺 The project on YouTube: [youtube.com/@cricas](https://www.youtube.com/@cricas)

## License

GNU General Public License, version 2, like OpenMoHAA. The source code is in
[OpenMoHAA Android](https://github.com/cricastrocoli/openmohaa-android).

*Medal of Honor* is a trademark of Electronic Arts Inc. This project is not affiliated with or
endorsed by Electronic Arts and includes none of the game's files. *Steam* and *Steam Deck*
are trademarks of Valve Corporation; this project is not affiliated with Valve.
