# CLI reference

The CLI runs offline. It writes data to `stdout` and diagnostics to `stderr`, so output can be piped into another command.

Build it from the repository with:

```sh
cargo run -p glacier-core --bin glacier-eq-cli -- help
```

The examples below use `glacier-eq-cli` as if it is on `PATH`.

## Devices and profiles

List registered device profiles:

```sh
glacier-eq-cli devices
```

Print the Linux udev rules for every supported DAC. This is the same content as the repository's `udev/69-glacier-eq.rules`:

```sh
glacier-eq-cli udev-rules
```

Inspect and normalize an AutoEQ profile. Use `-` for standard input. Pass a `VID:PID` to normalize against a specific device profile.

```sh
glacier-eq-cli inspect profile.txt
cat profile.txt | glacier-eq-cli normalize - 3302:43e8
```

Stored profiles use the standard AutoEQ text format. Their default location follows the operating system's app data directory. Set `GLACIER_EQ_HOME` to choose another location.

```sh
glacier-eq-cli profile save Daily profile.txt --yes
glacier-eq-cli profile list
glacier-eq-cli profile show Daily
glacier-eq-cli profile delete Daily --yes
```

Generate a frequency response CSV. The default sample rate is 96 kHz.

```sh
glacier-eq-cli response profile.txt > response.csv
```

## AutoEQ

Give AutoEQ a measurement curve and a target curve. Both files contain frequency and dB values.

```sh
glacier-eq-cli autoeq measurement.csv target.csv \
  --bands 10 --steps 3000 --smooth ie --sample-rate 48000
```

Use `--smooth none`, `--smooth ie`, or `--smooth oe`. Add `--device VID:PID`
to fit the result to a supported device's limits. One-to-five-band fits search
filter layouts; six or more bands retain the previous fitting path. A small
filter count cannot follow every detail of a target.

## Hardware

Direct HID access is available on desktop systems. If `--device` is omitted, exactly one supported DAC must be connected.

```sh
# List connected supported DACs
glacier-eq-cli hardware list

# Read the current EQ
glacier-eq-cli hardware pull > current.txt

# Save to the DAC's persistent storage
glacier-eq-cli hardware push tuned.txt --device 3302:43e8 --yes

# Apply to RAM when the device supports it
glacier-eq-cli hardware apply tuned.txt --yes

# Apply one or more files to RAM in order
glacier-eq-cli hardware live a.txt b.txt --yes
```

Hardware writes require `--yes`. `push` writes persistent settings. `apply`
writes temporary RAM settings where supported. `live` does the same for several
files on one connection, with no backup read and no flash save. A push verifies readback.
For JA11, verification runs before the final Save because Save restarts the
device; no read follows that report.

Set `GLACIER_TRACE=1` to print timestamped HID TX/RX reports to stderr:

```sh
GLACIER_TRACE=1 glacier-eq-cli hardware pull --device 3302:43e6 \
  > current.txt 2> hid-trace.log
```

Timestamps are elapsed milliseconds from the first traced report. EQ output
stays on stdout. Unset the variable to disable tracing; a value of `0` still
enables it. Review logs before sharing them.

## Raw HID reports

Use `raw` for protocol testing. The report ID is separate from the payload. Data accepts space, comma, colon, or compact hexadecimal bytes. Use `--read-ms 0` when no response should be read.

```sh
glacier-eq-cli hardware raw \
  --device 3302:43e8 \
  --report-id 4b \
  --data 80 0c 00 \
  --read-ms 250 \
  --yes
```

`--count N` repeats the write. `--delay-ms N` pauses between repeats. Raw writes require `--yes`.

## DAC controls

These controls apply to supported Walkplay and Savitech devices:

```sh
glacier-eq-cli controls status
glacier-eq-cli controls filter FAST-LL --yes
glacier-eq-cli controls amp ab --yes   # or: h
glacier-eq-cli controls gain high --yes
glacier-eq-cli controls balance -3 --yes
glacier-eq-cli controls mic 0 --yes
glacier-eq-cli controls reset eq --yes
```

Valid filter modes are `FAST-LL`, `FAST-PC`, `Slow-LL`, `Slow-PC`, and
`NON-OS`. Amp modes are `h` (Class H) and `ab` (Class AB). Gain modes are `low` and `high`.
Balance and mic volume accept values from `-15` to `15`.

Use `controls reset controls --yes` for hardware controls or
`controls reset factory --yes` for EQ and hardware defaults. Reset controls
checks readback and verifies restoration if rollback is needed. A factory-reset
failure can leave partial changes. Keep listening levels low.

Original Dawn Pro sound controls use a separate command group and require
native HID access. The original model has no hardware EQ:

```sh
glacier-eq-cli dawn-pro status
glacier-eq-cli dawn-pro filter 0 --yes
glacier-eq-cli dawn-pro gain low --yes
glacier-eq-cli dawn-pro volume 20 --yes
glacier-eq-cli dawn-pro led 0 --yes
```

Filters use values `0..4`, volume uses steps `0..60`, and LED uses `0..2`.

All mutating commands need explicit `--yes` confirmation.
