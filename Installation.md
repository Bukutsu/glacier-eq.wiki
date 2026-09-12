# Installation

## Easiest: web version

Open [bukutsu.github.io/glacier-eq](https://bukutsu.github.io/glacier-eq/) in Chrome or Edge. Nothing to install. Needs a Chromium browser with WebHID.

## Desktop and Android

Download a build from the [releases page](https://github.com/Bukutsu/glacier-eq/releases).

### Arch Linux (AUR / PKGBUILD)

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
makepkg -si
```

The package installs `udev/69-glacier-eq.rules`. Replug the DAC after installation. The desktop build should then open it without asking polkit for elevation.

### From source

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
npm install
npm run tauri dev
```

See [Development](Development) for system dependencies and build commands.

If the browser or app can't open the device on Linux, see [Troubleshooting](Troubleshooting).
