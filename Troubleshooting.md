# Troubleshooting

## Linux HID permissions

The web app and desktop build need permission to open the DAC's raw HID device. The packaged desktop build includes `udev/69-glacier-eq.rules`. The desktop Settings page can also install the Linux USB permissions.

Use the [maintained rules file](https://github.com/Bukutsu/glacier-eq/blob/main/udev/69-glacier-eq.rules)
rather than copying a separate list from the wiki. From a reviewed repository
checkout, install it and reload the rules:

```sh
sudo install -m 0644 udev/69-glacier-eq.rules /etc/udev/rules.d/69-glacier-eq.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and reconnect the DAC afterward. If you installed an older manually
copied Glacier rules file, inspect it for overlapping rules; adding the new
file does not remove permissions granted by an older one.

For Chromium installed through Flatpak or Snap, also allow USB access in the sandbox settings.

## Check the connected device

On desktop, list supported USB HID devices with:

```sh
glacier-eq-cli hardware list
```

If you omit `--device` in a CLI hardware command, exactly one supported DAC must be connected. If more than one is connected, pass its path or `VID:PID` explicitly.

## JA11 saves and reconnects

A JA11 save can restart the DAC. The app waits before reopening the connection,
including when the operating system reuses the same USB path. Background JA11
read recovery is quiet and bounded. Reconnect never replays the write.

If the DAC still stops responding, collect Diagnostics before refreshing or
unplugging it. Include the exact model, USB ID, firmware if known, and whether
the failure followed a read, write, reset, or reconnect. JA11 firmware on a JM12
does not establish the same behavior on every original or stock device.

## Reset and readback errors

A transport accepting a write does not prove the DAC accepted the report.
Current source checks control-reset readback before reporting success and
verifies rollback before claiming the previous settings were restored.
After a reset error, read EQ and controls again; a factory-reset failure can
leave partial changes.

On TP35 Pro, microphone readback can differ by 1 dB for some values. The
official app writes the same bytes; the discrepancy remains unresolved.

## Unfinished EQ

An unchanged read from the DAC should not produce an unfinished draft in
current source. Actual editor changes are kept for recovery. Restoring a
draft changes the offline editor only; it does not connect or write to a DAC.
If recovery keeps appearing, include whether you edited the EQ after reading
it and the exact app version.

## HID traces

The Diagnostics view retains HID events for troubleshooting. In the CLI,
capture a read with `GLACIER_TRACE=1`; see [CLI reference](CLI). Review logs
before sharing them.

## Still stuck?

Open an [issue](https://github.com/Bukutsu/glacier-eq/issues) with the DAC model, OS, app version, web or desktop platform, USB ID if available, and the exact error message.
