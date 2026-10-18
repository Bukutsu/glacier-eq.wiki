# Supported devices

Glacier EQ matches a connected DAC against the device registry before it enables hardware operations.

`Tested` means the profile has been checked with the physical device. `Untested` means the profile is in the registry, but the current hardware behavior still needs confirmation. A vendor-wide profile can match more than one model, so check the exact device before saving important settings.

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
| Untested | FiiO KA Series | FiiO | 10 |
| Untested | Truthear KEYX | Walkplay | 8 |

Dawn Pro has volume, gain, LED, and reconstruction-filter controls, but no hardware EQ. Its controls need the native app, because WebHID cannot send the request they use. Dawn Pro 2 is a separate profile.

Live apply (Settings > General) works on Walkplay DACs except Fosi / iBasso. It was checked on hardware on the EPZ TP35 Pro only.

JA11 was tested on JA11 firmware. Stock JM12 uses a different USB ID and may not behave the same.

If your DAC is missing, plug it in and check the device picker. If it appears, report the model and USB ID in an [issue](https://github.com/Bukutsu/glacier-eq/issues), along with the app platform and version.

## Thanks

A huge shout-out to **AkariYui** for continuing to test JA11 and Dawn Pro for
us. Thank you for trying build after build, reporting problems, and checking
the fixes. That ongoing help has made it possible to work through hardware
issues we could not verify locally.

Thanks to [@Alpha-Wolf9933](https://github.com/Alpha-Wolf9933) for testing the TRN Black Pearl and confirming the fix.
