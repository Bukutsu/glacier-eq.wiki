# Installation

## Web app

Open [bukutsu.github.io/glacier-eq](https://bukutsu.github.io/glacier-eq/) in Chrome or Edge. There is nothing to install. The browser must support WebHID.

## Desktop and Android

Download the latest build from the [releases page](https://github.com/Bukutsu/glacier-eq/releases).

The desktop build accesses USB HID devices directly. Android builds need a DAC connected through a compatible USB adapter.

## Arch Linux

The repository includes a PKGBUILD. Build and install it from a checkout:

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
makepkg -si
```

The package installs the desktop app, `glacier-eq-cli`, and the `69-glacier-eq.rules` udev file. Reconnect the DAC after installation if it was already plugged in.

## From source

Install the system dependencies listed in [Development](Development), then run:

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
npm install
npm run tauri dev
```

For a web development build, use `npm run dev`. For Android setup and build commands, see [Development](Development).

If the app or browser cannot open the DAC on Linux, see [Troubleshooting](Troubleshooting).
