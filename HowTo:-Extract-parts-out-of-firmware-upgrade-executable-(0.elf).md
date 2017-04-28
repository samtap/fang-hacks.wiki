In this howto i describe the steps needed to extract the various parts out of the 0.elf firmware update executable. I've based this howto on the 3.0.3.56 firmware file. When you execute the 0.elf firmware it will flash the firmware and give the following output:

    image table size:0x0000003c
    index:0
    reservations:0x12345678
    offset:0x00005e84
    size:0x00001000
    flash start address:0x00001000
    flash end address:0x00001fff


    index:20
    reservations:0x12345678
    offset:0x00006e84
    size:0x002e5c54
    flash start address:0x000c0000
    flash end address:0x003bffff

1. Extract the firmware file (upd_isa.camera.isc5.bin)
2. Take the 0.elf file
3. Use objcopy from the toolchain to extract the ".image.table" section:
/home/dev/SN986_1.50_037a_20151022_1049/snx_sdk/toolchain/crosstool-4.5.2/bin/arm-linux-objcopy -O binary --only-section=.image.table 0.elf 0elf.imagetable
4. Take the offset you want to extract (fi. kernel) 6e84 and add 0x17C0 to the offset (0x0006e84 + 0x017C)==0x0008644)
5. Convert this calculate offset and the size (0x0002e5c54) to decimal format
6. Use DD to extract the part from the section: dd iflag=skip_bytes,count_bytes skip=34372 count=3038292 if=0.elf of=0elfkernel.bin
7. Check with a hexeditor if on offset (0x24) the text "Linux" starts
8. You can flash the resulting file from Uboot with: fatupdate mmc 0x000C0000 0elfkernel.bin kernel verify
