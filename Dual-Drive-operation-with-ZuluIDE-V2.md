Dual device operation
---------------------
As of firmware release [v2026.04.01](https://github.com/ZuluIDE/ZuluIDE-firmware/releases/tag/v2026.04.01), ZuluIDE V2 supports dual drive funnctionality, where a single ZuluIDE V2 presents as both primary and secondary drive on the IDE bus. Currently the dual drive has to be a harddrive, while the main device can be any type, such as CD-ROM or ZIP drive. Any eject button actions and DIP switch configuration apply to the main device.

To configure a typical setup with a harddrive as primary and a CD-ROM as secondary device, do the following:

1. Create harddrive image and save it as `HD0.bin` (primary) or `HD1.bin` (secondary). You can also create a text file with a name `"Create_2048MB_HD0.txt"` and ZuluIDE V2 will create an empty image of that size when the firmware initializes.

2. Add CD-ROM image files as normal, for example `AnyFilename.iso`

**When operating in dual drive mode, the primary / secondary / cable selection DIP switch setting is ignored**