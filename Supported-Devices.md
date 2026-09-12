# Supported Devices

If your DAC is listed below, plug it in and check the device picker. `Family match` means the USB family looks compatible; the exact model still needs more hardware testing.

| Status | Device |
| --- | --- |
| Confirmed | EPZ TP35 Pro |
| Confirmed | TRN Black Pearl |
| Family match | Audiocular Aura |
| Family match | Fosi Audio DS2 / iBasso DC04 Pro |
| Family match | JCally JM20 / Savitech Generic |
| Family match | JCally JM20 Pro / Alt Savitech |
| Testing | Moondrop Dawn Pro |
| Testing | Moondrop Dawn Pro 2 |
| Testing | FiiO JA11 |
| Testing | JCally JM12 |
| Testing | FiiO KA Series |
| Testing | Truthear KEYX |

Discovery, validation, capabilities, and the device picker all use the registry in [`glacier-core/src/device/walkplay.rs`](https://github.com/Bukutsu/glacier-eq/blob/main/glacier-core/src/device/walkplay.rs).

Protocols supported: Walkplay/Savitech, Moondrop, and FiiO.

Hardware extras on supported Walkplay/Savitech DACs: DAC filter, amp mode, output gain, balance, mic monitor, and reset.

Not listed? Plug it in — if it shows up in the picker, report it in [Issues](https://github.com/Bukutsu/glacier-eq/issues) so the list can grow.
