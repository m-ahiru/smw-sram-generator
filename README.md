# SMW SRAM Generator

Creates a save file (`.srm`) for Super Mario World ROM hacks with every level marked as beaten and every overworld event triggered. The whole map is open, so you can walk to any level without beating the ones before it. Handy for practicing kaizo hacks.

The ROM is only read, never modified. Everything runs locally in your browser. Nothing is uploaded.

## Usage

1. Download `smw_sram_generator.html` and open it in your browser. It's a single file, no install needed, and it works offline.
2. Select or drop your `.sfc` / `.smc` ROM.
3. Click **Generate**.
4. Put the downloaded `.srm` next to the ROM. It already has the same name, so your emulator picks it up.
5. Start the game and load the save file.

You can select several ROMs at once. You then get all saves in one `.zip`.

## Options

| Option | Default | Description |
|---|---|---|
| Save slot | File A | Which of the three save files to write |
| Switch Palaces | leave as is | Turn all switch palaces on or off. In kaizo levels it can matter whether the switch blocks are active, so the default leaves them untouched. |
| Exit count | unchanged | Display only, e.g. for "41/41" on the title or file select screen |
| Existing save as base | none | Starts from your own `.srm` instead of a fresh one. Keeps Retry data, death counters and your map position. Single ROM only. |

## What gets changed

- All 96 level entries: beaten flag set, midway flag cleared, all walking directions allowed
- All 120 overworld event flags: the game rebuilds revealed paths, destroyed castles and other map changes from these on load
- The save checksum is recalculated

Lives, Yoshi, Retry/SRAM Plus data and any other extra data from the hack are left untouched. Switch palaces and exit count only change if you set them.

## Starting position

- **Without a base save:** the start position the hack author defined in the ROM, the same spot as a new game
- **With a base save:** wherever you last saved

## Notes

- Beaten castles are entered with **L+R**, just like in the original game.
- The tool sets *everything* to 100 %, including levels and events a hack doesn't use, so the map looks like a fully completed game. That's not a precise "open paths only" state.
- Some hacks attach their own logic to these flags, e.g. an ending or a final level locked behind a certain exit count. If something depends on the exit count, set it under *Advanced*.

## Compatibility

The save format is read from each ROM itself, so there are no per-hack presets. Supported:

- Standard SMW save format (Lunar Magic hacks), also with Retry or SRAM Plus
- SA-1 hacks
- DMA-based saves with a `$BEEF` marker (e.g. Precision86, TS2)

Hacks with a completely custom save system or no regular overworld (e.g. a level select menu) are detected and rejected instead of producing a broken file.

Tested with 35 kaizo hacks in an emulator: the save loads, all flags are set, and Mario can move freely on the map. Entering levels was spot-checked.

## Legal

This tool contains no code or data from Nintendo. It only reads the ROM you select yourself. Do not upload ROMs to this repository.

Not affiliated with or endorsed by Nintendo. Super Mario World is a trademark of Nintendo.
