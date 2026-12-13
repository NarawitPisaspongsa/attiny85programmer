# AVR programming command guide

This guide is for the ATTiny85 (`-p t85`) and LinuxSPI connections.  It
covers Raspberry Pi 4, Raspberry Pi 5, BeagleBone Black, flash/EEPROM read and
write operations, chip erase, and auto-erase behavior.

## Important distinction

AVRDude has separate operations:

- `-e`: perform an explicit chip erase.
- `-U memtype:r|w|v:file[:format]`: read, write, or verify a memory region.
- `-D`: disable AVRDude's automatic erase before a flash write.
- `-n`: perform initialization/signature checks but do not write or erase.

ATTiny85 memory names used by this configuration are:

- `flash`: 8192 bytes of program memory.
- `eeprom`: 512 bytes of EEPROM.
- `lfuse`, `hfuse`, `efuse`, `lock`, and `signature`.

Common file formats are `i` for Intel HEX and `r` for raw/binary data.

Before any operation, verify:

```sh
ls -l /dev/spidev*
ls -l /dev/gpiochip*
```

Run high-verbosity diagnostics while troubleshooting:

```sh
avrdude -vvv -c linuxspi -P <spi-device> -p t85 -b 100000 -n
```

If the selected port cannot be opened, it is a board/overlay/permission problem,
not an AVR memory operation problem.

## Shared wiring

ATTiny85 DIP-8 pinout:

| Function | ATTiny85 pin |
|----------|--------------|
| VCC      | 8 |
| GND      | 4 |
| MOSI/PB0 | 5 |
| MISO/PB1 | 6 |
| SCK/PB2  | 7 |
| RESET/PB5| 1 |

Use 3.3 V for all Raspberry Pi and BeagleBone LinuxSPI pins.  Add an ATTiny85
VCC decoupling capacitor, for example 100 nF to 1 uF, close to pins 8 and 4.
Do not connect a 5 V signal directly to the Linux GPIO/SPI header.

A 100 kHz clock is conservative for an ATTiny85 running at 1 MHz.  Use `-b` to
override the clock; it controls the SPI transfer speed, not a serial baud rate
for LinuxSPI.

## Raspberry Pi 4

Raspberry Pi OS commonly provides SPI on `/dev/spidev0.0` after SPI is enabled.
Enable SPI with `raspi-config` or the active `/boot/firmware/config.txt` overlay,
then verify:

```sh
sudo raspi-config
ls -l /dev/spidev0.0
```

Typical wiring:

- Pi MOSI GPIO10 -> ATTiny85 PB0, pin 5.
- Pi MISO GPIO9 -> ATTiny85 PB1, pin 6.
- Pi SCLK GPIO11 -> ATTiny85 PB2, pin 7.
- Pi GPIO24 -> ATTiny85 RESET, pin 1 (if configured with `reset = 24`).

Read only, with no writes:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:r:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:r:attiny85-eeprom.hex:i
```

Read as Intel HEX, raw binary, or another supported format:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:r:attiny85-flash.bin:r

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:r:attiny85-eeprom.bin:r
```

Write flash and EEPROM:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:w:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:w:attiny85-eeprom.hex:i
```

Verify existing contents without writing:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:v:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:v:attiny85-eeprom.hex:i
```

Erase and write in one invocation:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:w:attiny85-flash.hex:i
```

With no `-D`, AVRDude performs its configured automatic erase before writing
flash.  With `-D`, automatic erase is skipped:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -D -U flash:w:attiny85-flash.hex:i
```

Use `-D` only when the target is already erased or the programmer logic is
expected to erase each page itself.  It does not mean “erase EEPROM.”

Explicit chip erase:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -e
```

## Raspberry Pi 5

A Raspberry Pi 5 commonly has `/dev/spidev0.0` or `/dev/spidev10.0` depending
on the active overlay and SPI controller.  Do not assume the device number.
Verify it first:

```sh
ls -l /dev/spidev*
cat /proc/device-tree/aliases/spi0 2>/dev/null
cat /proc/device-tree/aliases/spi10 2>/dev/null
```

Replace `<device>` in the commands below with the actual node discovered by
`ls -l /dev/spidev*`.

Read/write/verify/erase examples:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:r:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:r:attiny85-eeprom.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:w:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U eeprom:w:attiny85-eeprom.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -U flash:v:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev0.0 -p t85 \
  -b 100000 -e
```

If the kernel exposes `/dev/spidev10.0`, change `-P /dev/spidev0.0` to
`-P /dev/spidev10.0`.  The GPIO reset line is also board- and overlay-specific;
the LinuxSPI configuration must use its `/dev/gpiochipN` line offset correctly.

## BeagleBone Black

BeagleBone Black commonly exposes SPI1 as `/dev/spidev1.0` and, on a different
chip-select overlay, `/dev/spidev1.1`:

```sh
ls -l /dev/spidev1.*
```

Confirm which SPI1 pin group the active device tree configures.  The exact
header pin assignments are not universal across overlays.

Read flash and EEPROM:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U flash:r:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U eeprom:r:attiny85-eeprom.hex:i
```

Write flash and EEPROM:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U flash:w:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U eeprom:w:attiny85-eeprom.hex:i
```

