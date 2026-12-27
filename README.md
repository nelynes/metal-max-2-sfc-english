# Metal Max 2 (Super Famicom) English Translation by Nelynes

**Metal Max 2** is a 1993 open-world RPG about hunting outlaws and monsters for bounties, in tanks you find, name and build up yourself. It never came out in English. This patch translates the Super Famicom original from start to finish.

![Title screen](docs/img/MM2Title_English.png)

## What the patch adds

- The full story and all dialogue in English, with every line translated by hand.
- New English menus, shops, battle messages, signs, computer screens and name entry. I did my best...
- A new variable width font that fits more words per line, so conversations read more naturally.
- Full names for items, weapons and monsters where there is room, with short names where there isn't. Sorry.
- The original game's balance. Nothing was made easier or harder.
- A little surprise for MM2: Reloaded fans in the intro.

## Quick Start Guide

1. Get your own copy of the Japanese game, *Metal Max 2 (Japan)*. NO GAME ROM IS INCLUDED, so please don't ask for one.
2. Download **Metal-Max-2-English-v1.0.bps** from the Releases page.
3. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), choose your ROM and the patch, and apply it. Any other patcher that supports BPS files will also work.
4. Play the patched ROM in your emulator, or your Super Famicom!

<p align="center">
<img src="docs/img/opening-garcia-bar-3x.png" width="48%" alt="Garcia">
<img src="docs/img/battle-critical-hit-3x.png" width="48%" alt="Critical Hit">
</p>
<p align="center">
<img src="docs/img/opening-hired-guns-3x.png" width="48%" alt="Opening">
<img src="docs/img/status-screen-title-3x.png" width="48%" alt="Status Screen">
</p>

### Check your ROM

| | Japanese ROM, before patching | English ROM, after patching |
| --- | --- | --- |
| Size | 1,048,576 bytes | 2,097,152 bytes |
| CRC32 | `9516bf39` | `8c003262` |
| MD5 | `280de22c65550be2cc5fc2dca36318f7` | `105f0ce314dc92431f0b9218008be29f` |
| SHA-1 | `bd1ca8f771169cfff111046a79bcb297987e3bdc` | `cb2bebde077c6bbfda2d1ae8bacb133affa79a4a` |

If the patcher says the ROM is wrong and your file is 1,049,088 bytes, it may have a 512-byte copier header. I can't help you troubleshoot your game.

## Saves

If I issue a new version of the patch, pelase use your in-game saves. Emulator save states can keep old names and graphics until you load an in-game save, and may not be compatible.

## Compatibility

Tested in RetroArch with the Snes9x core, and on FPGA hardware. Unfortunately my Super Famicom is out of comission. Nothing in the patch should prevent it from working on original hardware. 

## Known Issues

- The name entry screen has some blank spaces. The Japanese character grid was larger than the English alphabet needs. Didn't want to hold back the release.
- On some emulators, you can see some text flckering when your items and gear are very full. The game is redrawing the English to fit. My technical expetise only got so far.

Found something else? Please open an issue, if you can with a screenshot, where you were in the game. Save would be nice as well.

## Credits

**Project lead, script review and testing:** Nelynes

This patch builds on the work of **Metal Dreamers** and is made with their blessing. Thank you for their English translation of [Metal Max 2: Reloaded](https://www.romhacking.net/translations/6375/) on the DS: MetalFan, Sai, Toyoch, cccmar, Sidier, Kzinssie and gamebunny. Some of my script's lines draw on their text, along with many of the names. The DS remake is almost its own game, so lines were changed where the original says something different.

Thanks also to:

- **Aeon Genesis**, whose *Metal Max Returns* translation was a reference for series names.
- **Carlos Mori**, whose *Metal Max 2* walkthrough was a reference for names.

*Metal Max 2* was made by Crea-Tech and Data East, and published by Data East. Support the official releases. Metal Max games are a treat. 

## AI Disclosure

The whole script is human made and human reviewed. I inspected every line by hand, including the ones I cross-referenced with the Metal Dreamers translations. I made all the additional pixel art, and supporting text. Creativity should stay with humans.

An AI assistant was used only on the technical side and only if I failed first. It helped me take the game apart, pointed me at the correct places to make changes. I barely know any Assembly. If I got stuck, or I created a huge date overflow, I asked for assistance fro overcome it. I wanted this patch to also serve as a tool for me to begin my journey into ROM hacking, and teach myself the tools. 

## Terms

- You are welcome to share the patch, unmodified, with this README and the credits.
- DO NOT sell this patch, and DO NOT share it as an already patched ROM.

This is a free, non-commercial fan project. It is not affiliated with or endorsed by the owners of *Metal Max*. All rights to the game belong to them.
