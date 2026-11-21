# The concept : 
Droidian uses [LVM](https://wiki.debian.org/LVM) (Logical Volume Manager) so multiple volumes can be created on the same phone partition.  
So it could be used on all phones with (I recommend) more than 32Go of internal memory.  
You can have 2 or more Droidian installations and switch them in recovery with LVM recovery tools.  
On Vayu, the build of the new beta kernel is made for searching for another rootfs volume name, so we could easily have 2 Droidian installations, that only need to reflash boot and dtbo (it could be done with recovery).

# How to do it : 
The VG name is : droidian and the volume name is : droidian-rootfs
## 1) We need to reduce the actual volume size : 
Download [LVM for recovery](https://github.com/DavidFirefox/LVM2_Cryptsetup_LUKS_for_Recovery_Android_TWRP_OrangeFox_Droidian/releases), put it in /cache (it's the cache partition and it's accessible with recovery), or on SD Card   
We need to reboot to recovery (keep vol up pushed when you push power)  
With the explorer, go to cache and select LVM2_Cryptsetup_Install_Recovery_v1.01.zip to "install it"  
(The installer only extracts LVM binary in temporary folder, and needs to be "installed" each time you need it)   
Plug your phone with USB to your computer and use `adb shell` for making this easier.  
Now it is as on Linux, but I didn't make ln of each function, so we always need to enter lvm in front of the function name.   

`lvm lvresize --resizefs --size -15G /dev/droidian/droidian-rootfs  `
So we decrease by 15Go the Droidian-rootfs, you can reduce more, we have about 128 or 256Go  

Now we can reboot to Droidian to do the next steps.   

## 2) Make a second rootfs volume
Now the volume has 15Go or more of free memory, we can add a new volume (with ssh or maybe it could be done with gparted)   
`lvcreate -n droidian-rootfs-test -L 15g droidian`  
We can continue with gnome-disks-utility  
`sudo apt install gnome-disk-utility`  
Normally you can see it on the list

## 3) Download and extract the new Droidian beta
The new Droidian beta for Poco X3 Pro is built as an ext4 .img partition, not an LVM img, so we could use it directly, as is.  
If you want another Droidian version, or for another phone you need to extract the rootfs-droidian of Droidian LVM.img  
We recommend this version : [Droidian 101 (patchlevel 2025-11-30 Adapt-3 RC4)](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases/tag/droidian%2F101_patchlevel%2B2025-11-30%2BAdapt-3%2BRC4).  
You have to download (boot and dtbo on computer, rootfs on the phone) : 
- [dtbo](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases/download/droidian%2F101_patchlevel%2B2025-11-30%2BAdapt-3%2BRC4/dtbo-4.14-355-halium11-l4v3nx-xiaomi-vayu-d2.1.img)
- [boot for droidian-rootfs-test](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases/download/droidian%2F101_patchlevel%2B2025-11-30%2BAdapt-3%2BRC4/boot-vayu-4.14-355-halium11-l4v3nx-xiaomi-vayu-d2.1_lv-droidian-rootfs-test.img) We have made a droidian-rootfs-test volume so we need the droidian-rootfs-test boot.img 
- [rootfs RAW](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases/download/droidian%2F101_patchlevel%2B2025-11-30%2BAdapt-3%2BRC4/droidian-UNOFFICIAL-phosh-phone-xiaomi_vayu-api30-arm64-101_20260218_LV-rootfs.raw.tar.gz) We only want the Droidian volume not the LVM image, so we choose the raw.
- We need to extract rootfs, and rename the .raw to .img or .raw.img  
⚠️ It is only tested with Miui 12.5.9 vendor, not Droidian/Sailfish vendor. 

## 4) Restore partition image
On gnome-disk, choose your new droidian-rootfs-test (15Gb Block device) on the left, click on the gear, choose "Restore Partition Image...", choose droidian-UNOFFICIAL-phosh-phone-xiaomi_vayu-api30-arm64-101_20260218_LV-rootfs.img (or .raw.img)  
⚠️ Be sure to choose the correct partition, normally the current Droidian partition can't be erased because it is locked by the system.  
Validate, and your new Droidian is installed !  
You need to extend/resize the filesystem (the img size is only about 4Go, we need to use all the 15Go of the volume):   
`sudo resize2fs /dev/droidian/droidian-rootfs-test`   
You can mount it with gnome disks and verify the free space, with gnome-disks or `df -h`   

## 5) Make a backup of boot and dtbo with recovery
Reboot to recovery, you need a USB key or an SD Card (because the Droidian LVM is not mounted). Or you can mount the droidian-rootfs to /data to use it as internal storage (it works, but takes more time to do it). 
The quicker way is an SD Card.  

Another way is possible : if you totally flash your phone, you can make a new partition for Droidian and keep the userdata empty, for making backups or installing UBT (multi UBT/Droidian works on Vayu). For example reduce userdata to 15Go and make a new partition with the total free space for Droidian. The boot process looks for an LVM name, not a partition name, so the LVM could be physically on the partition we choose.
You can backup your current partition with adb and put it to the new one.
You can install one time the new Droidian on the current volume (as told here) and use it to backup with gnome disk your existing Droidian. After you can remove your userdata partition, make a new one for Droidian, flash Droidian on it, do the same process to install a second Droidian, and you could use the new second Droidian to restore the existing one, as before you changed your partition, this is the magic of LVM !  

So, we make a backup of boot and dtbo partition (select both) and call it : Droidian or something like this
 
## 6) reboot to fastbootd (recovery) and flash new boot and dtbo
Reboot to recovery, and choose reboot to fastboot  
Now we are in fastbootd, and connect with adb shell :  
`adb shell`   
`fastboot flash boot boot-vayu-4.14-355-halium11-l4v3nx-xiaomi-vayu-d2.1_lv-droidian-rootfs-test.img`   
`fastboot flash dtbo dtbo-4.14-355-halium11-l4v3nx-xiaomi-vayu-d2.1.img`   
Reboot, and now the new kernel boots !  

## 7) Make a backup of new boot and dtbo with recovery
The same as 5, with the new kernel :  
So, we make a backup of boot and dtbo and call it : Droidian beta

## 8) Switch between the 2 versions
We have two recovery backups, so we need to restore the one we would like.  
The boot partition chooses which droidian-rootfs volume starts. (So if it starts the droidian-rootfs, with current Droidian or droidian-rootfs-test, with the new beta kernel)   
The important point is : we never flash userdata or rootfs, so we can't crash our data. We only change boot and dtbo
If you have UBT it is the same thing with a UBT boot and dtbo backup. (UBT needs to put some modification for being used with MIUI, as Droidian 101)