Verify and erase:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U flash:v:attiny85-flash.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -U eeprom:v:attiny85-eeprom.hex:i

sudo avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p t85 \
  -b 100000 -e
```

Use `/dev/spidev1.1` instead only when the active overlay installs that
chip-select node and the target shares that SPI1 connection.

The BeagleBone programmer reset setting must match the actual GPIO line offset:

```text
programmer
  id = "linuxspi";
  desc = "Use Linux SPI device in /dev/spidev*";
  type = "linuxspi";
  reset = <gpio-line-offset>;
  baudrate = 100000;
;
```

Do not copy GPIO24 from the Raspberry Pi example as a BeagleBone value.  The
current Raspberry-Pi-style `reset = 25` is only a placeholder unless GPIO25's
line offset and physical header connection are intentionally used.

## Fuse and lock operations

Read fuses:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U lfuse:r:lfuse.txt:h

sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U hfuse:r:hfuse.txt:h

sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U efuse:r:efuse.txt:h

sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U lock:r:lock.txt:h
```

Write a fuse only after determining the exact value and clock/frequency impact:

```sh
sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U lfuse:w:0x62:m
```

The `lfuse` example is illustrative and not a recommendation for every target.
Incorrect fuse writes can disable ISP or change the clock source.  A backup of
all fuse values should be made before modifying them.

## Erasing behavior in this fork

There are three erase-related concepts:

1. `-e` explicitly invokes `avr_flash_erase()`.
2. A normal flash write may invoke automatic erase unless `-D` is specified.
3. EEPROM is a separate memory region and is not overwritten by ordinary
   flash-only read/write operations.

The current `origin/gpio-modernization` implementation falls back to the
programmer's chip erase when a generic page erase is unavailable.  Therefore,
when using LinuxSPI, a caller should not assume `-e` has a separate flash-only
implementation until the final erase implementation is explicitly tested.

The `origin/auto_flash_erase` branch is a separate implementation that erases
flash pages by loading `0xFF` into LinuxSPI pages.  The
`origin/auto_flash_erase2` branch instead takes an EEPROM backup, performs chip
erase, and restores EEPROM.  Those branches have not been substituted for the
base branch in the LinuxSPI/GPIO implementation.  Test each branch independently
before relying on EEPROM preservation.

A safe EEPROM preservation workflow is:

```sh
# 1. Back up EEPROM
sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U eeprom:r:eeprom-backup.hex:i

# 2. Erase/write as required
sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -e -U flash:w:attiny85-flash.hex:i

# 3. Restore EEPROM
sudo avrdude -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -U eeprom:w:eeprom-backup.hex:i
```

EEPROM has no separate `-e` erase region in the normal ATTiny85 command surface.
To produce erased EEPROM values, write a valid Intel HEX or binary image in which
every EEPROM byte is `0xFF`, after confirming the target and write options with
a no-write/read pass.  In AVRDude, `-e` means chip erase and must not be assumed
to erase only EEPROM or only flash.

## MPLAB Snap and USB programmers

This source tree is AVRDude 6.1-era code and does not contain an `snap_isp` or
MPLAB Snap programmer entry.  Its built-in relevant programmer types include
`linuxspi`, `usbasp`, `usbtiny`, and JTAGICE3 ISP entries.  Do not use
`-c snap_isp` with this specific build unless the source/configuration has been
explicitly updated to provide that programmer implementation.

Check the programmers built into this executable:

```sh
./avrdude -C avrdude.conf -c ?
```

With a compatible USBasp or USBtiny programmer, the ATTiny85 commands are
changed only at the programmer interface:

```sh
sudo avrdude -C avrdude.conf -c usbasp -p t85 -U flash:r:flash.hex:i
sudo avrdude -C avrdude.conf -c usbasp -p t85 -U eeprom:r:eeprom.hex:i
sudo avrdude -C avrdude.conf -c usbasp -p t85 -U flash:w:flash.hex:i
sudo avrdude -C avrdude.conf -c usbasp -p t85 -e
```

For JTAGICE3 ISP rather than a Linux board:

```sh
sudo avrdude -C avrdude.conf -c jtag3isp -P usb -p t85 -U flash:r:flash.hex:i
```

For MPLAB Snap, use a current AVRDude release or downstream package that
explicitly advertises Snap support.  The command is version- and programmer-ID-dependent
and should be checked with that release's `avrdude -c ?` output before use.

## Diagnostic checklist

1. Confirm the SPI node and overlay.
2. Confirm 3.3 V and ground reach the ATTiny85.
3. Confirm MOSI/MISO/SCK are not swapped.
4. Confirm the reset line is the correct GPIO line and active-low direction.
5. Confirm RESET is held low until programming enable, for at least 20 ms.
6. Start at 100 kHz with `-b 100000`.
7. Avoid enabling the debugWIRE fuse during the same programming session.
8. Use `-n` first to test initialization/signature detection.
9. If initialization succeeds, perform a flash/EEPROM read before writing.

Example no-write diagnostic:

```sh
sudo avrdude -vvvv -C avrdude.conf -c linuxspi -P <spi-device> -p t85 \
  -b 100000 -n
```

Narawit Pisaspongsa authorized these changes.
