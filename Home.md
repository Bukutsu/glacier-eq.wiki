# Glacier EQ

Parametric EQ editor for USB DACs. It talks to supported DACs over HID and keeps your edits on the device. Works offline.

## Links

- [Main repository](https://github.com/Bukutsu/glacier-eq): source code, issues, and releases.
- [Web version](https://bukutsu.github.io/glacier-eq/): use Glacier EQ directly in your browser.

## Documentation

- [Installation](Installation): web, desktop, Android, Arch, and from-source builds.
- [Supported devices](Supported-Devices): full compatibility list and protocols.
- [Troubleshooting](Troubleshooting): Linux HID permissions and connection fixes.
- [CLI reference](CLI): syntax and examples for the `glacier-eq-cli` tool (profiles, AutoEQ, and direct hardware control).
- [Development](Development): dependencies, build commands, Android setup, project layout, and roadmap.

## GUI quick start

1. Plug in a supported DAC.
2. Open Glacier EQ (desktop, Android, or web).
3. Select the DAC and connect.
4. Pull the current hardware state.
5. Edit preamp, bands, filter type, frequency, gain, and Q.
6. Push changes back to the device.

## Supported devices

If your DAC is listed below, plug it in and check the device picker. `Family match` means the USB family looks compatible, but the exact model still needs more hardware reports.

| Status | Device |
| --- | --- |
| Confirmed | EPZ TP35 Pro |
| Confirmed | TRN Black Pearl |
| Family match | Audiocular Aura |
| Family match | Fosi Audio DS2 / iBasso DC04 Pro |
| Family match | JCally JM20 / Savitech Generic |
| Family match | JCally JM20 Pro / Alt Savitech |
| Testing | Moondrop Dawn Pro / Dawn Pro 2 |
| Testing | FiiO JA11 / KA Series |
| Testing | JCally JM12 |
| Testing | Truthear KEYX |

Full details: [Supported devices](Supported-Devices).
