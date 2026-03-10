# Features & Usability

|                               	|    	|                                  	|    	|                      	|   	|
|-------------------------------	|----	|----------------------------------	|----	|----------------------	|---	|
| Manual brightnes (max 4095/4095)     	|  ✅ 	| Battery lifetime > 24h from 100% 	|  ✅ 	| Automatic brightness  |  ❔	|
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
| Change audio routings          	|  ❔	| Flight mode                      	|  ✅ 	| Hotspot		|  ✖️	|
| Voice in calls **               	|  ❔ 	| NFC                                   |  ❔   | 

- **✅** *Confirmed working.*
- **✅✖️** *Working to some extent but with issues.*
- **✖️** *Not Working.*
- **❔** *Not tested.*
- **✖️✖️** *Global issue.*

NFC on Droidian seem to a global issue.

/sys/class/backlight/backlight/brightness 

/sys/class/leds/flashlight/brightness

Need to install ssh

Need country wifi + BT

For 120Hz : wlr-randr --output HWCOMPOSER-1 --custom-mode 1080x2400@120


Waydroid A13
|                               	|    	|                                  	|    	| 
|-------------------------------	|----	|----------------------------------	|----	|
| Torchlight (max ??)                  	|  ✅	| GPS ***               |  ✅ 	|
| Vibration                     	|  ❔ 	| Proximity           	|  ❔ 	|
| Flashlight                    	|  ✅	| Rotation            	|  ❔ 	|
| Photo                         	|  ✅	| NFC                   |  ✅	|
| Video                         	|  ✖️	|