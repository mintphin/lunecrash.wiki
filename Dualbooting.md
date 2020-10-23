This guide will teach you how to boot both Android and a Halium GSI.

**This guide implies you've already installed your preferred Halium GSI. If you haven't done this yet, follow the steps in the [install guide](https://github.com/mintphin/lunecrash/wiki/Installation) and get back here after you're done. MAKE SURE YOUR DATA PARTITION IS FORMATTED AS F2FS.**

Files needed:
- [payload.bin Extractor (works better than TWRP in this case)](https://drive.google.com/file/d/1QpsywAbNroDKEDz4TytQl8UlK6v2gJSi/view?usp=sharing)
- An [atLunecrash](https://t.me/atlunecrash) ROM. Difference between these and other ROMs is the use of an Android 9 vendor instead of Android 10.
- [Python](https://www.python.org/)
- ADB and Fastboot tools. [Windows](https://forum.xda-developers.com/showthread.php?t=2317790)

## Preparations

1. Extract the payload.bin extractor wherever you want
2. Copy the atLunecrash ROM where the payload.bin Extractor is
3. Open a terminal/command prompt
4. Run `./payload_dumper.py [ATLUNECRASH ROM]`

## Installation

1. Shut down your phone completely. If you're using Ubuntu Touch, hold the power button until the power menu pops up, then press the red "Power Off" button.
2. Turn your phone back on while holding the volume down button. You should now be on Fastboot.
3. Set the active slot to the currently inactive slot. You can check what slot you're in currently by running `fastboot getvar current-slot` and then `fastboot --set active [SLOT]`
4. Run `fastboot flash system system.img`, `fastboot flash boot boot.img`, `fastboot flash vbmeta vbmeta.img` and `fastboot flash dtbo dtbo.img`
5. Finally reboot by running `fastboot reboot`. You should now be on Android!

## Notes

- You'll have to use a computer to switch between ROMs. If you manage to install TWRP, you'll still have to use your computer to switch from Halium to Android.