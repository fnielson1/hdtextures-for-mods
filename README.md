# HD textures for mods

Texture packs for Splinter Cell Chaos Theory (PC), for the first six missions, to load with the
[HDTextures mod](https://github.com/fnielson1/splinter-cell-mods).

**Use these files only with a legally owned copy of Splinter Cell Chaos Theory.** They are unofficial, and not
made or endorsed by Ubisoft. Splinter Cell and its artwork belong to Ubisoft.

## Downloads

Get them from the [releases page](https://github.com/fnielson1/hdtextures-for-mods/releases/latest), one zip for
each mission. Take only the ones you want.

| File | Mission | Textures from |
|---|---|---|
| `mission1-Lighthouse.zip` | 1, Lighthouse | Gigachad HD Textures |
| `mission2-Cargo-Ship.zip` | 2, Cargo Ship | Gigachad HD Textures |
| `mission3-Bank.zip` | 3, Bank | Gigachad HD Textures |
| `mission4-Penthouse.zip` | 4, Penthouse | Gigachad HD Textures |
| `mission5-Displace.zip` | 5, Displace | the game's own textures, upscaled |
| `mission6-Hokkaido.zip` | 6, Hokkaido | the game's own textures, upscaled |

## Install

1. Install SplinterAPI and HDTextures from
   [splinter-cell-mods releases](https://github.com/fnielson1/splinter-cell-mods/releases).
2. Extract a mission's zip into the game's folder (the one that contains `System`). The packs go to
   `System\scripts\HDTextures\packs\<map>\`.
3. Start the mission. HDTextures loads that mission's packs when the level loads.

To remove a mission's textures, delete its folder under `packs`.

## Credits

**Missions 1 to 4** are from "Splinter Cell Chaos Theory Gigachad HD Textures" by **BetterWarrior** and
collaborators: <https://www.moddb.com/mods/splinter-cell-chaos-theory-texture-upscale>. All credit for those
textures is theirs. They are repackaged here for HDTextures, with some textures left out (for example skies,
which broke in testing, and photographs of people); the game shows its own textures in their place.

**Missions 5 and 6** were upscaled from the game's textures with
[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (BSD-3-Clause). [hokkaido-skip.txt](hokkaido-skip.txt) lists IDs of textures left as the game has them in
mission 6, on top of those in the mod's `displace-skip.txt`.

## Removal

If you own rights in anything here and want it taken down,
[open an issue](https://github.com/fnielson1/hdtextures-for-mods/issues) and it will be removed.
