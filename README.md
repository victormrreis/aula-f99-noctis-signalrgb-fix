# AULA F99 Noctis / Brazilian ABNT2 — SignalRGB `0xC3` fix

Does SignalRGB show your **AULA F99 Noctis ABNT2** as **“Sinowealth Device”**? Check the device log for `Unknown Device ID: [195]`. On the tested keyboard, SignalRGB could open the HID interface but had no entry for model `195` (`0xC3`). This community fix maps that ID to the F99 lighting layout already in SignalRGB.

[Leia em português](README-PTBR.md) · [Install over USB](#install) · [Uninstall](#uninstall) · [Technical summary](#technical-summary)

> [!IMPORTANT]
> **Use the USB cable for lighting effects.** The default installation covers USB only. The experimental receiver plugin runs at about 21 fps compared with about 44 fps over USB. **Do not flash the keyboard firmware.**

## Tested device

The tests used an **AULA F99 Noctis** with a Brazilian **ABNT2** layout and SignalRGB **2.5.86**.

| Connection | USB VID:PID | What SignalRGB showed before the fix |
|---|---|---|
| USB cable | `258A:010C` | Sinowealth Device, internal model ID `195` (`0xC3`) |
| 2.4 GHz receiver | `3554:FA09` | OEM Wireless Keyboard, one LED for the whole board |

Other SinoWealth keyboards share `258A:010C`. Check the keyboard model and the **internal ID** in the wired device log before installing. These are the messages seen on the tested unit.

```text
Unknown Device ID: [195]
Model not found in library!
Unknown protocol for 195
```

## Install

1. Download this repository or the latest release ZIP and extract it.
2. Connect the keyboard by USB. Save any changes and close SignalRGB completely. The installer stops any remaining SignalRGB processes.
3. Open PowerShell in the extracted folder and run the command below.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Install.ps1
```

4. Reopen SignalRGB and look for **AULA F99 Noctis ABNT2** in place of **Sinowealth Device**.

If the installer cannot find the built-in plugin, open or update SignalRGB once, close it and try again. If the F99 entry has changed, **do not force the patch**. Report the SignalRGB version and a device log with personal details removed.

## Uninstall

> [!CAUTION]
> The uninstaller checks **both** the wired and wireless plugin filenames, even if you installed only the USB fix. Save a separate copy of any custom plugins you want to keep before running it.

Close SignalRGB and run this command from the extracted folder.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Uninstall.ps1
```

For each plugin, the script removes the user copy and attempts to restore the most recent matching backup. With no backup, SignalRGB loads the built-in plugin after restart. Reopen SignalRGB to check the result.

## What the installer does

The repository does **not** redistribute the full SignalRGB SinoWealth plugin. [`Install.ps1`](scripts/Install.ps1) looks for `Sinowealth_Keyboard_Controller.js` on your PC, backs up any existing user copy and writes the patched copy under `WhirlwindFX\Plugins` in your Documents folder. The built-in file stays in place.

The wired patch adds one model entry.

```js
195: {
    name: "AULA F99 Noctis ABNT2",
    image: "https://assets.signalrgb.com/devices/brands/aula/keyboards/f99.png",
    layout: "F99"
},
```

When the built-in plugin already recognises ID `195`, the script skips the wired patch. If you opt into `-Dongle`, it installs the receiver plugin separately, backing up any existing copy first. Neither option flashes the keyboard or changes the Windows keyboard mapping in the registry.

## 2.4 GHz receiver (dongle): per-key RGB

> [!WARNING]
> **Optional pre-release. Not recommended for everyday use.** Fast effects still stutter on the receiver. For testing, download the [v1.1.0-beta.1 pre-release](https://github.com/victormrreis/aula-f99-noctis-signalrgb-fix/releases/tag/v1.1.0-beta.1) or the repository, extract it and close SignalRGB. In PowerShell, from the extracted folder, run the following command.
>
> ```powershell
> powershell -ExecutionPolicy Bypass -File .\scripts\Install.ps1 -Dongle
> ```

The receiver identifies itself as **2.4G Wireless Receiver**. The [wireless plugin](plugins/OEM_Keyboard_Wireless_Controller.js) overrides the stock single-colour mapping and shows **AULA F99 Noctis (2.4G)** with per-key lighting. Both connections use the same F99 layout. The extra ABNT2 keys remain unmapped.

### Choosing a setting

| SignalRGB control | Effect |
|---|---|
| **2.4G Smoothness / Colors** | Start with **Balanced** (10 packets per frame). **Smoothest** (8) uses fewer packets. **More colors** (13) may stutter. |
| **2.4G Motion Smoothing** | Off, Light, Medium (default) or Strong. Blending with the previous frame softens colour changes at the cost of a little extra delay. |
| **2.4G Log Stats** | Reports fps, packets per frame and palette size in the device console every five seconds. |

SignalRGB controls the keyboard position on the **Layout** canvas. Drag it into place once and SignalRGB remembers the position.

### Why the receiver is slower

The receiver uses 20-byte output reports on interface 1, usage page `0xFF02`. Each colour group contains `[R, G, B, count, keycodes…]` and can span packets. The keycodes match the wired F99 LED indexes. This work builds on the community research in [OpenRGB issue #5166](https://gitlab.com/CalcProgrammer1/OpenRGB/-/work_items/5166).

The [receiver measurements](diagnostics/2.4g-receiver-measurements.txt) showed smooth motion at up to about 10 packets per frame and below roughly 230 packets per second. Giving every key a unique colour would take about 38 packets per frame. The plugin uses a median-cut palette to fit the selected budget and spaces frames according to their size. It sends even single-colour frames per key because the solid command (`0x23`) stutters. It reserves that command for turning all LEDs off.

In SignalRGB, writing 10 packets took about 28 ms in `device.write`. The default wait after `Render` added about 33 ms. Calling `device.setFrameRateTarget(60)` brought the observed rate from about 16 to 21 fps. SignalRGB marks this API as development-only. Reducing the budget to eight packets gave no visible improvement, suggesting the radio or keyboard limits the frame rate.

## Important notes

- This workaround was tested on one keyboard reporting `0xC3`. A matching VID:PID alone cannot establish compatibility.
- A user plugin takes precedence over future built-in updates. When SignalRGB adds this model, remove the old override and check that the stock plugin loads.
- No firmware update is required.

## Technical summary

The wired controller already knows the F99 LED positions. Adding model `195` lets SignalRGB select that layout for the following device.

```text
VID:PID:       258A:010C
Model ID:      195 decimal / 0xC3
HID interface: 1
Usage page:    0xFF00
Collection:    6
```

See [`PATCH.md`](PATCH.md) and the [original diagnostic log](diagnostics/signalrgb-device-id-0xC3.txt).

## Disclaimer

This community workaround is independent of SignalRGB and AULA. SignalRGB, WhirlwindFX, AULA and SinoWealth are trademarks or names belonging to their respective owners.
