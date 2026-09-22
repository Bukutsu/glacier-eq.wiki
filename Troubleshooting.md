# Troubleshooting

## Linux HID permissions

The web app and desktop build need permission to open the DAC's raw HID device. The packaged desktop build includes `udev/69-glacier-eq.rules`. The desktop Settings page can also install the Linux USB permissions.

If you install the rules manually, create `/etc/udev/rules.d/69-glacier-dac.rules`:

```text
# Walkplay / EPZ devices
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="3302", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="262a", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0661", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0666", MODE="0666", TAG+="uaccess"

# Moondrop
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2fc6", MODE="0666", TAG+="uaccess"

# FiiO and other supported fixed-product devices
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="35d8", ATTRS{idProduct}=="011d", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2972", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="31b2", ATTRS{idProduct}=="0111", MODE="0666", TAG+="uaccess"

# Truthear KEYX
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0210", MODE="0666", TAG+="uaccess"
```

Reload the rules and reconnect the DAC:

```sh
sudo udevadm control --reload-rules
sudo udevadm trigger
```

For Chromium installed through Flatpak or Snap, also allow USB access in the sandbox settings.

## Check the connected device

On desktop, list supported USB HID devices with:

```sh
glacier-eq-cli hardware list
```

If you omit `--device` in a CLI hardware command, exactly one supported DAC must be connected. If more than one is connected, pass its path or `VID:PID` explicitly.

## Still stuck?

Open an [issue](https://github.com/Bukutsu/glacier-eq/issues) with the DAC model, OS, app version, web or desktop platform, USB ID if available, and the exact error message.
