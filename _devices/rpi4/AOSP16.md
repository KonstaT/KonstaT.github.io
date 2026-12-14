---
title: AOSP (Android 16)
subtitle: for Raspberry Pi 4
date: 2026-04-28
tags: [rpi4, AOSP]
screenshot: /img/rpi4/AOSP16/Screenshot_20251124-103744.png
---

Here's my build of AOSP (Android 16) for Raspberry Pi 4 Model B, Pi 400, and Compute Module 4. It's for **advanced users** only. Pi 4 model with at least 2GB of RAM is required to run this build.

<span style="color:#FF0000;">Important!</span> Raspberry Pi hardware specific implementation in this build is based on source code released on my [Raspberry Vanilla](https://github.com/raspberry-vanilla) project but this build offers various additional features and enhancements. This image includes parts that are licensed under non-commercial license ([Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](http://creativecommons.org/licenses/by-nc-sa/4.0/)). You may use this build freely in personal/educational/etc use. Commercial use is not allowed with this build! You can contact me by email to discuss creating customized Android builds for commercial purposes.

![screenshot]({{ site.url }}{{ page.screenshot }})

<span style="color:#FF0000;">Do not mirror my builds!</span> Please post a link to this page instead.

<span style="color:#FF0000;">Note!</span> This release is discontinued from development. Please use more recent Android releases instead.

[**AOSP16-20260428-KonstaKANG-rpi4.zip**](https://app.filen.io/#/d/e2050aa5-6829-43f6-b3ef-eb29f8c3cc81%233162574a533143653556324b325039564630314149735755396467586335566a)  
sha256:936882f768e25de2d1ff925e71c942682c42d2dfe2c4f33bfd307eff95979576

<span style="color:#FF0000;">Note!</span> It's not possible to OTA update from builds older than 20251124. Clean installation is required!

[**AOSP16-20260428-KonstaKANG-rpi4-ota.zip**](https://app.filen.io/#/d/ba390352-bd96-4f29-8c2e-9238ac9a416a%235670576430444c654f49362d41783545474a6f4948436a455a47506571544853) (TWRP flashable OTA package)  
sha256:d2413632ee396eaa509ef4daa15bc8535e4554616e95db2f8abef01e7ca3ecd4

[**AOSP16-20260428-KonstaKANG-rpi4-6.12-kernel.zip**](https://app.filen.io/#/d/ee917d71-20ab-4870-9303-fe91da5b220c%234c43473448783246574a37374861344b2d2d6f75556a64342d47464d65786750) (optional add-on)  
sha256:61e2ead2c061c0f4075ce4c1dfe2863eedde3d72ce472a5bf31441d27d137698

**Working:**

- Audio (HDMI, 3.5mm jack, USB microphones, bluetooth speakers/headphones, etc)
- Audio DAC (using GPIO DACs e.g. Hifiberry DAC+)
- Bluetooth (and bluetooth tethering)
- Camera (using official Pi camera modules & UVC USB webcams)
- GPIO
- GPS (using external USB modules e.g. U-Blox 7)
- Ethernet
- Hardware accelerated graphics (V3D, OpenGL & Vulkan)
- Hardware video decoding & encoding (H.265 decoding, H.264 decoding & encoding)
- HDMI display (and HDMI-CEC)
- I2C
- IR remotes (using external GPIO IR modules e.g. TSOP4838)
- RTC (using external GPIO I2C modules e.g. DS3231)
- Sensors (using external GPIO I2C modules e.g. MPU6050, LSM6DS3, LSM303DLHC, BME280/BMP280, and APDS9930 accelerometer, gyroscope, magnetometer, temperature, pressure, humidity, ambient light, and proximity)
- Serial console (using external GPIO serial console adapters e.g. PL2303)
- SPI
- Touchscreen/multi-touch (official 7" touchscreen, USB touchscreens, Waveshare SPI touchscreens)
- USB (mouse, keyboard, storage, etc)
- USB-C (ADB, MTP, PTP, USB tethering)
- Wifi (and wifi tethering)

**Issues:**

- Various issues with CSI camera modules
- SELinux is in permissive mode
- Encrypting userdata is not supported
- and more...

**Sources:**

- [Android](https://github.com/raspberry-vanilla/android_local_manifest/tree/android-16.0)
- [Linux kernel](https://github.com/raspberry-vanilla/android_kernel_manifest/tree/android-16.0)

----
<!--block-->

**How to install:**

1. Follow the official [Raspberry Pi instructions](https://www.raspberrypi.org/documentation/computers/getting-started.html#installing-the-operating-system) for writing the image to the SD card.

**How to update:**

You can also update to newer builds using TWRP flashable OTA packages.

<span style="color:#FF0000;">Note!</span> It's not possible to OTA update from builds older than 20251124. Clean installation is required!

1. Download AOSP16-xxxxxxxx-KonstaKANG-rpi4-ota.zip and save it to your device's internal storage or use an external USB drive
2. Boot to TWRP recovery (see FAQ)
3. Install AOSP16-xxxxxxxx-KonstaKANG-rpi4-ota.zip from your selected storage
4. (Flash GApps/Magisk/Widevine/other add-ons you had previously installed)
5. Boot out of recovery (see FAQ)

Changes that are backed up and restored flashing OTAs:

- Device specific settings changed using Settings -> System -> Raspberry Pi settings
- Manual changes to /boot/resolution.txt and /boot/rc_keymap.txt
- USB boot configuration in /boot/config.txt
- User specific options in /boot/config_user.txt

Changes that are not backed up and restored flashing OTAs:

- Manual changes to /boot/config.txt (and any other manual changes to /boot partition)
- GApps
- Magisk
- Widevine

**FAQ:**

Q: How to find several Raspberry Pi specific settings options?  
*A: Settings -> System -> Raspberry Pi settings*

*Most options in this menu require you to reboot your device for the setting to take effect.*

Q: How to enable developer options?  
*A: Settings -> About tablet -> Click 'Build number' several times.*

Q: How to enable root access?  
*A: You can have root access via ADB after ```adb root```, SSH (see FAQ below), or serial console. It is also possible to install Magisk following instructions later in the FAQ.*

Q: My display is not working. I can only see the rainbow screen but no Android boot animation. What should I do?  
*A: This build only supports HDMI displays that report supported resolutions using EDID. 1920x1080 resolution is used by default with this build. You can change value in /boot/resolution.txt to use a different resolution that your display supports. Removing /boot/resolution.txt will use the preferred resolution of your display.*

Q: How to use DSI touchscreen displays?  
*A: You can enable required configurations using a settings option found in Settings -> System -> Raspberry Pi settings -> DSI display. You need to disconnect any HDMI display when using the DSI display.*

Q: How to use desktop mode on primary display?  
*A: Enable Settings -> System -> Raspberry Pi settings -> Desktop mode and reboot the device.*

Q: Raspberry Pi doesn't have a power button. How to power off/reboot device?  
*A: Following keyboard keys work as Android buttons: F1 = Home, F2 = Back, F3 = Multi-tasking, F4 = Menu, F5 = Power, F11 = Volume down, and F12 = Volume up. You can also use one of many third party reboot applications.*

Q: How to create a DIY hardware power button?  
*A: You can send power button events by connecting GPIO21 to ground.*

![fritzing]({{ site.url }}/img/rpi-common/powerbutton.png)

*You can enable the feature by using a settings option found in Settings -> System -> Raspberry Pi settings -> Power button.*

*You can also use the DIY power button to boot the device to TWRP recovery. Press and hold the button while powering on the device until you see the TWRP screen.*

Q: How to enable audio through HDMI?  
*A: 3.5mm jack is used for audio by default. You can select the audio device you want to use by using a settings option found in Settings -> System -> Raspberry Pi settings -> Audio device.*

Q: How to use IR remote?  
*A: You can enable the feature by using a settings option found in Settings -> System -> Raspberry Pi settings -> Infrared remote.*

*You can place a keymap for your remote as /boot/rc_keymap.txt to be automatically loaded on boot. See [available keymaps](https://github.com/lineage-rpi/android_external_ir-keytable/tree/lineage-18.1/rc_keymaps) for reference. You can use ```ir-keytable -p all -t``` in rooted shell to figure out the keycodes for the remote you're using.*

Q: How to use RTC?  
*A: You can enable the feature by using a settings option found in Settings -> System -> Raspberry Pi settings -> Real time clock.*

*System time is automatically read and set from the RTC on boot once you've enabled the feature. You need to write the system time you want to use to the RTC in rooted shell:*

```
hwclock -w -f /dev/rtc0
```

Q: How to use SSH?  
*A: You can start/stop the built-in SSH server by using a settings option found in Settings -> System -> Raspberry Pi settings -> SSH.*

*Android doesn't have user accounts with passwords so key based authentication is used with SSH instead. Necessary keys are generated on the first boot and you need to pull the private key to your computer (or alternatively you can push your own previously generated keys to the device). See Settings -> About tablet -> IP address for your device's IP address (192.168.0.100 is assumed here). Enable Settings -> System -> Raspberry Pi settings -> ADB.*

```
adb connect 192.168.0.100
adb root
adb pull /data/ssh/ssh_host_ed25519_key my_private_key
```

```
chmod 600 my_private_key
ssh -i my_private_key root@192.168.0.100
```

*It's recommended to disable adb after this.*

Q: How to boot from USB device?  
*A:*

1. Install EEPROM that supports booting from USB
2. Write image to your USB/NVME storage device as above
3. Mount the USB/NVME device on your computer and modify /boot/config.txt under 'Boot device' section (e.g. for USB boot):
```
#dtoverlay=android-sdcard
dtoverlay=android-usb
#dtoverlay=android-nvme
```
4. Connect the USB/NVME device to your Raspberry Pi, remove any sdcard, and boot

Q: How to boot to TWRP recovery?  
*A: AOSP doesn't have reboot to recovery option in power menu. You can boot to TWRP by selecting option in Settings -> System -> Raspberry Pi settings -> Reboot to recovery.*

*If mouse cursor doesn't appear, try replugging your mouse.*

*Booting to TWRP is not supported with DSI displays. HDMI display must be used when booting to recovery mode.*

Q: How to boot out of TWRP recovery?  
*A: You can boot out of recovery by simply selecting reboot to system option in TWRP.*

Q: My device keeps booting into TWRP recovery. What should I do?  
*A: If you have GPIO21 connected to ground (or if you have something drawing power from it) your device will always boot to TWRP recovery (see FAQ section about DIY power button). If you have a hardware failure on GPIO21 you can edit /boot/config.txt to remove the GPIO21 related logic (see 'Ramdisk' and 'Graphics acceleration' sections).*

Q: Settings -> Storage shows total system size of 15.5 GB. There's unallocated space on my sdcard. What should I do?  
*A: This is a 15.5 GB image, remaining space on your sdcard will remain unallocated.*

1. Download [KonstaKANG-rpi-resize.zip](https://app.filen.io/#/d/dd1377f4-d493-447f-84f7-82c53dff605b%237372514857456d416533552d38726e30414236355472364f4f65746b4d366772) (sha256:f495955633afe38ae36fee5e550602aec490a3703c3d7f455342800ac394bef4) and save it to your device's internal storage or use an external USB drive
2. Boot to TWRP recovery (see FAQ)
3. Install KonstaKANG-rpi-resize.zip from your selected storage
4. Boot out of recovery (see FAQ)

Q: How to install Widevine L3?  
*A:*

1. Download [KonstaKANG-rpi-widevine-16.zip](https://app.filen.io/f/bd23398d-73fb-4a19-8ac8-2db5c9ef2164#7a4a6377616c6869715f324b4a72704452726e476c44614e3332636c4552446b) (sha256:5d460544b1c5932e193b2b944b53e7f395f175200f60d7fdf80e298e01c3fe54) and save it to your device's internal storage or use an external USB drive
2. Boot to TWRP recovery (see FAQ)
3. Install KonstaKANG-rpi-widevine-16.zip from your selected storage
4. Boot out of recovery (see FAQ)

Q: How to install Magisk?  
*A:*

1. Download [KonstaKANG-rpi-magisk-v31.1.zip](https://app.filen.io/#/d/73d008d9-bfdd-494e-91f6-81c835ba4a1a%236e3747396e5f6a35597878614e6d74596e4c6a503877576a4a7078576a2d5754) (sha256:c0a2c55ea224cce20c56a7dca44da41683c9734c4617a0cb0bfeea232be90180) and save it to your device's internal storage or use an external USB drive
2. Download [Magisk-v31.1.apk](https://github.com/topjohnwu/Magisk/releases/tag/v31.1)
3. Boot to TWRP recovery (see FAQ)
4. Install KonstaKANG-rpi-magisk-v31.1.zip from your selected storage
5. Boot out of recovery (see FAQ)
6. Install Magisk-v31.1.apk using Android's built-in file manager/```adb install```/etc.
7. Ignore suggestions to reinstall Magisk within the app and/or warning about the installation method

Q: How to install Google apps?  
*A:*

1. Download GApps-16.0-arm64-xxxxxxxx.zip and save it to your device's internal storage or use an external USB drive
2. Boot to TWRP recovery (see FAQ)
3. Install GApps-16.0-arm64-xxxxxxxx.zip from your selected storage
4. Wipe -> Factory reset!
5. Boot out of recovery (see FAQ)
6. Settings -> Google -> Sign in
7. [Register Google Services Framework Android ID](https://www.google.com/android/uncertified/) with the same Google account you've signed in
8. Wait for a while and reboot the device until you've signed into your Google account successfully

----
<!--block-->

**28.4. 2026 changelog:**

- enable ethernet settings
- fix built-in SSH server
- update to FFMpeg 8.1
- update to libcamera v0.7.0
- update to alsa-lib v1.2.15.3, alsa-utils v1.2.15.2
- update to TWRP 3.7.0_11-4-KonstaKANG
- update to Mesa 26.0.5
- update to Linux 6.12.77 kernel and patch known vulnerabilities (CVE-xxxx-xxxx, and more)

Linux 6.18 kernel: (optional add-on)
- new Raspberry Pi Android kernel bring-up based on AOSP android17-6.18
- update to Linux 6.18.21 kernel and patch known vulnerabilities (CVE-xxxx-xxxx, and more)

**4.12. changelog:**

- update to latest AOSP release (Android 16 QPR2 - android-16.0.0_r4)
- convert Mesa EGL to APEX
- update to libcamera v0.6.0, libpisp v1.3.0
- update to FFmpeg 8.0.1
- update to Mesa 25.3.1
- update to Linux 6.12.60 kernel and patch known vulnerabilities (CVE-xxxx-xxxx, and more)
- Android security patch level: 5 December 2025

**24.11. changelog:**

- add metadata partition for new aconfig storage
- add support for effects with the new audio HAL
- update Raspberry Pi settings to Material 3 Expressive
- update to TWRP 3.7.0_11-3-KonstaKANG
- update to Linux 6.12.58 kernel and patch known vulnerabilities (CVE-xxxx-xxxx, and more)

**17.11. changelog:**

- update to latest AOSP release (Android 16 QPR1 - android-16.0.0_r3)
- add option to enable desktop mode on primary display
- add options to set GPS serial device and baud rate
- remove built-in VNC server (no longer maintainable due to upstream changes)
- update to Mesa 25.3.0
- Android security patch level: 5 September 2025

**6.11. changelog:**

- update to AIDL audio HAL
- convert Mesa makefiles to soong blueprint (ninja-to-soong)
- convert libcamera makefiles to soong blueprint (ninja-to-soong)
- convert libcamera HAL to AIDL (thanks to Mattijs Korpershoek)
- convert v4l2_codec2 to AIDL and switch to AIDL codec2 framework
- convert ffmpeg_codec2 and v4l2_codec2 HALs to APEX
- convert libcamera, external camera, and minigbm gralloc HALs to APEX
- convert vulkan to APEX
- all HALs that are part of Raspberry Vanilla have been updated to AIDL and packaged into APEX! \o/
- fix kernel wifi driver issue with ANQP/Hotspot 2.0 networks (upstream)
- disable HDR
- read model from device tree
- replace WebView Browser Tester with Jelly browser
- update to FFmpeg 8.0
- update to libcamera v0.5.2
- update to v4l-utils 1.32.0
- update to Mesa 25.2.6
- update to Linux 6.12.53 kernel and patch known vulnerabilities (CVE-xxxx-xxxx, and more)

**17.6. changelog:**

- initial release (android-16.0.0_r1)
- Mesa 25.1.3
- FFmpeg 7.1.1, AOSP dav1d 1.5.0
- libcamera master/v0.5.1, libpisp v1.2.1
- alsa-lib/alsa-utils v1.2.14
- v4l-utils master/1.29.0
- TWRP 3.7.0_11-2-KonstaKANG
- Linux 6.12.30 kernel
- Android security patch level: 5 June 2025

----

**Previous builds:**

- [Download](https://app.filen.io/#/f/ae0610b0-d083-4526-8cdc-9ceb8fce3b10%233r19FdKybyLg24R9enmLLRiMfhvzEkfc)

----
