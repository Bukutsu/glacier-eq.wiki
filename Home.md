# Glacier EQ

Glacier EQ reads and edits the parametric EQ on supported USB DAC dongles. The settings are stored on the DAC, so they stay when you use it with another device. It works offline and needs no account.

## Links

- [Repository](https://github.com/Bukutsu/glacier-eq): source code, issues, and releases.
- [Web app](https://bukutsu.github.io/glacier-eq/): use Glacier EQ in Chrome or Edge.
- [Releases](https://github.com/Bukutsu/glacier-eq/releases): desktop and Android downloads.

## Pages

- [Installation](Installation): web, desktop, Android, Arch Linux, and source builds.
- [Supported devices](https://bukutsu.github.io/glacier-eq/#/supported-devices): searchable catalog and test status from the web build.
- [FiiO protocol notes](FiiO-Devices): USB modes, write constraints, sources, and limits.
- [Troubleshooting](Troubleshooting): Linux USB permissions, connection checks, and reset errors.
- [CLI reference](CLI): profiles, AutoEQ, hardware access, and DAC controls.
- [Development](Development): dependencies, build commands, Android setup, and project layout.

## Quick start

1. Plug in a supported DAC.
2. Open Glacier EQ and click **Connect DAC**.
3. Use **Read from DAC** to load the current settings.
4. Adjust the preamp and EQ bands.
5. Use **Write to DAC** to save the changes. On mobile, this is **Save to DAC**.

## What the app does

- **EQ**: edit bands by dragging on the graph or typing values. Each DAC has its own band count and filter types, and the empty editor tells you what yours supports.
- **Tuning**: add a headphone measurement and a target curve, then generate an EQ. With five bands or fewer the fit is rough, so the app warns you before you write it.
- **Profiles**: save, load, import, and export EQ profiles in AutoEQ text format. Loading a profile changes the editor, not the DAC. **Default EQ** is a read-only flat profile; edits to it are saved under a new name.
- **Device**: DAC-specific controls and maintenance. Walkplay DACs have reconstruction filter, amp mode (Class H or Class AB), gain, balance, and mic volume. The JA11 has mic, USB audio mode, and hardware volume. The original Dawn Pro has sound controls but no hardware EQ.
- **Settings**: read EQ on connect, verify after writing, ISO frequency snapping, color theme, the diagnostics log, and Linux USB permissions.

Compatible DACs also offer a temporary apply that sends the EQ to the DAC's RAM without saving it. On Walkplay DACs, **Live apply** (Settings > General, off by default) sends each edit as you make it and saves once you pause. It was added after v0.15.0.

The app keeps unfinished editor changes after an unexpected close and offers to restore them. Recovery never connects to or writes to a DAC. Reading the DAC without editing does not create a draft.

## A huge thank-you to AkariYui

**AkariYui**, thank you for keeping at the JA11 and Dawn Pro testing with us!
Repeatedly trying builds, reporting what broke, and checking the next fix
takes real time. Your continued help has let us work through problems we
could not verify on our own hardware, and we really appreciate it.

## Supported devices

Tested: EPZ TP35 Pro, TRN Black Pearl, FiiO JA11, and Moondrop Dawn Pro (sound controls only). Audiocular, Fosi Audio, iBasso, JCally, Moondrop Dawn Pro 2, FiiO KA series, and Truthear models are supported but untested. See [Supported devices](Supported-Devices).

The repository's [changelog](https://github.com/Bukutsu/glacier-eq/blob/main/CHANGELOG.md) lists release history and upcoming changes. Current source may differ from the latest release.
