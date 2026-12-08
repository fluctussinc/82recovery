# AOSP recovery for motorola g82

## Requirements

- [Platform tools](https://developer.android.com/tools/releases/platform-tools)
- A working cable
  
## Flash all three!

- [Download](https://github.com/fluctussinc/82recovery/releases/tag/by-notkerd)
- boot.img
- dtbo.img
- vendor_boot.img

Connect your phone to **bootloader mode/fastboot** and execute this inside platform tools folder.

You can boot into fastboot/bootloader mode using **power button + volume down**

``fastboot flash boot boot.img``

``fastboot flash dtbo dtbo.img``

``fastboot flash vendor_boot vendor_boot.img``

``fastboot reboot recovery``

You can boot into recovery using **power button + volume up**

### If you do not know how to open a terminal inside platform tools folder refer to (For absolute beginners)

- https://github.com/fluctussinc/rosememe#22-open-a-terminal-inside-the-platform-tools-folder
- Please make sure to use flashing commands from here and recovery from here as well **DO NOT** use recovery from the rosemary

## Credits
 
Thanks to notkerd and https://t.me/motog825g 
