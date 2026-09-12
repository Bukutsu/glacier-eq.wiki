# Supported devices

If your DAC is listed below, plug it in and check the device picker. `Family match` means the USB family looks compatible, but the exact model still needs more hardware reports.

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

Supported devices are defined in the registry in [`glacier-core/src/device/walkplay.rs`](https://github.com/Bukutsu/glacier-eq/blob/main/glacier-core/src/device/walkplay.rs). Discovery, validation, and the picker all read from it.

Protocols: Walkplay/Savitech, Moondrop, and FiiO.

Hardware extras on supported Walkplay/Savitech DACs: DAC filter, amp mode, output gain, balance, mic monitor, and reset.

Not listed? Plug it in. If it shows up in the picker, report it in [Issues](https://github.com/Bukutsu/glacier-eq/issues) so the list can grow.

## Thanks

Thanks to [@Alpha-Wolf9933](https://github.com/Alpha-Wolf9933) for testing the TRN Black Pearl and confirming the fix.
