Generally speaking this porting is very limited and soc/board dependent.

A very detail how-to is written by Yassine Oudjana, https://emainline.gitlab.io/2022/08/24/camera.html

The devlopment flow is as below:
1. get camss sybsys on and dump test pattern from csid. Usually a similar soc is available inside camss.c so copy and paste then modify is a key.
1. Get camcc and CCI up and running, for cmos sensor communication. And this is independent to camss so either doing this or camss first is free to choose.
1. Enable debug info in vendor kernel, best is to switch on debug options like 
    1. /dev/mem for debugcc direct camcc access and dump clk rate/enablement
    1. debugfs for debug_mdl boot param debug change on the fly
    1. Add pr_info in cam_sensor_module/cam_cci, dump all req that written to CCI, for cmos init reg val. Note[[a]](https://github.com/99degree/linux/wiki/Porting-cmos-sensor-to-mainline-next#custom-kernel-bootloop)
1. Find relevant cmos driver on other soc especially good source from MTK SOCs.
    1. Find/Search from github.com repo for example, search model name s5k5e9/ov16a1q/ov16a1x/gc8034 or its cmos_id like 559b
1. Determine topoligy of component connection about cmos_sensor and csiphy (c-phy newer, d-phy only atm for camss)
    1. Lane number, and lane assigment (some case might use abnormal lane assigment instead of incremental e.g. [0 1] and [0 1 2], [0, 1 2 3])
1. Lane clk determination, according to various source, it is 240000000 as usual both in MTK and qcom soc, and 36000000 is also found a case.
1. Usual case there are cmos product family, so found a similar driver from mainline/mail-list is a good start. Quite funny example, s5k5e9 cmos have very similar reg pattern (almost identical) with imx214. So lets use it as code base. 

It is hightly believe that cmos init reg write also depend on d-phy lane number. So lets make use of those value like dummy.

On some platform using libcamera, there are some important v4l control to present. Implement a dummy control to pass the libcamera check is a good choice too.

The debug information of sensor config is at below, it is a s5k5e9 cmos connected to sm7125 soc, aka miatoll phone.
https://github.com/99degree/linux/wiki/developing-qcom-camss#get-more-info-from-los-kernel

and the debug procedure is at:
https://github.com/99degree/linux/wiki/developing-qcom-camss#debugging-with-vendor-kernel

## Custom kernel bootloop
[a] There is a difficulty due to custom local build kernel vs LOS compiled kernel/OS with fs AVB, it fastboot with local kernel, Android eventually reboot. To get around this, need to build the kernel with nothing changed, replace it to the content of LOS boot.img kernel, repack it and most importantly AVB sign it. It is easier to do with https://github.com/cfig/Android_boot_image_editor, ./gradlew unpack and replace kernel, fastboot boot test, flash to boot partition, factory reset data partition. Test normal boot. 

Then apply the pr_info debug log into kernel source and recompile as new one. Regenerate test image as above and do test with "fastboot boot". That should be fine.