# Development

## System dependencies

Building the Tauri desktop app on Linux requires GTK 3, WebKitGTK, `pkg-config`, and related build tools.

**Debian / Ubuntu**

```sh
sudo apt update
sudo apt install -y build-essential curl wget file libssl-dev libgtk-3-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev pkg-config
```

**Arch Linux**

```sh
sudo pacman -S --needed base-devel curl wget file openssl gtk3 webkit2gtk-4.1 libappindicator-gtk3 librsvg pkg-config
```

**Fedora**

```sh
sudo dnf install @development-tools webkit2gtk4.1-devel openssl-devel curl wget file libappindicator-gtk3-devel librsvg2-devel gtk3-devel pkgconf-pkg-config
```

## Useful commands

```sh
npm run wasm:build       # build WASM module (glacier-core)
npm run dev              # frontend only
npm run tauri dev        # desktop app
npm run build            # TypeScript + Vite
cargo check              # Rust workspace
cargo test -p glacier-core
```

To run the optional local check before pushing:

```sh
git config core.hooksPath .githooks
```

## Android

```sh
npm run android:doctor
npm run android:init
npm run android:dev
npm run android:apk
```

Android builds require JDK 17–23 (Gradle 8.14 rejects newer JDKs), the Android SDK, and NDK r26 or newer. `tauri android init` auto-detects them from `ANDROID_HOME` and `NDK_HOME`; run `npm run android:doctor` to verify. If your system `java` is too new, point Gradle at a compatible JDK via `org.gradle.java.home` in `~/.gradle/gradle.properties`.

Release APK signing requires the release credentials configured in CI.

## Project layout

```text
glacier-core/       Rust EQ and device logic
src/                React frontend
src-tauri/          Tauri backend
tauri-plugin-hid/   Local HID plugin
scripts/            Helper scripts
```

## Roadmap

- [x] Real-time frequency response graph
- [x] AutoEQ matching
- [x] Desktop and Android builds
- [x] More DAC families beyond Walkplay/Savitech
- [ ] Interactive filter adjustment from the graph
- [ ] Full-screen Android filter adjustment
- [x] Command-line profile tools
- [ ] Multi-device support
- [ ] Localization

## Credits

- [Tauri](https://v2.tauri.app/)
- [React](https://react.dev/)
- [hidapi](https://github.com/libusb/hidapi)
- [devicePEQ](https://github.com/jeromeof/devicePEQ)
- [AutoEQ-C](https://github.com/peqdb/autoeq-c)
- [Audiocular-Aura](https://github.com/mandy321/Audiocular-Aura), used as a reference for Moondrop and FiiO HID protocol behavior
