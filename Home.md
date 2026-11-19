# Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness              	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ✅	|
| No reboot needed for 1 week    	|  ❔	| Fingerprint reader  	                |  ✅  	| Waydroid		|  ✅	|
| Torchlight                    	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅✖️ 	|
| Vibration                     	|  ✅ 	| Hardware video playback          	|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅ 	| Rotation            	|  ✅ 	|
| Photo *                        	|  ✅✖️	| AppArmor patches                 	|  ✅ 	| Touchscreen          	|  ✅ 	|
| Video *                        	|  ✅✖️	| Battery percentage               	|  ✅ 	| Earphones           	|  ✅	|
| Switching between cameras *    	|  ✅✖️	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅ 	| Microphone          	|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection               	|  ✅ 	| RTC time                         	|  ✅ 	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot                	|  ✅ 	| ADB access          	|  ✖️✖️ 	|
| MMS in, out                   	|  ❔ 	| Wireless External monitor        	|  ✖️✖️	| MTP access           	|  ✅ 	|
| SMS in, out                    	|  ✅ 	| Bluetooth                        	|  ✅ 	| WiFi			|  ✅	|
| Change audio routing          	|  ✅	| Flight mode                      	|  ✅ 	| Hotspot		|  ✅	|
| Voice in calls **               	|  ✅✖️ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

\* - Droidian camera may break. But you can use camera in waydroid, it should work.

\** - Voice works in calls, but you can't change the volume of earpiece, can be too loud.

\*** - GPS works in Waydroid (thought you may need to run GPSTest app from F-Droid to force it)

# Installation guide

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

___
# Useful info (also fixes, hacks) 

### Password change
In terminal run `sudo passwd droidian`

If you need to change the keyring password after changing the user password you can use the app Passwords and Keys (package `seahorse`), sometimes this is not done automatically. With a mouse connected you can right-click the Login keyring and change password from the right click menu, it is not possible using touch only.

### Mobile Data
If you have problems setting up APN in settings, you can try the following:

Run `sudo /usr/share/ofono/scripts/list-contexts` in terminal

It will output details about your APN, which you should use to set up Mobile Data in the Settings app (Access Point Names). After that data should work within GUI. You may need to turn Mobile Data on and off, but usually you just need to wait a little. Right now after reboot you need to turn it off and on again. 

### Calls

