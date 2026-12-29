# Installing Marionette Company, the English translation (v1.0.1)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Marionette Company (Japan)** (SLPS-02058), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Marionette Company (Japan) (Track 01).bin` | 600,903,072 bytes | `0cad9b255d5df62637417bd3b77df8e8ecf3021e` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 01 is patched. Put Marionette Company (English).cue from the zip next to the patched file and your untouched Track 02 to Track 13 files, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `MarionetteCompany-EN-v1.0.1.xdelta` | The patch |
| `Marionette Company (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Marionette Company (Japan) (Track 01).bin`
2. XDelta patch = `MarionetteCompany-EN-v1.0.1.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Marionette Company (English) (Track 01).bin`.

### With the command line

```
xdelta3 -d -s "Marionette Company (Japan) (Track 01).bin" "MarionetteCompany-EN-v1.0.1.xdelta" "Marionette Company (English) (Track 01).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Marionette Company (English) (Track 01).bin` | 603,285,648 bytes | `959e89a9167383e13376174711992d70ff5778ea` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
