Today we have 3 choices for Droidian on Vayu : 
1. Conventional, more stable and tested but with less features : Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor
2. The replacement of Droidian/Sailfish vendor by MIUI 12.5.9.0 : Droidian 101 + kernel 4.14-190 + MIUI 12.5.9.0 Vendor
3. The new kernel with MIUI 12.5.9.0 vendor : Droidian 101 + kernel LTS 4.14-355 + MIUI 12.5.9.0 Vendor + New adapatations

# Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor
[Latest satble](https://github.com/droidian-vayu/droidian-images/releases/tag/Latest) : 20251024 - Oct 24, 2025

## Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightnes (max 4095/4095)     	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
| No reboot needed for 1 week    	|  ❔	| Fingerprint reader  	                |    	| Waydroid		|  ✅	|
| Torchlight (1/?)                  	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|   	| Hardware video playback          	|  ❔ 	| Proximity           	|   	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅❔	| Rotation            	|  ✅ 	|
| Photo                         	|  ✅	| AppArmor patches                 	|  ✅❔	| Touchscreen          	|  ✅ 	|
| Video (2160p (4k)) Sw & Hw & Mic     	|  	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|   	|
| Switching between cameras     	|  ✅	| Offline charging                 	|  ✅❔	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅❔	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ❔ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection               	|  ❔ 	| RTC time                         	|  ❔ 	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ❔ 	| Shutdown / Reboot (power off=shutdown)|  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	|  ❔ 	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|   	|
| SMS in, out                    	|  ❔ 	| Bluetooth (car ?)                    	|   	| WiFi			|  ✅	|
| Change audio routings          	|  ❔	| Flight mode                      	|   	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ❔ 	| NFC                                   |  ❔   | 

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

NFC on Droidian seem to a global issue.
120Hz by default.
-> need : 70-vayu-fix-torch.rules + add android_camera group
Output to speaker - Tests speakers works.

## Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight (max ??)                  	|  ✅	| GPS                   |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ❔ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ❔ 	|
| Photo                         	|  ✅	| NFC                   |  	|
| Video (1080p + mic) qcom.encoder.avc 	|  ✅	| Microphone            |  ✅	|

Video recording with hardware encoding with Waydroid : qcom.encoder.avc h264 + HEVC (h265)
Video recording with mic on OpenCamera need libaudioclient fix and droidmedia fix or only disable ccodec
NFC A13 : android.hardware.nfc.* /var/lib/waydroid/host-permissions/ + ...

Update 101 - 2025-11-30 : ok 