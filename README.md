# Allium / Lily58 ZMK Firmware

This repository contains ZMK firmware for **three split keyboard boards**, each with a **left** and a **right** half:

| Board | Keys | Left firmware | Right firmware |
|-------|------|---------------|----------------|
| Allium36 | 36 | `allium36_left`  | `allium36_right`  |
| Allium46 | 46 | `allium46_left`  | `allium46_right`  |
| Lily58   | 58 | `lily58_left`    | `lily58_right`    |

All builds target the **nice!nano v2** with the **nice!oled** display.

---

## Downloading the Firmware

Firmware is compiled automatically by GitHub Actions on every push to the `main` branch.

1. Open the **Actions** tab of this repository.
2. Click the latest **Build** workflow run.
3. Scroll down to the **Artifacts** section at the bottom of the page and download the `firmware` zip archive.
4. Extract the zip. Inside you will find one `.uf2` file per keyboard half:
   - `allium36_left` / `allium36_right`
   - `allium46_left` / `allium46_right`
   - `lily58_left` / `lily58_right`
   - `settings_reset`

> **Note:** Downloading artifacts from GitHub Actions requires logging in with a GitHub account. If you want to share the firmware with someone who doesn't have an account, download the zip yourself and send them the `.uf2` files directly, or attach them to a GitHub **Release** (Release assets can be downloaded without a login).

---

## Flashing Instructions

Each half must be flashed with its **matching** firmware — the left half gets the `*_left` file and the right half gets the `*_right` file.

**Important:** Always flash the `settings_reset` firmware once before flashing the keyboard firmware. This clears the previous configuration and prevents issues after switching boards, display types, or keymaps.

### Full flash (recommended for first-time setup or after changing the board / display)

1. Plug in the **right** half.
2. Press the physical reset button (located on the inner side of the board) **twice quickly**. A removable drive named **NICENANO** will appear on your computer.
3. Drag and drop the `settings_reset` `.uf2` file into that drive. The drive will unmount automatically when done — you may see a transfer error, which is normal and can be ignored.
4. Unplug the right half.
5. Plug in the **left** half and repeat steps 2–3 using the same `settings_reset` file. Leave it plugged in after the transfer.
6. Press the reset button **twice** on the left half again. Drag and drop the matching `*_left` firmware file into the drive. Unplug when done.
7. Plug in the **right** half. Press the reset button **twice**. Drag and drop the matching `*_right` firmware file into the drive.

### Keymap-only updates

If only the keymap or configuration changed (not the board or display type), you can flash the matching `*_left` / `*_right` firmware directly to each half without re-running `settings_reset`. If you experience unexpected behavior afterwards, re-flash `settings_reset` first and then the keyboard firmware again.

---

## Bluetooth

ZMK uses secure Bluetooth profiles — only one device can be paired per profile slot. If you run into pairing or connection issues, wipe the stored profiles by triggering the `BT_CLR_ALL` key combo found on the lower layer.