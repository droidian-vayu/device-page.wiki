This is a **technical** comparison of features, tests, patchs, fix and unsolved problem.

# Features & Usability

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

NFC on Droidian seems to be a global issue.

/sys/class/backlight/backlight/brightness 

/sys/class/leds/flashlight/brightness

Needed : install ssh

Needed : country wifi + BT

For 120Hz : wlr-randr --output HWCOMPOSER-1 --custom-mode 1080x2400@120

For increasing mic level :  
Info : we have 2 mics in ADC1 and 3 channels.  
In `lxc-attach android bash` with Tinymix : https://github.com/Dinodva/Tinymix-Binary-Installer-Magisk-Module/releases/tag/1.0  
`./tinymix "ADC1 Volume" 20`
`./tinymix "ADC3 Volume" 20`  
Default gain is 12. Now we put 20 (the highest) and it is immediate.

For setting GPU Max frequency to the max (currently locked to the min in Droidian, but ok on UBT) :   
With `lxc-attach android bash` : 

`cd /sys/devices/platform/soc/2c00000.qcom,kgsl-3d0/devfreq/2c00000.qcom,kgsl-3d0`   
`echo 675000000 > min_freq`  
To turn back the original frequency : `echo 257000000 > min_freq`   
So Vayu GPU is locked to 257MHz and the GPU max is 675MHz   


# Waydroid A13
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

Look to [Assessment page](https://github.com/droidian-vayu/device-page/wiki/Assessment-of-Vayu-images-and-installation-choices#2-droidian-101--kernel-lts-414-355--miui-12590-vendor--new-adaptations-option--2)