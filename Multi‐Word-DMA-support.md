As of firmware release [v2026.10.30](https://github.com/ZuluIDE/ZuluIDE-firmware/releases/edit/v2026.10.30), ZuluIDE V2 (RP2350B-based) hardware now supports multi-word DMA/MWDMA2, in addition to Ultra DMA (ATA/33) and Programmed I/O modes 0-3.

The original ZuluIDE RP2040 does not support multi-word DMA, but does support Ultra DMA.

MWDMA support is enabled by default. To force-disable negotiation of MWDMA modes, set the following parameter in `zuluscsi.ini`:

`
[IDE]
max_mwdma = -1
`   

