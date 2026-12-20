# Features & Usability (option : 1)

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness             	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ✅	|
| No reboot needed for 1 week    	|  ✅	| Fingerprint reader ****               |  ✖️  	| Waydroid		|  ✅	|
| Torchlight                     	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|  ✅ 	| Hardware video playback (only with Qt)|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches              	|  ✖️✖️	| Touchscreen          	|  ✅ 	|
| Video (4k)            	        |  ✅	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|  ✅ 	|
| Switching between cameras *    	|  ✅	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection (4G ok)              	|  ✅ 	| RTC time (only in RO)                	|  ✅✖️	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot                     |  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	| ✖️✖️	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|  ✅ 	|
| SMS in, out                    	|  ✅ 	| Bluetooth                      	|  ✅ 	| WiFi (2.4GHz & 5GHz)  |  ✅	|
| Change audio routing          	|  ✅	| GPU Support                   	|  ✅ 	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ✅	| NFC                                   |  ✖️✖️ | Flight mode           |  ✅	|
| Volume control in calls            	|  ✅ 	| USB Network                           |  ✅   | Notification LED      |  ❔	|
| Double touch to wake            	|  ✅ 	|
| FM radio                      	|  ❔ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

\* - Some time switching camera from Droidian to Waydroid break camera, it need to restart service. Look [here](#camera-issues-on-droidian) and below

\** - Voice works in calls, but you can't change the volume of earpiece, can be too loud.

\*** - GPS works in Droidian and Waydroid (thought you may need to run GPSTest app from F-Droid to force it). Look [here](#gps)

## Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight                     	|  ✅	| GPS                   |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| NFC                   |  ✅	|
| Video                         	|  ✅	| Microphone            |  ✅	|
| Compass                       	|  ✅	| Accelerometer         |  ✖️	|
| Gyroscope                       	|  ✅	| Magnetic field        |  ✅	|
| GPU Support (glmark2 test)           	|  ✅	|   


# About Vayu ports :
Today we have 3 working options :
1) The **current supported** port : The replacement of Droidian/Sailfish vendor with MIUI 12.5.9.0 : Droidian 101 + kernel 4.14-190 + MIUI 12.5.9.0 Vendor + Adaptations for Miui - **Stable** and **working**
2) The new kernel with MIUI 12.5.9.0 vendor : Droidian 101 + kernel **LTS** 4.14-355 + MIUI 12.5.9.0 Vendor + New adaptations - Stable today, but keeping it for advanced users.
3) Conventional (but **DEPRECIATED**), more stable and tested but with less features and with **call volume issues** : Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor (it's still possible but depreciated)   
      
The [README.md](https://github.com/droidian-vayu/droidian-images/blob/droidian/README.md) explain how to install the option 1 (current supported). Other options are detailed in Installation guide.

# Installation guide
The installation guide for the option 1, the current supported Vayu port, is on the [README.md](https://github.com/droidian-vayu/droidian-images/blob/droidian/README.md)   
The archived installation guide for the option 3 is moved to [Installation-guide](https://github.com/droidian-vayu/device-page/wiki/Installation-guide)   
For the option 2, the guide is here : [Vayu LTS Image](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases) and you can look at the option 1 for help   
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