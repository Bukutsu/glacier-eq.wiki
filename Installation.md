# Installation

## Web app

Open [bukutsu.github.io/glacier-eq](https://bukutsu.github.io/glacier-eq/) in Chrome or Edge. There is nothing to install. The browser must support WebHID.

The original Dawn Pro sound controls need the native app, because WebHID cannot send the request they use.

## Desktop and Android

Download the latest build from the [releases page](https://github.com/Bukutsu/glacier-eq/releases).

| Platform | Files |
| --- | --- |
| Linux (x64) | `.AppImage`, `.deb`, `.rpm` |
| Windows (x64) | `.exe` installer, `.msi`, portable `.zip` |
| macOS | `.dmg` for Apple silicon and Intel |
| Android | `.apk` (arm64) |

The portable Windows zip is one self-contained exe. It needs the WebView2 runtime. It was added after v0.15.0, so older releases do not have it.

The desktop build accesses USB HID devices directly. Android builds need a DAC connected through a compatible USB adapter.

Linux binaries built on a recent distribution are not guaranteed to run on older system libraries. If a build will not start, report the distribution, version, and loader error.

On Linux you also need USB permissions for the DAC. See [Troubleshooting](Troubleshooting).

## Arch Linux

The repository includes a PKGBUILD. Build and install it from a checkout:

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
scripts/makepkg-local -si
```

The script runs `makepkg` on a copy of the PKGBUILD, because `makepkg` rewrites `pkgver` in the file it runs from. Plain `makepkg -si` also works but leaves that file modified. The package file is written to the checkout root.

The package installs the desktop app, `glacier-eq-cli`, and the `69-glacier-eq.rules` udev file. Reconnect the DAC after installation if it was already plugged in.

## From source

Install the system dependencies listed in [Development](Development), then run:

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
npm ci
rustup target add wasm32-unknown-unknown
npm run wasm:build
npm run tauri -- dev
```

For a web development build, use `npm run dev`. For Android setup and build commands, see [Development](Development).
