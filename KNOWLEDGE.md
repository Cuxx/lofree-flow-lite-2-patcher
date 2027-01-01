# Lofree Flow Lite 2: firmware notes

Findings from analysing and extending the firmware of the **Lofree Flow Lite 2, 84 keys, US layout (OE932-EN)**.
Unofficial and not affiliated with Lofree. Everything here comes from our own analysis and may contain mistakes. No Lofree code or firmware is included.

How sure we are:

- **[device]** confirmed on a real keyboard (one single unit)
- **[emulator]** checked by running the original code in an instruction emulator
- **[read]** understood from the disassembly only

Unless stated otherwise, addresses are for **V1.14**. They differ in V1.12, see [Porting](#porting-to-another-version).

## Hardware and basics

| Item | Value |
|---|---|
| MCU | Telink, 32-bit RISC-V with Andes extensions (`xandes`), BLE SDK V4.0.4.4 [read] |
| USB vendor ID | `0x388d` |
| USB product ID | `0x0032` = OE932-EN by cable, `0x0036` = its 2.4 GHz receiver |
| Status display | 120 x 28 pixels used, mounted rotated by 180 degrees [device] |
| Key lighting | separate system, 144-byte PWM buffer, IS31FL3731-compatible driver [read] |
| System timer | `0x80140200`, 24 MHz |

Other layouts have their own product IDs **and their own firmware**. In Lofree's web app the wired 84-key models are listed as: EN `0x32`, DE `0x34`, ND `0x44`, JA `0x48`, GB `0x50`, FR `0x52`.
**Never flash an image made for a different model.**

## Firmware file

Lofree's web app loads `https://lofree.tech/flowlite2/firmware/<model>/keyboard_encrypt.bin` (`dongle_encrypt.bin` for the receiver).

| Version | Size | SHA-256 |
|---|---|---|
| V1.12 | 215324 | `1d3171b11178fbb43189e4948e9816fae14766619e82d61adb8bd6be8b89e68b` |
| V1.14 | 216252 | `232d9e50ce911acfda542330715b7f85dfaaf2dde9b3bb45822a9f63c50cf824` |

- 8 bytes of plain header (`Eevision`), then the image XORed with a repeating 64-byte pattern. The pattern shows up directly wherever the image contains 64 zero bytes at a 64-byte boundary.
- Offsets inside the decoded image:

| Offset | Content |
|---|---|
| `0x18` | total length, 32 bit little endian |
| `0x20` | marker `KNLT` |
| last 4 bytes | CRC-32 (reflected, polynomial `0xEDB88320`, start `0xFFFFFFFF`, **no** final XOR) over everything before it |

- Rules for the length: `length % 16 == 4` and at most `0x40000`. A 245 KB image boots fine [device].
- There is **no signature**. The CRC protects against transfer errors only, not against a broken image.

## USB update protocol

HID interface with usage page `0xFFEF`, report ID 5, 64 bytes per packet including the ID. Unused bytes are `0xFF`.

| Packet | Bytes |
|---|---|
| Start | `05 02 02 00 01 ff` |
| Data | `05 02 <n*20> 00`, then up to n = 3 blocks of 20 bytes: sequence number (u16), 16 data bytes, CRC-16 (start `0xFFFF`, polynomial `0xA001`) over the first 18 |
| End | `05 02 06 00 02 ff <n-1 u16> <65537-n u16>`, n = number of data packets |

- Data is sent decoded, not XORed.
- The keyboard echoes every accepted packet. Wait for the echo before sending the next one [device].
- Result: `05 02 03 00 06 ff <code>`. Code 0 means success, and the keyboard restarts.

| Code | Meaning |
|---|---|
| 1 | wrong sequence |
| 3 | packet CRC |
| 4 | read-back failed |
| 7 | image CRC |
| 9 | packet length |
| 10 | `KNLT` marker missing |
| 11 | size |
| 13 | timeout |

- There are two banks of 256 KB. The new image goes to the inactive bank, and the old one is only invalidated after the CRC check passed. An interrupted transfer therefore leaves the old firmware running.
- **The updater is part of the normal firmware.** If an image passes the CRC but does not start, there is no known automatic fallback. Keep the updater code untouched.
- If no result arrives at the end, check whether the keyboard starts before flashing again.

## Memory map

| Range | Use |
|---|---|
| `0x20000000 + offset` | flash, code runs from here directly |
| `0x20003f08..0x20013f93` | copied to RAM at `0x6bd00` and executed there (key scan and other fast code) |
| `0x80000..` | variables, `.data` = image offset + `0x4c560` |
| `gp` = `0x80800` | base for nearly all variables |

Useful variables, relative to `gp`:

| V1.14 | V1.12 | Meaning |
|---|---|---|
| `0x314..0x353` | same | settings block, 64 bytes, see below |
| `0x838..0x83c` | same | brightness value for each of the 5 levels |
| `0x940` | same | battery in percent |
| `0xa70` | same | charging |
| `0xaf8` | `0xb0c` | set to 1 to request saving the settings |
| `0xafc` | `0xb14` | key layer: 0 Win, 1 Win+Fn, 2 Mac, 3 Mac+Fn |
| `0xb20` | `0xb10` | Fn held |
| `0xb2e` | `0xb1e` | report to the PC, 6 key codes |
| `0xc64` | `0xc54` | mode: 0 Bluetooth, 1 2.4 GHz, 2 cable, 3 charging only |
| `0xc98` | `0xc88` | knob counter, signed |
| `0x1f31` | same | Bluetooth slot 0..2 |
| `0x1f3c` | new | V1.14 only: remembered code for each key, 128 x u16 |
| `0x3840` | `0x3740` | display buffer, 8 bytes per column, columns from right to left |
| `0x4bec` | `0x4aec` | last reported key state, 16 bytes |
| `0x4c04` | `0x4b04` | freshly debounced key state, 16 bytes. Do not modify |

The range `0xed0..0xf8f` is never used by V1.12 or V1.14. We keep our own state there.

## Settings

- Block of 64 bytes at `gp+0x314`, stored in flash in a rotating list of slots at `0x91000`. Known fields: `+2` brightness level, `+0x1b` Win/Mac (0/1).
- Unused bytes that survive saving: `+0x32..+0x3f`. We use all of them.
- Key maps in flash: `0x96000` Win, `0x97000` Win+Fn, `0x98000` Mac, `0x99000` Mac+Fn. One 16-bit big-endian code per key.
- Key number = byte index + 16 * bit in the 16-byte key state. Examples: F4 `0x04`, W `0x22`, A `0x31`, S `0x32`, D `0x33`, Fn `0x55`. Bit 7 in bytes 1 and 2 is the mode slider, not a key.

### Why flashing normally resets everything

The updater clears bit 3 of the analog register `0x3c`. On the next start the firmware sees this and erases the settings. Changing one instruction at `0x20007e28`, so that it stores 0 instead of the flag, keeps them [device]. A reset by the user still works [emulator].

The **Reset settings** option of the patch page leaves this instruction original. The first start after flashing then resets the settings once and sets bit 3 again, so later starts keep everything [emulator].

### Settings over HID

Interface usage page `0xFF60`, usage `0x61`, 32-byte reports without ID. The keyboard answers each request.

| Command | Meaning |
|---|---|
| `21 00` | begin session |
| `22 00` | end session |
| `25 <offset hi> <offset lo> <len>` | read, data starts at byte 4 of the answer, at most 28 bytes |
| `26 <offset hi> <offset lo> <len> <data>` | write, at most 28 bytes |

A write to offset 0 starts a new slot, so always write the complete 64-byte block. Every write goes to flash: do not use this for values that change constantly.

## What V1.14 changed compared with V1.12

- Brightness levels 0/7/18/**30**/**50** instead of 0/7/18/**35**/**75**. We do not know the reason.
- Special key assignments (layers, media and so on) remember the code they were pressed with, and release exactly that code. Presumably a fix for stuck keys when Fn is released first.
- The receiver firmware is unchanged. The rest of the code is practically the same, only moved.

## How the extension works

The original firmware stays in place. Our C code is appended behind it, at `0x20034cb0`, and reached through small jumps. About 680 bytes inside Lofree's part differ: jumps, length field, two single instructions, and two small helper routines placed in two banner images that are never shown.

1. **Switches:** every jump first asks whether our part is enabled. If not, the replaced original instruction runs and the original continues.
2. **Guard:** after power-on the display stays dark for 0.1 s. Then the guard verifies a checksum over the appended code. Only if it matches is our part enabled. A damaged or missing extension means original behaviour [emulator].
3. **Emergency switch:** Fn held from power-on for 3 s keeps our part disabled until the next start [device].

Hook points (V1.14):

| Address | Purpose |
|---|---|
| `0x20019a2c` | display routine, start (also runs the guard) |
| `0x20019a98`, `0x20019b38` | after drawing the left and middle field |
| `0x20019624`, `0x2002b758` | battery icon, charging animation |
| `0x20014acc` | knob |
| `0x200178a4`, `0x20017b64` | Fn+F5, Fn+F6 |
| `0x2001f04c`, `0x2001e6dc` | brightness set by the app |
| `0x200122ce` | key scan, after debouncing. Runs in RAM, so the jump needs `auipc` + `jalr` |

Useful original functions: `0x2002b614` copies a 28-row image into the display buffer, `0x2002b6d0` sends part of the buffer to the display.

### SnapTap

After debouncing, we pass a filtered **copy** of the key state to the original code. If both keys of a pair (A+D, W+S) are held, the older one is removed from the copy. Debouncing never sees the change. It costs up to about 250 extra instructions per scan [emulator]. The effect on latency has not been measured.

### Data we store in the settings block

| Bytes | Content |
|---|---|
| `+0x32..0x3b`, `+0x3e`, `+0x3f` | name: 12 characters of 7 bits, 2 bits battery style, 2 bits format, check byte |
| `+0x3c`, `+0x3d` | 5 bits fine brightness, 5 bits Win/Mac per connection (BT1, BT2, BT3, 2.4 GHz, cable), 5 bits check value. Check value XOR 16 = SnapTap on |

Check value: `(brightness + mac * 3 + 21) & 31`. The brightness is an index into a 25-step curve, not the raw value.

## Porting to another version

1. Decode both images and compare them instruction by instruction, ignoring addresses. This separates real changes from moved code.
2. Build a table old address -> new address **from the matching instructions**. Do not just add a constant. From V1.12 to V1.14, code moved by different amounts, and variables by `-0x14`, `-4`, `+0x10`, `+0x100` or not at all.
3. Read the replaced original instructions from the new image again. Those that address variables change too.
4. Check again that the RAM range, the settings bytes and the two banner images are still unused.
5. Compare tables, not only code. The new brightness values were found only that way.
6. Run original and patched code side by side in an emulator and compare RAM and display output. Then test on a device.

## Pitfalls

- The CRC says nothing about whether an image works. Test first, flash second.
- Flash only by cable. Nothing here was tested over 2.4 GHz or Bluetooth.
- Standard RISC-V disassemblers do not know the Andes instructions (`gp`-relative loads and stores, compare-and-branch with constants, bit fields).
- Constants that look like addresses may be something else. `0x388d` is the USB vendor ID.
- In mode 1 and 2 the slider bits are permanently set in the key state. Code that checks for "no key pressed" must mask them out.

## Open questions

- Actual key scan rate, and how long drawing blocks the scan
- Whether custom HID data from the PC gets through the 2.4 GHz receiver
- Whether updates over Bluetooth still work with the longer image. The Bluetooth path seems to have a smaller size limit [read]
- What the boot ROM does with an image that does not start
