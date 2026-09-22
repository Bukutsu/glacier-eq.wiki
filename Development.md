# Development

## System dependencies

The desktop build on Linux needs GTK 3, WebKitGTK, `pkg-config`, and the usual Rust and C build tools.

### Debian or Ubuntu

```sh
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev pkg-config
```

### Arch Linux

```sh
sudo pacman -S --needed base-devel curl wget file openssl gtk3 webkit2gtk-4.1 libappindicator-gtk3 librsvg pkg-config
```

### Fedora

```sh
sudo dnf install @development-tools webkit2gtk4.1-devel openssl-devel curl wget file libappindicator-gtk3-devel librsvg2-devel gtk3-devel pkgconf-pkg-config
```

## Setup and useful commands

```sh
git clone https://github.com/Bukutsu/glacier-eq.git
cd glacier-eq
npm install

# Web development server
npm run dev

# Tauri desktop development
npm run tauri dev

# Production web build
npm run build

# Desktop frontend build
npm run build:desktop

# Rust checks and tests
cargo check
cargo test -p glacier-core
```

The web build generates the WASM package before Vite runs. The desktop frontend does not bundle that WASM package because desktop hardware access uses the native backend.

To enable the optional local check before pushing:

```sh
git config core.hooksPath .githooks
```

## Android

Check the Android toolchain and initialize Tauri once:

```sh
npm run android:doctor
npm run android:init
```

Run or build the app with:

```sh
npm run android:dev
npm run android:apk
```

Android builds require JDK 17 through 23, the Android SDK, and NDK r26 or newer. `tauri android init` reads `ANDROID_HOME` and `NDK_HOME`. If the system JDK is too new, set a compatible JDK with `org.gradle.java.home` in `~/.gradle/gradle.properties`.

## Project layout

```text
glacier-core/       Rust EQ, AutoEQ, profile, and device logic
src/                React frontend
src-tauri/          Tauri desktop and Android backend
tauri-plugin-hid/   Local HID plugin
scripts/            Build helpers
udev/               Linux USB permission rules
```

The project uses React and Vite for the frontend, Rust for shared EQ and device logic, and Tauri for desktop and Android packaging.

## Credits

- [Tauri](https://v2.tauri.app/)
- [React](https://react.dev/)
- [hidapi](https://github.com/libusb/hidapi)
- [devicePEQ](https://github.com/jeromeof/devicePEQ)
- [AutoEQ-C](https://github.com/peqdb/autoeq-c)
- [Audiocular-Aura](https://github.com/mandy321/Audiocular-Aura), used as a reference for Moondrop and FiiO HID protocol behavior.
