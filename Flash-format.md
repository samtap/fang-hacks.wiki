The Xiaomi Xiaofang has 16megabyte of Flash memory. The contents of this memory will be retained during reset.
This memory is partitioned in the segments:
* 0x00000000 through 0x00000FFF   4kb hw-setting
* 0x00001000 through 0x00001FFF   4kb ???? (is written to by firmware update)
* 0x00003000 through 0x0007DFFF   8kb u-boot
* 0x0007E000 through 0x0007EFFF   1kb u-env
* 0x0007F000 through 0x0007FFFF   4kb flash-layout
* 0x00080000 through 0x000BFFFF 256kb factory
* 0x000C0000 through 0x003BFFFF   3Mb kernel (is written to by firmware update)
* 0x003C0000 through 0x00ABFFFF  10Mb rootfs-r (is written to by firmware update)
* 0x00ABFFFF through 0x00ABFFFF   0kb rootfs-app
* 0x00EC0000 through 0x00FBFFFF   1Mb rootfs-rw 
* 0x00FC0000 through 0x00FFFFFF  15Mb user
* 0x00FFFFFF through 0x00FFFFFF   0kb u-logo
* 0x00AC0000 through 0x00EBFFFF  14Mb rescue

