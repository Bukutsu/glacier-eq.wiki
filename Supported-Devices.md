# Supported devices

Glacier EQ matches a connected DAC against the device registry before it enables hardware operations.

`Tested` means the profile has been checked with the physical device. `Untested` means the profile is in the registry, but the current hardware behavior still needs confirmation. A vendor-wide profile can match more than one model, so check the exact device before saving important settings.

| Status | Device | Protocol | Bands |
| --- | --- | --- | ---: |
| Tested | EPZ TP35 Pro | Walkplay | 10 |
| Tested | TRN Black Pearl | Walkplay | 10 |
| Untested | Audiocular Aura | Walkplay | 10 |
| Untested | Fosi Audio DS2 / iBasso DC04 Pro | Walkplay | 10 |
| Untested | JCally JM20 / Savitech Generic | Walkplay | 10 |
| Untested | JCally JM20 Pro / Alt Savitech | Walkplay | 10 |
| Untested | Moondrop Dawn Pro | Moondrop | 10 |
| Untested | Moondrop Dawn Pro 2 | Moondrop | 10 |
| Untested | FiiO JA11 | FiiO JA11 | 5 |
| Untested | JCally JM12 | FiiO JA11 | 5 |
| Untested | FiiO KA Series | FiiO | 10 |
| Untested | Truthear KEYX | Walkplay | 8 |

The registry is defined in [`glacier-core/src/device/walkplay.rs`](https://github.com/Bukutsu/glacier-eq/blob/main/glacier-core/src/device/walkplay.rs). The CLI can print the same data:

```sh
glacier-eq-cli devices
```

Walkplay profiles expose the full filter type set. Moondrop and FiiO profiles support Peak, Low Shelf, and High Shelf filters. Available gain, frequency, Q, and band limits depend on the profile.

Walkplay and Savitech devices may also expose DAC filter, amp mode, output gain, balance, mic monitor, and reset controls.

If your DAC is missing, plug it in and check the device picker. If it appears, report the model and USB ID in an [issue](https://github.com/Bukutsu/glacier-eq/issues), along with the app platform and version.

## Thanks

Thanks to [@Alpha-Wolf9933](https://github.com/Alpha-Wolf9933) for testing the TRN Black Pearl and confirming the fix.
