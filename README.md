# banana-bpi-f3-openwrt *
Openwrt 24.10 build for Banana BPI F3 Risc-v board

The build file (.img) is inside the 7z. Extract the file.
Flash the .img file to an sd card: (verify where the SD Card is mounted first by running fdisk -l as root)

```sudo dd if=openwrt-spacemit-k1-sbc-debX-ext4-pack-sdcard.img of=<SD Card mount point> bs=4M status=progress conv=fsync```

Insert the sdcard in Banana Pi and boot.

The openwrt image contains mwan3 and wireguard modules as well as a few extra ones. Installing new modules and updating is not possible without recompiling the image.

**Advanced:** The .img file can be flashed directly on the flash memory of the board (if it has one) once you have openwrt running from the sdcard. Since everything is in memory you can run the following command on you computer where the image is (not on the Banana Pi):

```cat openwrt-spacemit-k1-sbc-debX-squashfs-pack-sdcard.img | ssh root@192.168.0.1 "dd of=/dev/mmcblk2 bs=1M conv=fsync"```

where /dev/mmcblk2 is the in built flash memory mount point, update it by running fdisk -l as root on banana pi

### * It is an expermental build so there may be some unexpected crashes or behaviour ###