Currently we experience two issues with calls: audio is sporadically muted, and the phone display sometimes freaks out (Issue [#5](https://github.com/droidian-vayu/droidian-images/issues/4)).

To solve muted audio and no sound in calls run `systemctl --user restart pulseaudio` in terminal or reboot the device.

To solve the display issue run `gsettings set mobi.phosh.shell.proximity enable-proximity-sensor false` in terminal or if using dconf-editor set the setting /mobi/phosh/shell/proximity/enable-proximity-sensor to false.

### Onscreen keyboard

You can edit the shortcuts available in the top row of the Terminal layout.

The easiest way is by using dconf-editor to edit the value of /sm/puri/phosh/osk/terminal/shortcuts (for example, to add arrows insert `'Left', 'Up', 'Down', 'Right', ` in a place to your liking of the current value, or you can delete unneeded shortcuts). 

You can also use gsettings but heavy use of escape symbols `\` is needed due to the presence of shell reserved symbols in the value array. 
To inspect the value run `gsettings get sm.puri.phosh.osk.Terminal shortcuts`.

### Persistent scaling after reboots

Edit the `scale` setting in the `/etc/phosh/phoc.ini` file

```
[output:HWCOMPOSER-1]
scale = 3
```
- 3 = 300%
- 2 = 200%
- 1 = 100%

You can change it to 2.75, or 2.743, basically any number you want.

### Changing ringtone
- Mobile Settings app -> Feedback
- You can manually place `.oga` audio files in `$HOME/.local/share/sounds/freedesktop/stereo/phone-incoming-call.oga`
- Or you can use this little [app](https://github.com/vacuumbeef/ringman) for it.

### SD card

To be able to use the sdcard, you should change the active SIM slot.

The default sim card is the hybrid SDcard/SIM port : slot1 (the bigger) = hybrid sd/nano_sim & slot2 (the smaller) = nano sim only port.

Edit `/etc/ofono/binder.conf`, change [Settings] and [slot2] section like that (remove or comment [slot1]):

```
[Settings]
ExpectSlots = slot2

[slot2]
path = /ril_0
slot = 1
```
Reboot and the sim should work in the second slot, so you can put your sdcard into the first one.

### Flatpak
To use flatpak with flathub, in terminal do:

```
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo && flatpak remote-add --user --if-not-exists kdeapps http://distribute.kde.org/kdeapps.flatpakrepo
```
### Change language
Language changing is impossible due to new Debian rules, so we need to change it as before :  
Edit : `/usr/share/dbus-1/system.d/systemd-localed-read-only.conf`   
Comment the line : `<!--                <deny send_destination="org.freedesktop.locale1" send_interface="org.freedesktop.locale1" send_member="SetLocale"/> -->`   
Reload dbus : `sudo systemctl reload dbus`

### Camera issues on Droidian
Sometimes the camera stays black or camera app can tell that they cannot access the cameras.

We have a bug with the init process, so if it happens you only have to kill the process and it will restart and work.

You can make a mini script for it.

`killall camera_service`

If it is ok, it stays ok until you start Waydroid (it could have a conflict)

### Camera issues on Waydroid
Sometimes, in Waydroid too, the camera stays black or camera app can tell that they cannot access the cameras. 

It could be a conflict between Droidian and Waydroid

You only have to kill the process and it will restart and work.

You can make a mini script for it.

`killall cameraserver`


### Camera recording (with audio) issues on Waydroid
With Droidian Vendor we could record up to 1080p with Camera 1 api, and 4k with camera 2 api.

Video recording with sound is bugged due to a global Halium bug. C2 Codec doesn't work, so we need to force to use ACodec instead of CCodec.

It is a one time config patch, on your waydroid_base.prop : 

Edit the file : `sudo nano /var/lib/waydroid/waydroid_base.prop`
Change `debug.stagefright.ccodec=1` to `debug.stagefright.ccodec=0` or if `debug.stagefright.ccodec=1` doesn't exist, simply add : `debug.stagefright.ccodec=0`

### MTP-Server
To use the Droidian phone as an MTP Server (as a computer) and to become a host to accept a client Android or other phone.

You have to install nautilus (the explorer, or other file explorer with MTP support) and libmtp-runtime :

`sudo apt install nautilus libmtp-runtime`

### SSH access Over USB networking
`sudo apt install droidian-quirks-devtools adaptation-hybris-devtools openssh-server`  
`ssh droidian@10.15.19.82`

### Disable doubletap to wake
By default the device can be woken up with doubletap on the screen, it is possible to disable it :   
`sudo nano /usr/lib/systemd/user/doubletapdisable.service`
copy :   
```
[Unit]
Description=Disable DT2W

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo 0 > /sys/touchpanel/double_tap'

[Install]
WantedBy=multi-user.target
```
Save with CTRL + X + yes   
Enable the service : `sudo systemctl enable /usr/lib/systemd/user/doubletapdisable.service`   
Thanks to [le-jacob](https://github.com/le-jacob/jades-vayu-droidian-tweaks/blob/main/display-tweaks/doubletap/doubletapdisable.service)   

It is also possible to disable wake by doubletap using only Settings app (thanks to [cbeau](https://forum.droidian.org/t/how-to-disable-screen-wake-on-double-tap/71)):

First enable the settings option: `gsettings set org.droidian.MobileSettings touchpanel-double-tap-available true`

Now you can disable dt2w in Settings/Display and that's it, our port doesn't use dt2w.service so we don't need to mask it.

### GPS

GPS is known to be finnicky, it works best in Waydroid.

You need to set location on in Settings, then in Waydroid you can force a lock using GPSTest (installable from Fdroid store).

If you still get a missing or inaccurate lock you can activate Droidian's geoclue agent to improve accuracy: 
```
sudo mmcli -m any --location-enable-gps-nmea --location-enable-gps-raw && /usr/libexec/geoclue-2.0/demos/agent &!
``` 
(the `&!` at the end is necessary, if omitted you won't be able to leave the terminal without killing the geoclue agent).

After running the command above reopen Waydroid and GPSTest.

### Miscellaneous

To set the hostname you can edit `/etc/hostname` and/or the System/About section of Settings. 
In addition you can edit `/usr/lib/droidian/device/preferred-hostname` (although this file doesn't seem to have the intended effect).