# Tekken 5: Dark Resurrection Vita

![Jinpachi and Armor King at the start of a round on Inferno](shot1.png)

A native PS Vita port of the PSP version of **Tekken: Dark Resurrection** based on a static recompilation of the game via [PSPRecomp](https://github.com/jessicanataliagta/PSPRecomp).

## Features

- Playable **Jinpachi Mishima** in Arcade and Quick Battle.
- 960x544 internal resolution with MSAA 2x for antialiasing.
- HD textures pack bundled in the vpk (Thanks to **IxNineHash (X-9ⵌ)** and **ASKUT KRIMSON**).
- Support for existing PSP saves in Adrenaline's default save folder.
- Local and adhoc multiplayer (with adhoc mode supporting also PSP pairing).
- Restored internal unused moves of Jinpachi (usually available on the PS3 version of the game).

## How to Install

You'll need your own uncompressed ISO of **Tekken: Dark Resurrection for PSP (Europe/Australia, UCES00356, v2.00)**. The port checks the game executable on first launch. Other revisions are unsupported.

1. If you don't already have `libshacccg.suprx`, follow the [shader compiler installation guide](https://samilops2.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx) to extract it.
2. Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker).
3. Download the VPK from the Releases tab and install it.
4. Copy your ISO to `ux0:data/tekken5/TekkenDarkResurrection.iso`. Alternatively you can also use your own copy already installed in Adrenaline in `ux0:pspemu/ISO`.
5. The default save folder is `ux0:pspemu/PSP/SAVEDATA/UCES00356GAMEDATA/`. Back up your save before playing if you want to keep a separate copy.

## Changelog

### v.1.1

- Added a local multiplayer mode to play on a single PSTV or a single PSVita with MiniVitaTV.
- Implemented adhoc multiplayer. It should also work with PSP vanilla game pairing (untested though).
- Added proper command list info for Jinpachi in the related view.
- Restored Condemned Effigy, Inner Torment and Enma's Inferno moves for Jinpachi from internal unused data of the game.
- Fixed a bug causing several effects to not show properly when using Jinpachi in human form.

### v.1.0

- Initial PS Vita release.

## Credits

- **Maxx** for the Livearea assets.
- **Jessica Natalia** and the [PSPRecomp contributors](https://github.com/jessicanataliagta/PSPRecomp) for the static recompiler core.
- **IxNineHash (X-9ⵌ)** and **ASKUT KRIMSON** for the Tekken: Dark Resurrection PS3 texture pack.
- The [PPSSPP](https://github.com/hrydgard/ppsspp) contributors for the PSP decryption, savedata and audio code.
- **canenoname** and **GooSee** who tested the port on Vita Nuova in the public playtest.
