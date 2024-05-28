Here is how to prepare sdcard for PMOS and make it boot and results some-what dual boot capable.
Note that not only PMOS can use this technique, Android boot on sdcard also use this technique. Assumed all output ramdisk.img are cpio+gzip format if not, repack into cpio+gz format.

1. Download pmos img from its homepage, select the rpi build (yes, rpi build instead of its cousin davaci or surya).
1. after unzip that, 2 partitions extracted as file. one is boot.img, another is root.img
1. unpack boot.img file, win10 and 7zip is nice tool to use. there are initramfs initramfs-extra, two files.
1. insert sdcard in pc, prepare with it, for example, 2 partitions. flash boot.img and root.img into sdcard.
1. prepare kernel with needed drivers builtin
1. prepare fw_ramdisk.img that only contain /lib/firmware/ and put all needed firmware into this directory.
1. if needed, prepare bootconfig.pmos and put all needed boot param into it
1. copy initramfs initramfs-extra and fw_ramdisk.img to /tmp 
1. do "cat initramfs  initramfs-extra fw_ramdisk.img >> ramdisk.img"
1. optionally inside kernel build dir, do bootconfig bootconfig.pmos /tmp/ramdisk.img
1. fastboot boot kernel...
>

    fastboot boot $kernel $ramdisk --dtb $dt --dtb-offset $dt_offset --base $loadBase --kernel-offset $kernel_offset --ramdisk-offset $ramdisk_offset --tags-offset $tag_offset --page-size 4096 --os-version $osVersion --os-patch-level $osPatchLevel --header-version $headerVersion --cmdline "$cmdline"

Here are some default value for androidboot img for miatoll device:
>
	cmdline='pmos_boot=/dev/block/mmcblk2p1 pmos_root=/dev/block/mmcblk2p2 root=/dev/ram0 PMOS_NOSPLASH PMOS_NO_OUTPUT_REDIRECT PMOS_CONTAINERIZED_ENABLE'
	kernel_offset='32768'
	ramdisk_offset='16777216'
	loadBase='0'
	tag_offset='256'
	dt_offset='32505856'
	osVersion='11.0.0'
	osPatchLevel='2020-06-00'
	headerVersion='2'

Here are 2 important boot cmdline for pmos to find its root, either put it in cmdline or bootconfig.pmos:
>
     pmos_boot=/dev/block/mmcblk2p1
     pmos_root=/dev/block/mmcblk2p2

Here are 1 important boot cmdline for Android to find its root, either put it in cmdline or bootconfig.aosp:
>
    androidboot.boot_device=soc@0/8804000.mmc
And the difference of aosp/pmos ramdisk is its initramfs + initramfs-extra vs ramdisk.lz4 file. Plz note that LOS20 boot/recovery img is having lz4 ramdisk. So better to unzip and cpio+gzip to re-make a new ramdisk 

Here are suggested files for fw_ramdisk.img both apply for pmos and aosp:

	./lib
	./lib/firmware
	./lib/firmware/qcom
	./lib/firmware/qcom/a650_sqe.fw
	./lib/firmware/qcom/sm7125
	./lib/firmware/qcom/sm7125/miatoll
	./lib/firmware/qcom/sm7125/miatoll/adspua.jsn
	./lib/firmware/qcom/sm7125/miatoll/adsps.jsn
	./lib/firmware/qcom/sm7125/miatoll/adspr.jsn
	./lib/firmware/qcom/sm7125/miatoll/a615_zap.mbn
	./lib/firmware/qcom/sm7125/miatoll/adsp.mbn
	./lib/firmware/qcom/a660_sqe.fw
	./lib/firmware/qcom/a650_gmu.bin
	./lib/firmware/qcom/a615_zap.mbn
	./lib/firmware/qcom/a660_gmu.bin
	./lib/firmware/qcom/a630_sqe.fw
	./lib/firmware/qcom/a630_gmu.bin
	./lib/firmware/novatek_ts_tianma_fw.bin

Here is how to pack ramdisk file, assumed ramdisk file are cpio with gzip format for best compatibility.
>
    cd fw_ramdisk/
    find ./ | cpio -o -Hnewc |gzip -9 > /tmp/fw_ramdisk.img