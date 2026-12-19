**⚠️ The installation guide for the option 1, the current supported Vayu port, is on the [README.md](https://github.com/droidian-vayu/droidian-images/blob/droidian/README.md)**   
# Installation guide - For option 3 - DEPRECIATED - ARCHIVED

**Do not use usb 3.0 ports for flashing, it can lead to problems**

**The default password is - 1234**

## The recommended way
Fastboot-flashable images are the recommended way to install Droidian. Fastboot-flashable image is device-specific, supports Full Disk Encryption, and makes use of the whole userdata partition.

Expected:
* [Unlocked bootloader](https://forum.xda-developers.com/t/guide-unlock-root-how-to-unlock-bootloader-flash-arrowos-v11-0-rom-and-root-xiaomi-poco-x3-pro.4267623/)
* Installed fastboot
* Installed Android 11 firmware for Poco X3 Pro: https://xmfirmwareupdater.com/miui/vayu/stable/V12.5.9.0.RJUMIXM/

Installation:

1. Download and extract latest rootfs image - [droidian-UNOFFICIAL-phosh-phone-xiaomi_vayu-api30-arm64-XXXXXXX.zip](https://github.com/droidian-vayu/droidian-images/releases/latest)
2. Reboot your phone to fastbootd (*not* the regular fastboot, you can access fastbootD by running `fastboot reboot fastboot` while already having the phone in regular fastboot mode (or, if you have TWRP installed - "Reboot to fastboot" button actually makes the phone go into fastbootD)
3. Go to extracted directory from the downloaded image and run flash_all script - `flash_all.sh` in linux (you may need to run it with sudo) and flash_all.bat in Windows
4. Just wait till the process ends, the phone will reboot. The Droidian logo will appear for some time and disappear - wait and do not press anything until you see the lockscreen.

## Recovery-flashable zip way
Recovery flashable zipfiles support the addition of bundles, which allow to add functionality directly during the flashing process.

Currently available bundles:

* Devtools: Useful development tools for porters, not available in nightlies as they're embedded in the rootfs
* Adaptation bundle: Device specific bundle (containing kernel, device-specific settings, etc)

_**⚠️ It is still recommended to use fastboot-flashable image. Installation through recovery is not supported by us, can't help you if something does not work ⚠️**_

Expected:

* Installed Android 11 firmware for Poco X3 Pro: https://xiaomifirmwareupdater.com/miui/vayu/stable/V12.5.9.0.RJUMIXM/
* [Unlocked bootloader](https://forum.xda-developers.com/t/guide-unlock-root-how-to-unlock-bootloader-flash-arrowos-v11-0-rom-and-root-xiaomi-poco-x3-pro.4267623/)
* [TWRP](https://dl.twrp.me/vayu/) or maybe any other recovery capable of flashing zips.
* Android 11 based rom
* ADB (if you want to sideload) and fastboot

Installation:

1. Reboot into TWRP
4. Flash latest stable Droidian rootfs from [here](https://github.com/droidian-images/droidian/releases) (droidian-OFFICIAL-phosh-phone-rootfs-api30-arm64).
5. Flash latest [adaptation-droidian-vayu.zip](https://github.com/droidian-vayu/adaptation-droidian-vayu/releases/tag/adaptation)
6. Reboot to bootloader
7. Flash [boot.img](https://github.com/droidian-vayu/adaptation-droidian-vayu/releases/tag/adaptation)
8. Flash [vendor.img](https://github.com/droidian-vayu/adaptation-droidian-vayu/releases/tag/adaptation) 
6. Reboot
7. While booting do not press anything. After POCO logo, the Droidian logo will appear very shortly and disappear after a second or two, wait and do not press anything.

The available space after installation of adaptation zip package is only 8gb. To increase it:

1. Reboot to recovery
2. Go to terminal
3. `df -h /data/` to check how much space you can get (the size column)
4. `e2fsck -f /data/rootfs.img`
5. `resize2fs /data/rootfs.img 32G` - resizes to 32gb obviously, you can change to the value from the first command from the size column
6. Reboot to system

___
## ❗ After install ❗
After succesful installation you might want to change password, turn on encryption, of course turn the mobile data on. You can find useful hacks and instructions in the following section.

You need to install few more packages : 

`sudo apt install libdroid-hal-lights droidian-quirks-firefox-gpu`
   
Phoc has some random bugs, that have not been solved in Droidian repo, so you could install the corrected one :   

`wget https://github.com/droidian-vayu/droidian-phoc/releases/download/latest/phoc_0.47.0-1.git20261106162237.87a8083.next.phosh.0.47_arm64.deb`

`sudo dpkg -i phoc_0.47.0-1.git20261106162237.87a8083.next.phosh.0.47_arm64.deb`   

It is hosted on our github and built by github.   
