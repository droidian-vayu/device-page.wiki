# Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightness (max 4095/4095)     	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
| No reboot needed for 1 week    	|  ❔	| Fingerprint reader  	                |  ✅  	| Waydroid		|  ✅	|
| Torchlight (495/?)                  	|  ✅	| Boot into UI                     	|  ✅ 	| GPS ***               |  ✅ 	|
| Vibration                     	|  ✅ 	| Hardware video playback          	|  ❔ 	| Proximity           	|  ✅ 	|
| Flashlight                    	|  ✅	| Anbox patches                    	|  ✅❔	| Rotation            	|  ✅ 	|
| Photo *                        	|  ✅	| AppArmor patches                 	|  ✅❔	| Touchscreen          	|  ✅ 	|
| Video (2160p (4k)) Sw & Hw & Mic     	|  ✅	| Battery percentage               	|  ✅ 	| Earphones (Jack)     	|  ✅ 	|
| Switching between cameras *    	|  ✅✖️	| Offline charging                 	|  ✅❔	| Loudspeaker          	|  ✅	|
| Dual SIM functionality        	| ✖️✖️ 	| Online charging                  	|  ✅❔	| Microphone(Built&Back)|  ✅	|
| Carrier info, signal strength 	|  ❔ 	| SD card detection and access     	|  ✅ 	| Volume control       	|  ✅ 	|
| Data connection               	|  ❔ 	| RTC time                         	|  ❔ 	| Pin unlock           	|  ✅ 	|
| Incoming, outgoing calls      	|  ❔ 	| Shutdown / Reboot (power=reboot)     	|  ✅ 	| ADB access          	|  ✖️✖️ |
| MMS in, out                   	|  ❔ 	| Wireless External monitor        	|  ✖️✖️	| MTP access (client)  	|  ✅ 	|
| SMS in, out                    	|  ❔ 	| Bluetooth (car ?)                    	|  ✅ 	| WiFi			|  ✅	|
| Change audio routing           	|  ❔	| Flight mode                      	|  ✅ 	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ❔ 	| NFC                                   |  ❔   | 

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
| Torchlight (max ??)                  	|  ✅	| GPS ***               |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ❔ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ❔ 	|
| Photo                         	|  ✅	| NFC                   |  ✅	|
| Video                         	|  ✖️	|