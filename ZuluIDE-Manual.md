ZuluIDE
=================

ZuluIDE™ is a hardware interface between IDE bus and SD cards. Volumes are represented as image files stored on an SD card. 

ZuluIDE supports emulation of the following devices:
* Rigid hard drive (raw or VHD v1)
* ATAPI CD-ROM drive
* Zip Drive 100
* Generic ATAPI removable drive 

Getting Started/Basic Use
---------------
If a single ISO or bin/cue file pair is present on the root directory of your SD card, it will be automatically configured as a CD-ROM drive, with no ini  need for any configuration/ini file.

If multiple ISOs or BIN/CUE files are present on an SD card, they will be loaded in alphabetical order by default.

If a single raw image file starting with `HDDR` is present, with no other ISO or image files present in the root directory, the image file will automatically be configured as a rigid hard disk.

To get started using the ZuluIDE V2 exclusive Dual Drive operation, please refer to the [Dual Drive operation](#Dual-Drive-operation-with-ZuluIDE-V2) section of the manual.

For more complex use cases and a reference of all valid ini file parameters, see [zuluide.ini](https://raw.githubusercontent.com/ZuluIDE/ZuluIDE-firmware/refs/heads/main/zuluide.ini) 

Drive Types
-----------
There are two ways to specify drive type. If no prefix or `Device = [type]` is present in an (optional) ini file, ZuluIDE will default to CD-ROM device type.

1. Use an image filename prefix of:
    - `CDRM` - for an ATAPI CD-ROM drive
    - `HDDR` - for hard drive images
    - `ZIPD` - for a Zip Drive 100
    - `REMV` - for a generic removable file

2. In a [zuluide.ini](https://raw.githubusercontent.com/ZuluIDE/ZuluIDE-firmware/refs/heads/main/zuluide.ini) file under `[IDE]` set `Device = "[Type]"`
    - `CDROM` - ATAPI CD-ROM drive
    - `HDDR` - for hard drive images
    - `Zip100` - Iomega Zip Drive 100
    - `Removable` - Generic removable device


Supported Image file formats
-----------
- Currently `.iso` image files, as well as `.bin/.cue` files, are supported for the CD-ROM drive. The images are used alphabetically, by default. 
- For Zip drives and generic ATAPI removable drives, the extension is optional but also any extension is valid, except for `.iso`, `.bin/.cue`, and any extension on the [ignored list](#ignored-list). The images are used in alphabetic order.
- If a prefix to specify the drive is used, all other files that wish to be inserted and ejected into the drive must have the same prefix. The files are used alphabetically.
 - If ZuluIDE has defaulted to a CD-ROM drive, the first image that it finds on the SD card will be used as a CD. This filename is logged to zululog.txt

Any file on the [ignored list](#ignored-list) will not be used as a device image.

Creating empty/zero-byte image files via ZuluIDE
=================
The ZuluIDE firmware can also create empty image files for you. To use this functionality, simply create an empty text file, with the following naming convention. The text file does not need to contain any data/text in the file itself. Only the filename is parsed by the ZuluIDE firmware.

To create an empty, unformatted hard drive image file:
* `Create 128MB ZIPD <myImageName>.bin.txt` will cause the ZuluIDE firmware to create an empty image file of Zip drive type and populate it with zeroes.
To create an empty, unformatted Zip drive image file:
* `Create 128MB HDDR <myImageName>.bin.txt` will cause the ZuluIDE firmware to create an empty image file of Hard Drive type and populate it with zeroes.

Replace <myImageName> with any descriptive text string.

The ZuluIDE firmware can only create images for emulated rigid HDDs and ATAPI Zip drives, not ISOs or any other format.

Removable Media Selection
--------------
ZuluIDE V2 has a dedicated hardware eject button and pin header. Additionally, sending the eject command from within an operating system will cycle to the next image, in alphabetical order. 

An [OLED-enabled hardware UI PCB](https://github.com/ZuluIDE/ZuluIDE-firmware/wiki/Zulu-Control-Board) and associated 3D-printable 5.25" drive bay is [available as open source hardware](https://github.com/rabbitholecomputing/Zulu-Control-Board-I2C-OSHW). The board contains an i2c GPIO expander, and with footprints for mounting an 0.96" OLED of your choice, a pushbutton rotary encoder, as well as two buttons. These boards are available for purchase [directly from Rabbit Hole Computing for $8](https://shop.rabbitholecomputing.com/products/zulu-control-board-pcb-partially-assembled)

Wi-Fi based image selection is also available as an add-on Pico W or Pico 2W, [enabling you to perform media selection via a simple unencrypted web UI](https://github.com/ZuluIDE/ZuluIDE-HTTP-PicoW).

Dual Drive operation with ZuluIDE V2
-------------------------------------
As of firmware release [v2026.04.01](https://github.com/ZuluIDE/ZuluIDE-firmware/releases/tag/v2026.04.01), ZuluIDE V2 supports dual drive functionality, where a single ZuluIDE V2 presents as both primary and secondary drive on the IDE bus. Currently the dual drive has to be a harddrive, while the main device can be any type, such as CD-ROM or ZIP drive. Any eject button actions and DIP switch configuration apply to the main device.

To configure a typical setup with a harddrive as primary and a CD-ROM as secondary device, do the following:

1. Create harddrive image and save it as `HD0.bin` (primary) or `HD1.bin` (secondary). You can also create a text file with a name `"Create_2048MB_HD0.txt"` and ZuluIDE V2 will create an empty image of that size when the firmware initializes.

2. Add CD-ROM image files as normal, for example `AnyFilename.iso`

**When operating in dual drive mode, the primary / secondary / cable selection DIP switch setting is ignored**


USB Mass Storage
----------------
Non-simultaneous access to the contents of an inserted SD card can be enabled via the ```enable_usb_mass_storage``` ini file directive. 
See the [USB Mass Storage](https://github.com/ZuluIDE/ZuluIDE-firmware/wiki/USB-Mass-Storage-&-ZuluIDE) wiki page for further details and limitations.

Log files and error indications
-------------------------------
Log messages are stored in `zululog.txt`, which is cleared on every boot.
Normally only basic initialization information is stored, but switching the `DEBUG` DIP switch on will cause every IDE command to be logged, once the board is power cycled.

The activity LED will normally report disk access.

It also reports following status conditions:

- 1 fast blink on boot: Image file loaded successfully
- 3 fast blinks: No images found on SD card
- 5 fast blinks: SD card not detected
- Continuous morse pattern: firmware crashed, morse code indicates crash location

In crashes the firmware will also attempt to save information into `zuluerr.txt`.

Hotplugging
-----------
The firmware supports hot-plug removal and reinsertion of SD card. IDE/ATA-side hotplugging is not supported.
The status led will blink continuously when card is not present, then blink once when card is reinserted successfully.

Programming & bootloader
------------------------
For both ZuluIDE RP2040 and V2 boards, the USB programming uses `.uf2` format file that can be copied to the virtual USB drive that shows up in USB bootloader mode, which is enabled by holding down the BOOTLDR button when powering the board on. Under normal circumstances, you should simply copy the .bin file to the root of your SD card, then insert it in to your ZuluIDE and power it on.

- There is a custom SD-card bootloader that loads new firmware from SD card on boot.
- The firmware file name must not be changed or re-named when placing it on an SD card
- The update takes about three seconds, during which the LED will flash rapidly.
- When successful, the bootloader removes the update file and continues to main firmware.

DIP switches
------------
There are 3 DIP switches on board:

1. **CABLE SEL**: Enable cable selection of IDE drive id
2. **PRI/SEC**: When CABLE SEL is off, this DIP switch determines IDE drive id. Set to OFF for primary drive and ON for secondary.
3. **DEBUG**: Enable debug log messages

In addition to the DIP switches, there is a momentary-contact button,
labeled BOOTLDR. If the bootloader button is held down at power-on,
the board will not load its firmware, and will instead boot the in-ROM
bootloader, and will wait for a .uf2 file to be copied to it via USB.

In ZuluIDE V1 (RP2040) hardware revisions before PCB Rev 2023e there is a fourth DIP switch for BOOTLDR instead of a button.

Project structure
-----------------
- **src/ZuluIDE.cpp**: Main program, initialization.
- **src/ZuluIDE_log.cpp**: Simple logging functionality, uses memory buffering.
- **src/ZuluIDE_config.h**: Some compile-time options, usually no need to change.
- **src/ide_xxxx.cpp**: High-level implementation of IDE and ATAPI protocols.
- **lib/ZuluIDE_platform_RP2040**: Platform-specific code for RP2040. Includes low level IDE bus access code.
- **lib/minIni**: Ini config file access library

Building
--------
This codebase uses [PlatformIO](https://platformio.org/).
To build run the command:

    pio run

Debugging with picoprobe
------------------------
There are helper scripts in `utils` folder for debugging the code using [picoprobe](https://github.com/raspberrypi/picoprobe):

* `utils/picoprobe_log.py`: Read picoprobe serial port at 1 Mbps baudrate to show the log from ZuluIDE.
* `utils/upload_picoprobe.sh`: Upload firmware through SWD (requires openocd >= 0.12 installed on system)
* `utils/run_gdb_picoprobe.sh`: Start log reader, openocd and command line gdb for debugging.

In gdb, use `load` to upload the firmware and `run` to restart from beginning.

Theoretically you can also use the platformio `pio debug` command, but currently it doesn't seem to work with picoprobe.

Ignored file suffix list
------------
Any file or directory that begins with a non-alphanumeric character is ignored by the ZuluIDE firmware, as well as any file that starts with zulu.

The following common compression/container extensions are ignored if found by the ZuluIDe firmware:
 `.zip`, `.tar`, `.tgz`, `.gz`, `.bz2`, `.tbz2`, `.xz`, `.zst`, `.z`, `.zipx`, `.rar`, `.lzh`, `.lha`, `.lzo`, `.lz4`, `.arj`, `.dmg`, `.hqx`, `.cpt`, `.7z`, `.s7z`

The following document extensions are ignored:
`.txt`, `.rtf`, `.md`, `.nfo`, `.pdf`, `.doc`

Origins and License
-------------------

This firmware is original work developed by Rabbit Hole Computing™.
It is closely related to [ZuluSCSI](https://github.com/ZuluSCSI/ZuluSCSI-firmware), but starts from fresh beginnings.

The RP2040 firmware code is licensed under the GPL version 3 or any later version.

The ZuluIDE V1 (RP2040) platform utilizes a separate ICE5LP2K FPGA for IDE bus communication.
Bitstream for the FPGA is provided in binary format and is licensed for free use and distribution on hardware produced by Rabbit Hole Computing™.
Communication between the FPGA and the CPU uses QSPI interface documented in [rp2040_fpga.h](lib/ZuluIDE_platform_RP2040/rp2040_fpga.h).
