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
| Tested, sound controls only | Moondrop Dawn Pro | Dawn controls | None |
| Untested | Moondrop Dawn Pro 2 | Moondrop | 8 |
| Untested | FiiO JA11 | FiiO JA11 | 5 |
| Untested | JCally JM12 | FiiO JA11 | 5 |
| Untested | FiiO KA Series | FiiO | 10 |
| Untested | Truthear KEYX | Walkplay | 8 |

The registry is defined in [`glacier-core/src/device/catalog.rs`](https://github.com/Bukutsu/glacier-eq/blob/main/glacier-core/src/device/catalog.rs). The CLI can print the same data:

```sh
glacier-eq-cli devices
```

Walkplay profiles expose the full filter type set. EQ-capable Moondrop and FiiO
profiles support Peak, Low Shelf, and High Shelf filters. The original Dawn Pro
has volume, gain, LED, and reconstruction-filter controls, but no hardware EQ.
Its controls require the native app; WebHID cannot request the input GET_REPORT
they need. The app explains why EQ Read/Write actions are hidden, while keeping
EQ editing and export available for a system equalizer. Dawn Pro 2 is a separate
profile.

Available gain, frequency, Q, and band limits depend on the profile.

JA11 supports USB IDs `2972:0101` and `2972:0102` for its USB audio modes.
Stock JM12 uses a separate USB ID. Tester results for JA11 firmware running on
a JM12 do not establish that every original JA11 or stock JM12 behaves the same.

Recent Walkplay pacing and reset behavior were checked on EPZ TP35 Pro on
Linux. Other Walkplay devices, Windows runtime behavior, and persistence across
a physical power cycle need their own checks. TP35 microphone readback can
differ by 1 dB for some values; the official app writes the same bytes.

Walkplay and Savitech devices may also expose DAC filter, amp mode, output gain, balance, mic monitor, and reset controls.

If your DAC is missing, plug it in and check the device picker. If it appears, report the model and USB ID in an [issue](https://github.com/Bukutsu/glacier-eq/issues), along with the app platform and version.

## Thanks

A huge shout-out to **AkariYui** for continuing to test JA11 and Dawn Pro for
us. Thank you for trying build after build, reporting problems, and checking
the fixes. That ongoing help has made it possible to work through hardware
issues we could not verify locally.

Thanks to [@Alpha-Wolf9933](https://github.com/Alpha-Wolf9933) for testing the TRN Black Pearl and confirming the fix.
