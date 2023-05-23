# Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightnes              	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ✅  |
| No reboot needed for 1 week     |  ❔	| Fingerprint reader  	            | ✖️✖️ | Waydroid		            |  ✅	|
| Torchlight                    	|  ✅	| Boot into UI                     	|  ✅ 	| GPS                 	| ❔  	|
| Vibration                     	|  ✅ 	| Hardware video playback          	|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅ 	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches                 	|  ✅ 	| Touchscreen          	|  ✅ 	|
| Video                         	|  ✅✖️	| Battery percentage               	|  ✅ 	| Earphones           	|  ✅	|
| Switching between cameras     	|  ✅	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✅✖️  	| Online charging                  	|  ✅ 	| Microphone          	|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ❔ 	| Volume control       	|  ✅ 	|
| Data connection               	|  ✅ 	| RTC time                         	|  ✅ 	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot                	|  ✅ 	| ADB access          	|  ✖️✖️  	|
| MMS in, out                   	|  ❔ 	| Wireless External monitor        	|  ✖️✖️	| MTP access           	|  ✖️✖️  	|
| SMS in, out                    	|  ✅ 	| Bluetooth                        	|  ✅ 	| WiFi			|  ✅	|
| Change audio routings          	|  ✅	| Flight mode                      	|  ✅ 	| Hotspot		|  ❔	|
| Voice in calls                	|  ✅ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

# Installation guide

**Do not use usb 3.0 ports for sideloading, it can lead to problems**

**The default password is - 1234**

## The recommended way
Fastboot-flashable images are the recommended way to install Droidian. Fastboot-flashable image is device-specific, support Full Disk Encryption, and make use of the whole userdata partition.

