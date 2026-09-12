# Troubleshooting

## Linux: browser says `NotAllowedError: Failed to open the device`

Chromium and the desktop build need udev access to raw USB HID devices on Linux. The packaged `udev/69-glacier-eq.rules` handles the desktop build.

For browser use (or manual installs), add a rule:

1. Create a udev rule file:

   ```sh
   sudo nano /etc/udev/rules.d/69-glacier-dac.rules
   ```

2. Add these rules for compatible DACs:

   ```text
   # Walkplay / FiiO / Moondrop / EPZ DACs
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="3302", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="262a", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2fc6", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2972", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0661", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0666", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="35d8", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="31b2", MODE="0666", TAG+="uaccess"
   KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0d8c", MODE="0666", TAG+="uaccess"
   ```

3. Reload the rules, then replug the device:

   ```sh
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

Chromium Flatpak and Snap installations may also need USB access enabled in the sandbox permissions manager, such as Flatseal.

## Still stuck?

Open an issue at [Bukutsu/glacier-eq/issues](https://github.com/Bukutsu/glacier-eq/issues) with your DAC model, OS, app version (web/desktop), and the exact error message.
