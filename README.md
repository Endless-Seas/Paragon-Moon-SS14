<p align="center">
 <img width="150px" src="https://res.cloudinary.com/b5bxmqds/image/upload/v1790548062/paragon_moon2_xmsdwg.png" align="center" alt="Paragon Moon" />
 <h1 align="center">Paragon Moon</h1>
 <h2 align="center">Howling past the Moon.</h2>
</p>

<p align="center">
    <a href="https://github.com/Endless-Seas/Paragon-Moon-SS14/graphs/contributors">
      <img alt="GitHub Contributors" src="https://img.shields.io/github/contributors/Endless-Seas/Paragon-Moon-SS14" />
    </a>
    <a href="https://github.com/Endless-Seas/Paragon-Moon-SS14/issues">
      <img alt="Issues" src="https://img.shields.io/github/issues/Endless-Seas/Paragon-Moon-SS14" />
    </a>
    <a href="https://github.com/Endless-Seas/Paragon-Moon-SS14/pulls">
      <img alt="GitHub pull requests" src="https://img.shields.io/github/issues-pr/Endless-Seas/Paragon-Moon-SS14?color=0088ff" />
    </a>
</p>

<div align="center">

| Website | Link |
|---------|------|
| Discord | https://discord.gg/Aphelion |
| Wiki    | PLACEHOLDER |

</div>

<h1>
	<a href="CONTRIBUTING.md">
		Contribution Guidelines
	</a>
</h1>

Paragon Moon is a Space Station 14 server running on the [Robust Toolbox](https://github.com/space-wizards/RobustToolbox) engine. Its codebase began as [Wolfgate](https://github.com/VanguardControl/Wolfgate), a fork of [Monolith](https://github.com/Monolith-Station/Monolith), which is itself a fork of [Frontier Station 14](https://github.com/new-frontiers-14/frontier-station-14). Paragon Moon does not merge from any of them.

This repository holds both the engine (as a submodule) and the content pack. It is everything you need to host the server or make content for it.

## Building

Setting up a development environment mostly follows [the Space Wizards' guide](https://docs.spacestation14.com/en/general-development/setup/setting-up-a-development-environment.html). The scripts below do the common steps.

### Build dependencies

> - Git
> - .NET SDK 10.0

### Windows

> 1. Clone this repository
> 2. Run `Scripts/bat/updateEngine.bat` in a terminal or in file explorer to download the engine
> 3. Run `Scripts/bat/buildAllDebug.bat` after making any changes to the source
> 4. Run `Scripts/bat/runQuickAll.bat` to launch the client and the server
> 5. Connect to localhost in the client and play

### Linux and macOS

> 1. Clone this repository
> 2. Run `Scripts/sh/updateEngine.sh` in a terminal to download the engine
> 3. Run `Scripts/sh/buildAllDebug.sh` after making any changes to the source
> 4. Run `Scripts/sh/runQuickAll.sh` to launch the client and the server
> 5. Connect to localhost in the client and play

## License

Files that carry a REUSE (SPDX) header give their own license. Files under `_WG` folders carry none and are under the AGPL-3.0 unless their module README says otherwise. The work as a whole is licensed under the GNU Affero General Public License version 3.0.

Licensing inherited from Wolfgate, Monolith and Frontier:

- Original code contributed to the Monolith codebase after 04d8ce483f638320d1b85a7aaacdf01442757363 is under the Mozilla Public License version 2.0 with Exhibit B removed. See `LICENSES/MPL-2.0.txt`.
- Content contributed after commit 2fca06eaba205ae6fe3aceb8ae2a0594f0effee0 is licensed under the GNU Affero General Public License version 3.0, unless otherwise stated. See `LICENSES/AGPL-3.0-or-later.txt`.
- Content contributed before commit 2fca06eaba205ae6fe3aceb8ae2a0594f0effee0 is licensed under the MIT license, unless otherwise stated. See `LICENSES/MIT.txt`.

[2fca06eaba205ae6fe3aceb8ae2a0594f0effee0](https://github.com/new-frontiers-14/frontier-station-14/commit/2fca06eaba205ae6fe3aceb8ae2a0594f0effee0) was pushed on July 1, 2024 at 16:04 UTC.

Code under `_Starlight` folders, and the Starlight-derived parts of `_FarHorizons`, was contributed to Starlight between 2024-11-04 and 2026-02-28 and is under the Starlight License (edits there marked `WOLFGATE` are under the AGPL), a modified MIT license that requires attributing the Starlight project as its source: https://github.com/ss14Starlight/space-station-14. See `LICENSES/LicenseRef-Starlight.txt`.

The nuclear reactor code under `_FarHorizons/Power/Generation/FissionGenerator` is ported from Goonstation and is labelled MIT, following HardLight commit b602e8d485, which records permission from jhrushbe, rottenheadphones and taydeo.

Most assets are licensed under [CC-BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) unless stated otherwise. Assets have their license and copyright in the metadata file. [Example](https://github.com/space-wizards/space-station-14/blob/master/Resources/Textures/Objects/Tools/crowbar.rsi/meta.json).

Some assets are licensed under the non-commercial [CC-BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) or similar non-commercial licenses, including those whose metadata names Goonstation as their source. They will need to be removed if you wish to use this project commercially.

See [LEGAL.md](LEGAL.md) for third-party code with its own license, such as the Doom arcade.
