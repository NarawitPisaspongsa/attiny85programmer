avrdude
=======

avrdude with a Linux SPI programmer type

Kevin Cuzner Jun 2013
kevin@kevincuzner.com

Using baud-rate to control SPI frequency

Rui Azevedo (neu-rah) Jun 2013
ruihfazevedo[arroba]gmail.com

BeagleBone Black / Linux SPI connection
---------------------------------------

The `linuxspi` programmer uses a BeagleBone `/dev/spidev1.x` device and a
Linux GPIO line for AVR reset.  BeagleBone Black images commonly expose SPI1
as `/dev/spidev1.0` and `/dev/spidev1.1`; the exact nodes depend on the enabled
device-tree overlay.  A typical ATTiny85 DIP-8 connection is:

| BeagleBone Black signal | ATTiny85 signal | ATTiny85 DIP pin |
|-------------------------|-----------------|------------------|
| 3.3 V                   | VCC             | 8                |
| GND                     | GND             | 4                |
| SPI1 MOSI               | MOSI / PB0      | 5                |
| SPI1 MISO               | MISO / PB1      | 6                |
| SPI1 SCLK               | SCK / PB2       | 7                |
| GPIO reset output       | RESET / PB5     | 1                |

Use the BeagleBone 3.3 V logic level and a suitable SPI reset circuit/level
shifter if the target is powered at 5 V.  Never connect a BeagleBone 5 V
logic voltage directly to its GPIO or SPI pins.  A 100 nF to 1 uF capacitor
between the target VCC and GND pins, close to the ATTiny85, is recommended.

The sample programmer configuration currently uses GPIO line offset 25 as a
starting value.  This is Raspberry-Pi-oriented configuration legacy and must
be changed to the BeagleBone GPIO line that actually drives ATTiny85 RESET.
For example:

```sh
./avrdude -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p attiny85 -b 100000 \
  -U flash:w:firmware.hex:i
```

After installing, the same command can normally use `/usr/local/etc/avrdude.conf`:

```sh
avrdude -c linuxspi -P /dev/spidev1.0 -p attiny85 -b 100000 -U flash:r:firmware.hex:i
```

Use `/dev/spidev1.1` instead if the board overlay routes the device to the
second SPI1 chip-select line.  Add the reset GPIO definition to `avrdude.conf`
with `reset = <gpio-number>` if a different board pin is connected.  The GPIO
implementation first tries libgpiod on `/dev/gpiochip0` and falls back to sysfs
when libgpiod is not available.  Verify the selected `/dev/spidev1.x` node and
`/dev/gpiochip0` exist and that the user running AVRDude has permission to
access them.

Troubleshooting initialization
------------------------------

Run with at least three verbosity levels to distinguish the stages:

```sh
avrdude -vvv -C avrdude.conf -c linuxspi -P /dev/spidev1.0 -p attiny85 \
  -b 100000 -n
```

- `Unable to open SPI port` means the selected `/dev/spidev1.x` node, overlay,
  or permissions are wrong.
- `Using libgpiod` followed by `RESET asserted` means GPIO initialization and
  reset timing started successfully.
- `SPI tx/rx` lines show the programming-enable transaction.  For a nonempty
  programming-enable exchange, compare the returned bytes with the ATTiny85
  configuration; all `0x00` or all `0xFF` bytes usually indicate wiring, reset,
  clock speed, chip power, or target-state problems.
- `AVR device not responding` after valid SPI I/O means RESET, MOSI, MISO,
  SCK, ground, or target VCC should be checked first.

Narawit Pisaspongsa authorized these changes.
