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
npm ci
rustup target add wasm32-unknown-unknown
npm run wasm:build

# Web development server
npm run dev

# Tauri desktop development
npm run tauri dev

# Production web build
npm run build

# Desktop frontend build
npm run build:desktop

# Formatting, frontend tests, types, and real WASM tests
npm run verify

# Rust formatting, clippy, and workspace tests
npm run verify:rust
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

Use the toolchain pinned in the
[release workflow](https://github.com/Bukutsu/glacier-eq/blob/main/.github/workflows/release.yml):
JDK 17, NDK `26.1.10909125`, and Android platform 36 at the time of this update.
Set `JAVA_HOME`, `ANDROID_HOME`, and `NDK_HOME`; `NDK_HOME` points to the
specific NDK directory. Build scripts prepare the generated Android project.

Test upgrades from a previous signed release without uninstalling. Record
emulator checks separately from physical phone/DAC USB tests; see the
[Android checklist](https://github.com/Bukutsu/glacier-eq/blob/main/CONTRIBUTING.md#android).

## Project layout

```text
glacier-core/       Rust EQ, AutoEQ, profile, and device logic
src/app/            Workspace composition
src/features/       Feature UI, hooks, stores, helpers, and tests
src/components/     Shared controls, layout, and feedback
src/lib/            Backend adapters and shared infrastructure
src/styles/         Ordered shared styles
src-tauri/          Tauri desktop and Android backend
tauri-plugin-hid/   Local HID plugin
scripts/            Build helpers
udev/               Linux USB permission rules
```

The project uses React and Vite for the frontend, Rust for shared EQ and device logic, and Tauri for desktop and Android packaging.

## Extending and releasing

Read [Frontend structure](https://github.com/Bukutsu/glacier-eq/blob/main/docs/frontend.md)
before adding UI and [Device workflows](https://github.com/Bukutsu/glacier-eq/blob/main/docs/device-workflows.md)
before changing transport or reset behavior. Native HID and WebHID share the
Rust session; protocol packets belong in the device-family modules.

Test dropped reports, mismatching readback, cancellation, and connection
replacement across awaits. A passing browser simulation does not verify
hardware, firmware persistence, or Windows reconnect behavior.

Releases are tag-driven. Match the version in `package.json`,
`src-tauri/Cargo.toml`, and `src-tauri/tauri.conf.json`, and add the matching
changelog section before publishing a `vX.Y.Z` tag. Run both verification
commands and both frontend builds. Build tooling can change the PKGBUILD
fallback version; review the working tree before committing.

The release workflow builds and attests every platform's assets, then creates
a draft release. Verify APK signing and upgrade from the previous signed
release without uninstalling; check saved profiles and settings. Publish the
draft only after those package checks pass. Tag pushes also deploy the web app.

## Credits

A huge thank-you to **AkariYui** for the continued JA11 and Dawn Pro testing,
and to everyone testing builds and reporting device behavior.

- [Tauri](https://v2.tauri.app/)
- [React](https://react.dev/)
- [hidapi](https://github.com/libusb/hidapi)
- [devicePEQ](https://github.com/jeromeof/devicePEQ)
- [AutoEQ-C](https://github.com/peqdb/autoeq-c)
- [Audiocular-Aura](https://github.com/mandy321/Audiocular-Aura), used as a reference for Moondrop and FiiO HID protocol behavior.
