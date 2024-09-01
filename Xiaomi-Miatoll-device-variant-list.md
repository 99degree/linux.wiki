Detail of miatoll variant is well described at [PostmarketOS](https://wiki.postmarketos.org/wiki/Xiaomi_POCO_M2_Pro_/_Redmi_Note_9S_/_Redmi_Note_9_Pro_/_Redmi_Note_9_Pro_Max_/_Redmi_Note_10_Lite_(xiaomi-miatoll))
website. Here are device tree extract of various variants.

### Gram
	qcom,msm-id = <443 0x0>;
	qcom,board-id = <0x60022 1>;
### Joyeuse
	qcom,msm-id = <443 0x0>;
	qcom,board-id = <0x50022 1>;
### Curtana
	qcom,msm-id = <443 0x0>;
	qcom,board-id = <0x20022 1>;
### Excalibur
	qcom,msm-id = <443 0x0>;
	qcom,board-id = <0x40022 1>;

So if using joyeuse dts for gram, above dts property need to change accordingly.

Just in-case people are not familar with booting mainline linux, here is the tips for it.
> fastboot erase dtbo