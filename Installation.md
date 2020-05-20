This page teaches you how to install Lunecrash on your device.

**ATTENTION: Read flashing instructions before proceeding. Keep in mind this will delete your data, so keep local backups. This guide also assumes you have ADB and Fastboot already installed on your computer. If you're on Windows you can install [minimal ADB and Fastboot](https://forum.xda-developers.com/showthread.php?t=2317790). Or if you're on a Unix/Unix-like system you can download it from your package manager.**

0. Ensure your bootloader is unlocked. Instructions for this can be found [here](https://forum.xda-developers.com/mi-a3/how-to/guide-how-to-root-mi-a3-magisk-t3958509).
1. Reboot to fastboot. (Reboot your phone and hold down the volume down button)
2. Flash the [official Android 9 firmware provided by Xiaomi](http://bigota.d.miui.com/V10.3.16.0.PFQMIXM/laurel_sprout_global_images_V10.3.16.0.PFQMIXM_20200324.0000.00_9.0_4a60d662bd.tgz) by executing flash_all.bat on Windows or flash_all.sh on Linux. If the script is stuck in the title on Linux, run it as root. **Android 10 is not compatible**
3. Hold the volume down button after the device reboots automatically
4. Flash [TWRP](https://forum.xda-developers.com/mi-a3/development/recovery-unofficial-twrp-recovery-t3963428) and dtbo on slot A. (flashing TWRP on slot B will not work, since even switching slots in TWRP will cause it to flash on slot B, where the system image resides)
`fastboot flash dtbo dtbo.img`
5. Reboot and hold the volume up key. `fastboot reboot`
6. Once you're on TWRP go to Wipe, then Format data. Type yes and press Enter.
7. Go to Advanced, then ADB sideload and slide to proceed.
8. Flash [the Halium ramdisk found on Erfan's GSI announcement channel](https://t.me/ErfanGSI) with `adb sideload halium-ramdisk.zip`. If you get the following error: `adb: pre-KitKat sideload connection failed: closed` on Linux, run `adb kill-server` and then run `sudo adb start-server`
9. Once it's done, run ADB Sideload again and then execute `adb sideload Als-Lunecrash-XXXXXXXX-XXXX.zip`.
10. Finally go back, run ADB sideload again and flash your [Erfan's UBports GSI](https://t.me/ErfanGSI) with `adb sideload ubports_GSI_installer_vX.zip`. More distros will be available later through GSIs, so you can use another GSI image in this step. Then reboot.

Done! After rebooting you should see the Android One logo, then the screen should turn off and around 2-3 minutes later you should be able to press the power button and see the screen turn on. If not, repeat this guide, ensuring you did all steps correctly.