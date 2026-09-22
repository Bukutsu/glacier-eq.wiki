# Glacier EQ

Glacier EQ edits the parametric EQ on supported USB DACs. It works offline and saves settings to the DAC, so the tuning stays with the device.

## Links

- [Repository](https://github.com/Bukutsu/glacier-eq): source code, issues, and releases.
- [Web app](https://bukutsu.github.io/glacier-eq/): use Glacier EQ in Chrome or Edge.
- [Releases](https://github.com/Bukutsu/glacier-eq/releases): desktop and Android downloads.

## Pages

- [Installation](Installation): web, desktop, Android, Arch Linux, and source builds.
- [Supported devices](Supported-Devices): device profiles, protocols, and current status.
- [Troubleshooting](Troubleshooting): Linux HID permissions and connection checks.
- [CLI reference](CLI): profiles, AutoEQ, hardware access, and DAC controls.
- [Development](Development): dependencies, build commands, Android setup, and project layout.

## Quick start

1. Plug in a supported DAC.
2. Open Glacier EQ and select the DAC.
3. Click **Connect**, then **Pull** to read the current settings.
4. Adjust the preamp and EQ bands.
5. Click **Push** to save the changes to the DAC.

Use **Apply** when you want to test a setting in RAM on a device that supports RAM apply. Save a tuning as a profile when you want to switch back to it later.

## Supported devices

The two devices below have been tested with hardware:

| Status | Device |
| --- | --- |
| Tested | EPZ TP35 Pro |
| Tested | TRN Black Pearl |

The device registry also includes profiles for Audiocular, Fosi Audio, iBasso, JCally, Moondrop, FiiO, and Truthear models. See [Supported devices](Supported-Devices) before connecting one of them.
