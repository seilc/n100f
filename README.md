# Scooby-Doo! Night of 100 Frights

[![Build Status]][actions] [![GIHE78_00 Progress]][treemap] <!--[![Code Progress]][progress] [![Data Progress]][progress]--> [![Discord Badge]][discord]

[Build Status]: https://github.com/seilc/n100f/actions/workflows/build.yml/badge.svg
[actions]: https://github.com/seilc/n100f/actions/workflows/build.yml
[GIHE78_00 Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Fn100f%2FGIHE78_00.json
[treemap]: https://seilc.github.io/n100f/treemap.png
<!--
decomp.dev progress badges (hidden until the project is registered on decomp.dev)
See https://decomp.dev/api for an API overview.
-->
[Code Progress]: https://decomp.dev/seilc/n100f.svg?mode=shield&measure=code&label=Code
[Data Progress]: https://decomp.dev/seilc/n100f.svg?mode=shield&measure=data&label=Data
[progress]: https://decomp.dev/seilc/n100f
[Discord Badge]: https://img.shields.io/discord/829152115322257436?color=%237289DA&logo=discord&logoColor=%23FFFFFF
[discord]: https://discord.gg/dVbGFdYU6A

A work-in-progress decompilation of *Scooby-Doo! Night of 100 Frights* for the GameCube.

The game runs on [EvilEngine](https://heavyironmodding.org/wiki/EvilEngine), Heavy Iron Studios' (unofficially named)
game engine for the PlayStation 2, GameCube, and Xbox. It shares much of the engine with these games, which have their
own decompilations:

- [Ratatouille prototype](https://github.com/seilc/rat)
- [Rise of the Underminer](https://github.com/seilc/rotu)
- [The Incredibles](https://github.com/seilc/incredibles)
- [The SpongeBob SquarePants Movie](https://github.com/seilc/tssm)
- [Battle for Bikini Bottom](https://github.com/seilc/bfbb)

EvilEngine itself is also being decompiled, in [evilengine](https://github.com/seilc/evilengine).

![Progress treemap][treemap]

This repository does **not** contain any game assets or assembly whatsoever. An existing copy of the game is required.

This project was set up with the help of an LLM. Its code is decompiled with that help, then reviewed and checked
against the original binary. Matching code is byte-for-byte identical to the original. Names, types, and the layout of
the source may still be guesses where the binary doesn't show them.

## Versions

| Version | Disc |
| --- | --- |
| `GIHE78_00` | USA, first release (revision 0) |

## Dependencies

### Windows

On Windows, it's **highly recommended** to use native tooling. WSL or msys2 are **not** required.  
When running under WSL, [objdiff](#diffing) is unable to get filesystem notifications for automatic rebuilds.

- Install [Python](https://www.python.org/downloads/) and add it to `%PATH%`.
  - Also available from the [Windows Store](https://apps.microsoft.com/store/detail/python-311/9NRWMJP3717K).
- Download [ninja](https://github.com/ninja-build/ninja/releases) and add it to `%PATH%`.
  - Quick install via pip: `pip install ninja`

### macOS

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages):

  ```sh
  brew install ninja
  ```

- Install [wine-crossover](https://github.com/Gcenx/homebrew-wine):

  ```sh
  brew install --cask --no-quarantine gcenx/wine/wine-crossover
  ```

After OS upgrades, if macOS complains about `Wine Crossover.app` being unverified, you can unquarantine it using:

```sh
sudo xattr -rd com.apple.quarantine '/Applications/Wine Crossover.app'
```

### Linux

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages).
- For non-x86(_64) platforms: Install wine from your package manager.
  - For x86(_64), [wibo](https://github.com/decompals/wibo), a minimal 32-bit Windows binary wrapper, will be automatically downloaded and used.

## Building

- Clone the repository:

  ```sh
  git clone https://github.com/seilc/n100f.git
  ```

- Using [Dolphin Emulator](https://dolphin-emu.org/), extract your game to `orig/GIHE78_00`.
  - To save space, the only necessary file is `sys/main.dol`. Any others can be deleted.
- Configure:

  ```sh
  python configure.py
  ```

- Build:

  ```sh
  ninja
  ```

  The game's executable is written to `build/GIHE78_00/main.dol`.

## Running

To run a build, copy its executable over `sys/main.dol` in a full extracted copy of the disc, then open that file in
Dolphin.

## Diffing

Once the initial build succeeds, an `objdiff.json` should exist in the project root.

Download the latest release from [encounter/objdiff](https://github.com/encounter/objdiff). Under project settings, set `Project directory`. The configuration should be loaded automatically.

Select an object from the left sidebar to begin diffing. Changes to the project will rebuild automatically: changes to source files, headers, `configure.py`, `splits.txt` or `symbols.txt`.

## Credits

**[mitsevox/n100f](https://github.com/mitsevox/n100f)** -
An independent decompilation of this game. Its build notes were read for comparison, and none of its code is used
here.

**[@encounter](https://github.com/encounter)** -
Creating [decomp-toolkit](https://github.com/encounter/decomp-toolkit),
[dtk-template](https://github.com/encounter/dtk-template), and [objdiff](https://github.com/encounter/objdiff).

Code from the Ratatouille, Rise of the Underminer, Incredibles, SpongeBob Movie, and Battle for Bikini Bottom
decompilations is credited in those repositories.
