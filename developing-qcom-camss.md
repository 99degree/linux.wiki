# prepare v4l-utils

Since v4l-utils 1.26 and above switched to meson build and cross-compile static build depends on 
aarch64-linux-gnu-pkg-config and is not found in Ubuntu 22.04 but 20.04 only so there is no idea how to achieve this. 

Below is a workaround to have v4l-utils 1.24 arm64 static build as below:
>LDFLAGS="--static -static" ./configure --disable-shared --enable-static

Together with a los20 recovery image, put media-ctl v4l2-ctl into ramdisk is possible.

## develop patch for camss for specific soc platform
generally speaking camss depends on isp version, aka, 8x19 is of early generation, 89x4, 660, 8998 845 are generation 17x and 8250 is generation 47x. So for example sm7125 is similar to sdm845 and easily port from it.

## csiphy version
sm7125 is v1.2.2, the init reg can get from  location:
> drivers/media/platform/msm/camera/cam_sensor_module/cam_csiphy/include/cam_csiphy_1_2_2_hwreg.h

## check v4l dumps


## clk of camss
refer to https://github.com/99degree/linux/wiki/dump-clk-value-by-debugcc to get running clk rates.
refer to  drivers/clk/qcom/camcc-atoll.c to get all needed clk speeds

Put all needed clk rates into camss.c struct copied from sdm845.

## verify with v4l2-util
https://github.com/99degree/linux/wiki/v4l2%E2%80%90util-dump

## camss test-pattern-generator
The method is provided by https://patches.linaro.org/project/linux-media/patch/20230814141007.3721197-10-bryan.odonoghue@linaro.org/

the result is put here https://github.com/99degree/linux/wiki/v4l2%E2%80%90util-dump

## setup link
>
	media-ctl --reset
	media-ctl -V '"msm_csid0":0[fmt:SRGGB10/2592x1940 field:none]'
	media-ctl -V '"msm_vfe0_rdi0":0[fmt:SRGGB10/2592x1940 field:none]'
	media-ctl -l '"msm_csid0":1->"msm_vfe0_rdi0":0[1]'
	v4l2-ctl -d /dev/v4l-subdev4 -c test_pattern=0
	v4l2-ctl -d /dev/v4l-subdev5 -c test_pattern=0
	v4l2-ctl -d /dev/v4l-subdev6 -c test_pattern=0
	media-ctl -V '"s5k5e9 13-002d":0[fmt:SRGGB10/2592x1940 field:none]'
	media-ctl -V '"msm_csiphy2":0[fmt:SRGGB10P/2592x1940 field:none]'
	media-ctl -l '"msm_csiphy2":1->"msm_csid0":0[1]'
	yavta -B capture-mplane --capture=3 -n 3 -f SRGGB10P -s 2592x1940 /dev/video0 -F

## Debugging with vendor kernel
Generally soc vendor kernel is keep changing for each release. in kernel 4.14 based soc, the camss is lived inside drivers/media/platform/msm/camera and kernel 4.19 onward, this is split into independent module outside kernel.

With is writing, is concentrated on v4.14 case. There are many debug way, cases like compile custom kernel and bring
up with solo camera, disable all other by devicetree, etc. Something happened to do "#define pr_debug pr_info" in codes.
One easy way to get some available dbg msg is as below.

### kernel boot parameter of vendor camss module.
debug_mdl from /sys/modules/cam_debug_util/parameters/debug_mdl
> To log all modules, do "echo 0xffffffff > debug_mdl "
> To log particular module, change 0xffffffff to those values found in cam_debug_util.h

csiphy_dump from /sys/module/cam_csiphy_core/parameters/csiphy_dump
> To dump registers of device open, do "echo 1 > csiphy_dump"

more to come