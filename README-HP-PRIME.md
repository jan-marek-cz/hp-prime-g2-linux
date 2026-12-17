# Linux for HP Prime G2 (hardware rev D)

Linux 4.14 (NXP imx_4.14.98_2.0.0_ga) with HP Prime G2 support by
Wenting Zhang (zephray). His original branch disappeared from
github.com/zephray/linux; this is a restore from Software Heritage
(commit 371433a62906e13328dd50818e5206cec6b33ce3, snapshot 2022-03-13).

Prime-specific files:
- arch/arm/boot/dts/imx6ull-14x14-prime.dts (+ -nobbt variant)
- drivers/video/backlight/ili9322.c (LCD panel)
- drivers/video/fbdev/mxsfb.c (serial RGB mode)
- arch/arm/configs/hp_prime_defconfig

Original article: https://www.zephray.me/post/hp_prime_g2_linux/
Bootloader: https://github.com/zephray/uboot (branch imx_v2018.03_4.14.98_2.0.0_ga)
Build system and flash tools: https://github.com/zephray/prinux

License: GPL-2.0, see COPYING.
