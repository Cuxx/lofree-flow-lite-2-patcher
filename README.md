# Lofree Flow Lite 2: extended firmware

Adds SnapTap, a custom display name and a few other features to the official V1.14 firmware of the Lofree Flow Lite 2. Everything runs in one HTML page, with nothing to install.

**[Open the patch page](https://cuxx.github.io/lofree-flow-lite-2-patcher/Lofree-Patch.html)** (Chrome or Edge on a PC)

> [!WARNING]
> Only for the **84-key model with US layout (OE932-EN)**. Other layouts and the 100-key model use different firmware.
> This project is unofficial and not affiliated with Lofree. Flashing is at your own risk and may void your warranty.

## Features

- **SnapTap** for A+D and W+S: the key pressed last wins. Toggle with Fn+F4
- **Custom name** on the display, up to 12 characters
- **Battery percentage** on the display. Holding Fn also shows Win/Mac and the current connection
- **Fine brightness control** with Fn + scroll wheel: 25 small levels from off to maximum, instead of the original 5. The display shows the percentage while you turn
- **Win/Mac is remembered** separately for each connection
- **Settings survive flashing**, with an optional reset to factory settings
- **Choice of maximum brightness:** 75 as in V1.12, or 50 as in Lofree's V1.14

## Installation

You need Chrome or Edge on a PC and a USB cable.

1. Open the [patch page](https://cuxx.github.io/lofree-flow-lite-2-patcher/Lofree-Patch.html). You can also download `Lofree-Patch.html` and open it from your PC.
2. Download the official V1.14 firmware from Lofree: [keyboard_encrypt.bin](https://lofree.tech/flowlite2/firmware/OE932-EN/keyboard_encrypt.bin). Select it on the page.
3. Choose the maximum brightness. Turn on **Reset settings** only if you want to start from factory settings.
4. Connect the keyboard by cable, set its switch to wired and close other Lofree pages.
5. Flash, and keep the cable connected until the page reports success.
6. Set your name and the battery display in step 4 of the page.

The page accepts only the exact official V1.14 file. If Lofree releases a newer version, this patch will not fit it.

## Going back to the original

Use the same page and choose **Back to original V1.14**. This resets the keyboard's settings.

## If something goes wrong

- **Flashing was interrupted:** the previous firmware stays valid. Reconnect the keyboard and try again.
- **No answer at the end:** do not flash again right away. First check whether the keyboard starts normally.
- **The extension misbehaves:** hold Fn before powering on and keep holding it for about 3 seconds. The keyboard then runs like the original until the next start.

There is no known automatic recovery if a firmware image does not start.

## SnapTap in games

Some games ban SnapTap, for example Counter-Strike 2. Turn it off with Fn+F4 before playing them.

## Status

Tested on one real keyboard:

- both versions, with brightness up to 75 and up to 50
- this patch page, including the **Reset settings** option

## How it works

The page contains only our own changes, not Lofree's firmware. It applies them to the file you downloaded and verifies the result before flashing. Your file is processed locally and not uploaded.

File format, update protocol, memory map and porting notes are in [KNOWLEDGE.md](KNOWLEDGE.md).

## License

[MIT](LICENSE). This covers the work in this repository only. The original firmware belongs to Lofree and is not included.
