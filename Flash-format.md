The Xiaomi Xiaofang has 16megabyte of Flash memory. The contents of this memory will be retained during reset.
This memory is partitioned in the following segments:
* 0x00000000 through 0x00000FFF    4kb hw-setting
* 0x00001000 through 0x00001FFF    4kb ???? (is written to by firmware update)
* 0x00002000 through 0x00002FFF    4kb ????
* 0x00003000 through 0x0007DFFF  492kb u-boot
* 0x0007E000 through 0x0007EFFF    4kb u-env
* 0x0007F000 through 0x0007FFFF    4kb flash-layout
* 0x00080000 through 0x000BFFFF  256kb factory
* 0x000C0000 through 0x003BFFFF  3072kb kernel (is written to by firmware update)
* 0x003C0000 through 0x00ABFFFF  7168kb rootfs-r (is written to by firmware update)
* 0x00AC0000 through 0x00EBFFFF  4096kb rescue
* 0x00EC0000 through 0x00FBFFFF  1024kb rootfs-rw 
* 0x00FC0000 through 0x00FFFFFF   256kb user
