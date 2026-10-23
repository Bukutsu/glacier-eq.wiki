# Supported devices

Glacier EQ matches a connected DAC against the device registry before it enables hardware operations.

`Tested` means the profile has been checked with the physical device. `Untested` means the profile is in the registry, but the current hardware behavior still needs confirmation. Some non-FiiO profiles match a whole vendor, so check the exact device before saving important settings. FiiO matching is model-specific in the unreleased expansion described below.

| Status | Device | Protocol | Bands |
| --- | --- | --- | ---: |
| Tested | EPZ TP35 Pro | Walkplay | 10 |
| Tested | TRN Black Pearl | Walkplay | 10 |
| Tested | FiiO JA11 | FiiO JA11 | 5 |
| Tested, sound controls only | Moondrop Dawn Pro | Dawn controls | None |
| Untested | Audiocular Aura | Walkplay | 10 |
| Untested | Fosi Audio DS2 / iBasso DC04 Pro | Walkplay | 10 |
| Untested | JCally JM20 / Savitech Generic | Walkplay | 10 |
| Untested | JCally JM20 Pro | Walkplay | 8 |
| Untested | JCally JM20 Pro / Alt Savitech | Walkplay | 10 |
| Untested | JCally JM12 | FiiO JA11 | 5 |
| Untested | Moondrop Dawn Pro 2 | Moondrop | 8 |
| Untested | FiiO KA15 | FiiO HID, report 7 | 10 |
| Untested | FiiO KA17 | FiiO HID, report 1 | 10 |
| Untested, unreleased | SNOWSKY Melody | FiiO HID, report 7 | 10 |
| Untested | Truthear KEYX | Walkplay | 8 |

Dawn Pro has volume, gain, LED, and reconstruction-filter controls, but no hardware EQ. Its controls need the native app, because WebHID cannot send the request they use. Dawn Pro 2 is a separate profile.

Live apply (Settings > General) works on Walkplay DACs except Fosi / iBasso. It was checked on hardware on the EPZ TP35 Pro only.

JA11 was tested on JA11 firmware. Stock JM12 uses a different USB ID and may not behave the same.

If your DAC is missing, plug it in and check the device picker. If it appears, report the model and USB ID in an [issue](https://github.com/Bukutsu/glacier-eq/issues), along with the app platform and version.

## FiiO expansion (unreleased)

The development implementation adds **30 HID model profiles** after review of
[FiiO Control Web](https://fiiocontrol.fiio.com/). These include BTR13/15/17/19/25,
QX13/QX11, K13/K13 R2R, FX17/FX25/FP3, Tiny A/Tiny B, Retro Nano, Oak Nano,
LS-TC2, and the newer gaming and JadeAudio models.

See [FiiO devices](FiiO-Devices) for all 34 registered HID models, USB modes,
expected band counts, write banks, evidence, and limits. New profiles remain
**Untested** in Glacier and are not a promise about current release downloads.
Their shared Rust path is used by native HID and WebHID.

The new routes check the device's band count before an EQ write and select the
destination bank before taking the rollback snapshot. Tiny A shares Melody's
stored User names, playback presets, and User 1–3 write destination controls.
Temporary/live apply stays off on these new profiles pending hardware checks.

**K15, K17, K17 R2R, and K19 are not supported:** the official tool uses serial,
not HID. **KA5, KA13, and unknown FiiO products are not covered by a generic
KA-series fallback.** The expansion removes that fallback. BT11, Air Link, and
QX11 support is limited to the USB modes listed on the FiiO page.

## Thanks

A huge shout-out to **AkariYui** for continuing to test JA11 and Dawn Pro for
us. Thank you for trying build after build, reporting problems, and checking
the fixes. That ongoing help has made it possible to work through hardware
issues we could not verify locally.

Thanks to [@Alpha-Wolf9933](https://github.com/Alpha-Wolf9933) for testing the TRN Black Pearl and confirming the fix.
