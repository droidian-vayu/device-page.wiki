Today we have 3 choices for Droidian on Vayu : 
1. The **current supported** port : The replacement of Droidian/Sailfish vendor with MIUI 12.5.9.0 : Droidian 101 + kernel 4.14-190 + MIUI 12.5.9.0 Vendor + Adaptations for Miui - **Stable** and **working**
2. The new kernel with MIUI 12.5.9.0 vendor : Droidian 101 + kernel **LTS** 4.14-355 + MIUI 12.5.9.0 Vendor + New adaptations - Stable today, but keeping it for advanced users.
3. Conventional (but **DEPRECIATED**), more stable and tested but with less features and with **call volume issues** : Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor (it's still possible but depreciated)  
   
   
This is a **technical** comparison of features, tests, patchs, fix and unsolved problem.

# 1) Droidian 101 + kernel 4.14-190 + Miui 12.5.9 Vendor (Option : 1)
Tests done with Droidian 101 stable : 20251024 - Oct 24, 2025  
_You can find [Latest stable here](https://github.com/droidian-vayu/droidian-images/releases/latest). Today is : 20261023 - Oct 23, 2026_

## Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness (max 4095/4095)    	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
| No reboot needed for 1 week    	|  ✅	| Fingerprint reader ****               |  ✖️  	| Waydroid		|  ✅	|
| Torchlight (1/?)                  	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|  ✅ 	| Hardware video playback (only with Qt)|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches (but in kernel)     	|  ✖️✖️	| Touchscreen          	|  ✅ 	|
| Video (4k) Sw & Hw with Mic	        |  ✅	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|  ✅ 	|
| Switching between cameras     	|  ✅	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection (4G ok)              	|  ✅ 	| RTC time (only in RO)                	|  ✅✖️	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot (power off=reboot)  |  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	| ✖️✖️	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|  ✅ 	|
| SMS in, out                    	|  ✅ 	| Bluetooth (car ?)                    	|  ✅ 	| WiFi (2.4GHz & 5GHz)  |  ✅	|
| Change audio routing          	|  ✅	| GPU Support (Max_freq:675MHz)        	|  ✅ 	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ✅	| NFC                                   |  ✖️✖️ | Flight mode           |  ✅	|
| Volume control in calls            	|  ✅ 	| USB Network                           |  ✅   | Notification LED      |  ❔	|
| Double touch to wake            	|  ✅ 	|
| FM radio                      	|  ❔ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

** : Voice level can be changed but the lower steps don't work (pulseaudio-modules-droid-modern issue) (non linear curve).  
*** : Look to Wiki to understand different possible configuration.  
**** : Fingerprint reader works with Sailfish/Droidian vendor so it could be fix along the lines of Droidian vendor.     
  
NFC on Droidian seems to be a global issue.  
60Hz by default.  
Sound not linear.  
Output to speaker - speaker test works.  
  
Change audio routing : yes with Droidian and only headset or hands-free mode with calls app
  
Mic can be muted during call in headset and hands-free mode.  
Volume can be changed during call in headset and hands-free mode. The first steps don't work due to non linear curve.  
  
BUG with proximity sensor during call or when the phone rings.  
  
### Already included in adaptation vayu + adaptation Miui :  
/usr/lib/droid-vendor-overlay/etc/audio/audio_policy_configuration.xml for sound.

Torch fix : 70-vayu-fix-torch.rules + add droidian to android_camera group  
GPU max_freq 675MHz ok WITHOUT patch  
GPU auto increase frequency does NOT work by default. -> need to set min_freq 675MHz  
  
HW video recording with sound needs libaudioclient fix and droidmedia fix + sudo chmod 666 /dev/socket/micshm.   
Video with sound 4k Software and Hardware (Droidian-camera v2) WITH mic.

Mics routing not correct, solve with mixer_paths_overlay_static.xml - Mic volume increased and correct for me.  
  
### Unsolved
Sometimes qcom video library (when we are recording video in HW mode) has a PID > 65535 (limit for 32bits) and we see on logcat :  
`libc    : Limited by the size of pthread_mutex_t, 32 bit bionic libc only accepts pid <= 65535, but current pid is xxx`  
A solution is to limit the PID number to 65535, but it is a limitation for the OS, so Droidian can't have more than 65535 process.   
`echo 'kernel.pid_max=65535' | sudo tee /etc/sysctl.d/99-halium-compat.conf`  
`sudo sysctl --system`  
Because Halium uses /system/bin/camera_service (32bits binary)
Waydroid uses /system/bin/cameraserver (64bits binary)   
  
## Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight (max ??)                  	|  ✅	| GPS                   |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| NFC                   |  ✅	|
| Video (4k + mic) hw (cam_api 1 & 2) 	|  ✅	| Microphone            |  ✅	|
| Compass                       	|  ✅	| Accelerometer         |  ✖️	|
| Gyroscope                       	|  ✅	| Magnetic field        |  ✅	|
| GPU Support (glmark2 test)           	|  ✅	|                       |  	|

Some sensors need to be filtered (UBT seems to do it on Vayu)  

Video recording with hardware encoding with Waydroid : qcom.encoder.avc h264 + HEVC (h265) - 4k max @camera1 api - 4k max @camera2 api  
Video recording with mic on OpenCamera needs ccodec disabled (debug.stagefright.ccodec=0 in /var/lib/waydroid/waydroid_base.prop and /var/lib/waydroid/waydroid.prop)  
Need wiki lxc waydroid add for mic

## Installation

You must exclude the vendor partition from the flashing process.
When following the [readme](https://github.com/droidian-vayu/droidian-images/blob/droidian/README.md) instructions:

* if following the recommended way with the fastboot-flashable image - at step 3 you must use the script `flash_all_except_vendor.sh` (or `flash_all_except_vendor.bat` if on windows)
* if following the recovery-flashable zip way you must omit step 6 to avoid flashing the droidian vendor image and leave the miui vendor in place

After installation you will need to install two additional packages:
`sudo apt install adaptation-xiaomi-vayu-miui-vendor adaptation-xiaomi-vayu-miui-vendor-configs`

# 2) Droidian 101 + kernel LTS 4.14-355 + MIUI 12.5.9.0 Vendor + New adaptations (Option : 2)
Tests done with Droidian 101 LTS : patchlevel 2025-11-30 Adapt-3 RC4 - Built : 20260218 - Feb 18, 2026.  
Today this is still the [Latest stable ](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases/tag/droidian%2F101_patchlevel%2B2025-11-30%2BAdapt-3%2BRC4) : 20260218 - Feb 18, 2026

## Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness (max 4095/4095)    	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
| No reboot needed for 1 week    	|  ✅	| Fingerprint reader  	                |  ✅	| Waydroid		|  ✅	|
| Torchlight (495/?)                  	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|  ✅ 	| Hardware video playback (only with Qt)|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches (and not in kernel) 	|  ✖️✖️	| Touchscreen          	|  ✅ 	|
| Video (4k) Sw & Hw with Mic		|  ✅	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|  ✅ 	|
| Switching between cameras     	|  ✅	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection (4G ok)              	|  ✅ 	| RTC time (only in RO)                	|  ✅✖️	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot (power off=shutdown)|  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	|  ✖️✖️	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|  ✅ 	|
| SMS in, out                    	|  ✅ 	| Bluetooth (car ?)                    	|  ✅ 	| WiFi (2.4GHz & 5GHz)  |  ✅	|
| Change audio routing          	|  ✅	| GPU Support (Max_freq:675MHz)        	|  ✅ 	| Hotspot		|  ✅	|
| Voice in calls **               	|  ✅ 	| NFC                                   |  ✖️✖️ | Flight mode           |  ✅	|
| Volume control in calls            	|  ✅ 	| USB Network                           |  ✅   | Notification LED      |  ❔	|
| Double touch to wake            	|  ✅ 	|
| FM radio                      	|  ❔ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*  

** : Voice level can be changed but the lower steps don't work (pulseaudio-modules-droid-modern issue) (non linear curve).  
*** : Look to Wiki to understand different possible configuration.   

NFC on Droidian seems to be a global issue.  
60Hz by default.  
Sound not linear.  
Output to speaker - speaker test works.  

GPU max_freq 675MHz ok WITHOUT patch  
GPU auto increase frequency does NOT work by default. -> need to set min_freq 675MHz  

Needed: `sudo chmod 666 /dev/socket/micshm`  

BUG with proximity sensor during call or when the phone rings.  

Change audio routing : yes with Droidian and only headset or hands-free mode with calls app  
Mics routing not correct, solve with mixer_paths_overlay_static.xml - Mic volume increased and correct for me.  
Mic can be muted during call in headset and hands-free mode.  
Volume can be changed during call in headset and hands-free mode. The first steps don't work due to non linear curve.  


## Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight (max ??)                  	|  ✅	| GPS                   |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| NFC                   |  ✅	|
| Video (1080p + mic) hw - 4k cam2api 	|  ✅	| Microphone            |  ✅	|
| Compass                       	|  ✅	| Accelerometer         |  ✖️	|
| Gyroscope                       	|  ✅	| Magnetic field        |  ✅	|
| GPU Support (glmark2 test)           	|  ✅	| Light sensor          |  ✅	|


Some sensors need to be filtered (UBT seems to do it on Vayu)  

Video recording with hardware encoding with Waydroid : qcom.encoder.avc h264 + HEVC (h265) - 4k max @camera1 api - 4k max @camera2 api  
Video recording with mic on OpenCamera needs ccodec disabled (debug.stagefright.ccodec=0 in /var/lib/waydroid/waydroid_base.prop and /var/lib/waydroid/waydroid.prop)  
Need wiki lxc waydroid add for photo and video

## Installation

Just follow the instructions in the release notes, identical procedure to option 1 

# 3) Depreciated : Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor (Option : 3)
[Latest stable](https://github.com/droidian-vayu/droidian-images/releases/tag/droidian/101.20261023) : 20261023 - Oct 23, 2026

## Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness (max 4095/4095)    	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
| No reboot needed for 1 week    	|  ✅	| Fingerprint reader  	                |  ✅  	| Waydroid		|  ✅	|
| Torchlight (1/?)                  	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|  ✅ 	| Hardware video playback (only with Qt)|  ✅ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches (but in kernel)     	|  ✖️✖️	| Touchscreen          	|  ✅ 	|
| Video (1080p) Sw with mic & Hw no Mic	|  ✅	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|  ✅ 	|
| Switching between cameras     	|  ✅	| Offline charging                 	|  ✅	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ✅ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection (4G ok)              	|  ✅ 	| RTC time (only in RO)                	|  ✖️ 	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ✅ 	| Shutdown / Reboot (power off=shutdown)|  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	| ✖️✖️	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|  ✅ 	|
| SMS in, out                    	|  ✅ 	| Bluetooth (car ?)                    	|  ✅ 	| WiFi (2.4GHz & 5GHz)  |  ✅	|
| Change audio routing          	|  ✅	| GPU Support (Max_freq:585MHz->675MHz)	|  ✅ 	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ✅ 	| NFC                                   |  ✖️✖️	| Flight mode           |  ✅	|
| Volume control in calls            	|  ✖️ 	| USB Network                           |  ✅   | Notification LED      |  ❔	|
| Double touch to wake            	|  ✅ 	|
| FM radio                      	|  ❔ 	|

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

** : Voice is audible but at maximum level  
*** : Look to Wiki to understand different possible configuration.  
  
NFC on Droidian seems to be a global issue.  
120Hz by default.  
Sound not linear.  
Output to speaker - speaker test works.  
Change audio routing : yes with Droidian and only headset or hands-free mode with calls app  
  
BUG with proximity sensor during call or when the phone rings.  
Can't change volume during call : voice_send_vol_step_cmd: DSP returned error[ADSP_EFAILED]  

### Already included in adaptation vayu :  
-> needed : 70-vayu-fix-torch.rules + add android_camera group  
GPU max_freq 675MHz ok with patch  
GPU auto increase frequency does NOT work by default. -> you need to set min_freq 675MHz  
Mics routing is not correct, solve with mixer_paths_overlay_static.xml - Mic volume increase is correct for me.  
  
HW video recording with sound needs libaudioclient fix and droidmedia fix but is not sufficient.  
Video with sound 1080p Software with sound and Hardware (Droidian-camera v2) only without mic.   

## Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight (max ??)                  	|  ✅	| GPS                   |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| NFC                   |  	|
| Video (1080p + mic) hw - 4k cam2api 	|  ✅	| Microphone            |  ✅	|
| Compass                       	|  ✅	| Accelerometer         |  ✖️	|
| Gyroscope                       	|  ✅	| Magnetic field        |  ✅	|
| GPU Support (glmark2 test)           	|  ✅	|                       |  	|

Video recording with hardware encoding with Waydroid : qcom.encoder.avc h264 + HEVC (h265) - 1080p max @camera1 api - 4k max @camera2 api  
Video recording with mic on OpenCamera needs ccodec disabled (debug.stagefright.ccodec=0 in /var/lib/waydroid/waydroid_base.prop and /var/lib/waydroid/waydroid.prop)  
NFC A13 : android.hardware.nfc.* /var/lib/waydroid/host-permissions/ + ...  
Some sensors need to be filtered (UBT seems to do it on Vayu)  
GPU auto increase frequency works by default.  
GPU max_freq 675MHz ok with patch  
  
Update 101 - 2025-11-30 : ok   
  
## Installation

This is the default install, just follow the instructions at the [wiki Installation-guide](https://github.com/droidian-vayu/device-page/wiki/Installation-guide)