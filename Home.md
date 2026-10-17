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
3. Use **Read from DAC** to load the current settings.
4. Adjust the preamp and EQ bands.
5. Use **Write to DAC** to save the changes. On mobile, this is **Save to DAC**.

Compatible DACs also offer a temporary apply action. Loading a profile changes
the editor, not the DAC. **Default EQ** is a read-only flat profile you can load
and send to the DAC; edits can be saved under a new name.

The app offers recovery for unfinished editor changes after an unexpected
close. Recovery never connects to or writes to a DAC. An unmodified DAC read
does not create a recovery draft. On mobile, Restore and Discard appear
directly in the workspace instead of forcing the full header open.

Mobile Profiles puts the current EQ above a searchable saved library.
Save and rename use focused dialogs, and the response preview starts collapsed.
While More band settings is expanded, the EQ graph stays pinned on taller
mobile screens. It releases when the on-screen keyboard opens; mobile graph
dots are display-only.

## A huge thank-you to AkariYui

**AkariYui**, thank you for keeping at the JA11 and Dawn Pro testing with us!
Repeatedly trying builds, reporting what broke, and checking the next fix
takes real time. Your continued help has let us work through problems we
could not verify on our own hardware, and we really appreciate it.

## Supported devices

Hardware coverage depends on the operation and platform:

| Status | Device |
| --- | --- |
| Tested | EPZ TP35 Pro |
| Tested | TRN Black Pearl |
| Tested, sound controls only; no hardware EQ | Moondrop Dawn Pro |

The device registry also includes profiles for Audiocular, Fosi Audio, iBasso,
JCally, Moondrop, FiiO, and Truthear models. See [Supported devices](Supported-Devices)
before connecting one of them. JA11-firmware tester reports do not establish
coverage of every original JA11 or stock JM12 variant.

For changes not yet in a published build, see the repository's
[Unreleased changelog](https://github.com/Bukutsu/glacier-eq/blob/main/CHANGELOG.md).
Current source may differ from the latest release.