Expected:
* [Unlocked bootloader](https://forum.xda-developers.com/t/guide-unlock-root-how-to-unlock-bootloader-flash-arrowos-v11-0-rom-and-root-xiaomi-poco-x3-pro.4267623/)
* Installed fastboot

Installation:

1. Download and extract latest rootfs image - [droidian-UNOFFICIAL-phosh-phone-xiaomi_vayu-api30-arm64-nightly_XXXXXXX.zip](https://github.com/droidian-vayu/droidian-images/releases)
2. Reboot your phone to fastboot
3. Go to extracted directory from the downloaded image and run flash_all script - `./flash_all.sh` in linux (you may need to run it with sudo).
4. Just wait till the process ends, the phone will reboot. The Droidian logo will appear for 2-3 seconds and disappear - wait and do not press anything until you see the lockscreen.

This way the maximum available space on device is used for rootfs, so you will have as much space as you can.

Alternatively the UBports installer can also be used to install Droidian. (Personally untested)

## Recovery-flashable zip way
Recovery flashable zipfiles support the addition of bundles, which allow to add functionality directly during the flashing process.

Currently available bundles:

* Devtools: Useful development tools for porters, not available in nightlies as they're embedded in the rootfs
* Adaptation bundle: Device specific bundle (containing kernel, device-specific settings, etc)

_**Keep in mind that it is still recommended to go the first way using fastboot-flashable image.**_

**Do not use usb 3.0 ports for sideloading, it can lead to problems**

Expected:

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
### After install
After succesful installation you might want to change password, turn on encryption, of course turn the mobile data on. You can find useful hacks and instructions in the following section.

Also, I have a support channel in telegram (I'm sorry for telegram, but it seems people there are looking for this) - https://t.me/droidian_vayu

And you can check out official support channel of the Droidian project in the telegram too - https://t.me/DroidianLinux

But don't forget about [issues](https://github.com/droidian-vayu/droidian-images/issues) here on github, it's much more convenient.

I'm also making a list of better apps to use, it's small for now, but you can check it out [here](https://github.com/droidian-vayu/device-page/wiki/App-list).
___
# Fixes, hacks, useful stuff

### Mobile Data
Run `sudo /usr/share/ofono/scripts/list-contexts` 

It will output details about your APN, which you should use to set up Mobile Data in the Settings app (Access Point Names). After that data should work within GUI. You may need to turn Mobile Data on and off, but usually you just need to wait a little. Right now after reboot you need to turn it off and on again. 

### Wider keyboard with comma on the main view
Soon the phosh keyboard will not depend on overall scaling, so maybe we can just wait a little.

But anyway for now I made slightly customized us and ru layouts for squeekboard.
It's a little wider than original, so it extends to the edges of the screen and also have comma key on the default view, so you don't need to switch to numbers to type it.

To use it you need to download corresponding yaml file from this [repo](https://github.com/vacuumbeef/squeekboard-custom-layouts/tree/main).

Put the yaml file into `~/.local/share/squeekboard/keyboards` and it will work immediately. If you don't like it, just remove the file or rename it to something.

And you can make your own! It's amazingly simple.

### Camera
While camera works, it works only after you open, close, open again the Camera app. And it is in wrong orientation.

As a workaround I suggest going my way for now. I made a little script that would start the camera, close it after 5 seconds and start again. It will do it only on the first run after every reboot. 

Do the following:

1. Download camera-pre-start from this repo - https://github.com/vacuumbeef/droidian-camera-pre-start/tree/main
2. Make it executable (`chmod +x camera-pre-start)
3. Place it somewhere in your $PATH (`echo $PATH` to see suitable directories)
4. Edit the `/usr/share/applications/net.flyingpimonster.Camera.desktop` file.
5. Change the `Exec=` line to `Exec=camera-pre-start`

### Password change
In terminal run `sudo passwd droidian`

### Changing ringtone
You can manually place `.oga` audio files in

`$HOME/.local/share/sounds/freedesktop/stereo/phone-incoming-call.oga`

Or you can use my little [app](https://github.com/vacuumbeef/ringman) for it.

### Camera
While camera works, it works only after you open, close, open again the Camera app. And it is in wrong orientation.

As a workaround I suggest going my way for now. I made a little script that would start the camera, close it after 5 seconds and start again. It will do it only on the first run after every reboot. 

Do the following:

1. Download camera-pre-start from this repo - https://github.com/vacuumbeef/droidian-camera-pre-start/tree/main
2. Make it executable (`chmod +x camera-pre-start)
3. Place it somewhere in your $PATH (`echo $PATH` to see suitable directories)
4. Edit the `/usr/share/applications/net.flyingpimonster.Camera.desktop` file.
5. Change the `Exec=` line to `Exec=camera-pre-start`

### SD card
I haven't tested it myself, but a person told me it works.

For being able to use sdcard, you should change the active SIM slot to the second.

Edit `/etc/ofono/ril_subscription.conf`:

Change this:
```
[ril_0]
transport=binder:name=slot1
name=slot1
```
to this
```
[ril_0]
transport=binder:name=slot2
name=slot2
```
Reboot and the sim would work in the second slot, so you can put your sdcard into the first one.

### Get both SIM to work

It is not very well tested, it worked but I don't know to what extend for now

Edit `/etc/ofono/ril_subscription.conf`:

Add the second [ril_X] section, it should look like this:

```
[ril_0]
transport=binder:name=slot1
name=slot1

[ril_1]
transport=binder:name=slot2
name=slot2
```

### Full Disk Encryption
It is supported on with rootfs fastboot-flashable image installation.

Just go in the `Device encryption` app and turn it on. Beware, you will not be able to turn it off after that.


### Waydroid
Just install waydroid from repo, ```sudo apt install waydroid```

[Official waydroid instructions](https://docs.waydro.id/)

To remove unwanted android apps from phosh app drawer, you can edit corresponding desktop files in ~/.local/share/applications/ directory.
Add this line in a file of every app you don't want to show in the app drawer:
```
NoDisplay=True
```

### Flatpak
To use flatpak with flathub, in terminal do:

```
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo && flatpak remote-add --user --if-not-exists kdeapps http://distribute.kde.org/kdeapps.flatpakrepo
```

Add the following to /etc/apt/sources.list
```
deb http://droidian-libhybris.repo.droidian.org/bullseye-flatpak/ bullseye main
deb http://droidian-halium-wrappers.repo.droidian.org/bullseye-tls-padding-flatpak/ bullseye main
```
This will switch to using GPU accelerated flatpaks.

### Useful/debugging repos for convenience
Add following to `/etc/apt/sources.list`
```
deb http://droidian-stated.repo.droidian.org/bullseye-initial-implementation/ bullseye main
deb http://droidian-libhybris.repo.droidian.org/bookworm-wayland-egl-displays/ bookworm main
deb http://droidian-droidian-quirks.repo.droidian.org/bookworm-webkit-accel/ bookworm main
```