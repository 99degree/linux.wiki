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

## verify with camss test-pattern-generator
The method is provided by https://patches.linaro.org/project/linux-media/patch/20230814141007.3721197-10-bryan.odonoghue@linaro.org/

the result is put here https://github.com/99degree/linux/wiki/v4l2%E2%80%90util-dump

Done!