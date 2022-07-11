# **DIY Pocket SDVX Controller**

### **Introduction**
Sound Voltex is a popular Japanese arcade rhythm game, where you have 6 keys to press with two volume knobs as your inputs. As hard as it may be to play the game, it is very fun and enjoyed amongst many in the world. However, finding Sound Voltex arcade machines are nearly impossible to find in countries such as Canada and America. This can be fixed by purchasing a controller that is almost identical to the arcade machine, or making your own. These can be very pricy however, which is why I decided to create my own controller for around $30 CAD. 

### **Planning**
Before making this controller, I had to first gather all the parts I needed to assemble this controller.

Parts that were used: 
* Arduino Pro Micro
* 3D-Printed Case and Cover
* 3D-Printed Keycaps (1x1u keycap // 4x1.25u keycaps // 2x1.5u keycaps)
* Rotary Encoders x2
* Aluminum Hi-fi Knobs x2
* Gateron Switches x6
* Wires 
* Male Micro-USB to Female USB-C Adapter
* USB-C Cable
* M3x5 Screw
* Vinyl Skin 

### **Assembly**
To assemble the controller, I had to use a glue gun to keep the key switches in place, so when I solder and put on the keycaps, they won't fall out. Other than that, the rest is very simple and it is a matter of just soldering all the pins to the Arduino in the correct order. 
![image](https://lh3.googleusercontent.com/XOGAE0GmSvKjP9Bun0le6m3CLfsrVP0JTR-WPZQ_iuiLuppPw9lsBe-sMhpa9xOCW8hoXqeKvxiJ7v-ypjjnBwFrgT5ErjMDAfq1uQhNmYIu1ks1fIv0wdswT2MXjhrgys5k0x_L_oKG8e8W_SMgM8lryZLfbB-yO9NAHk3YoGV5mpDg3LCtBI1jStVYLm7j6lgK9merbq2alVmM2uN5PJHKhVAGbRIcR23ls85pFER65Fjt2lF0j1_esaka6sXnJN9dhclpNrO9K4lRM-CejypmhMBjQgcAmh19ZqKc-CA9wY544JNA6FfA6joTfVuYH8FzGx3JOtv01BsHpabY2ZDqc8C_dJ5rptG2CvV9Z-Aa2-wCsHNmV70SAyADhtMfGCq7VOLhdOJn_le4j9bcsqO9mm3hE7wSiRd2KMEpQXIp_LF4Hyh95EaPJ6v37AN3Zrp3sm7xpYIGpSMW_GBjfB8g9STnJ5ZhUSpOAslKh9LVYi6w4PTjsKNrnAjO9w5fNPojizh4r5YLq4Ge-Y00JVqOblxoWqpQaCUrriswgmm2bpK575sdTQA9vVA5kRggHRn-aqGUWw76U458dwUlDiros5Gvu_MDr3t7D_9sK4CNLhU4IIbdO8rymUXRbaWHgQv7BUDSZAu85cu0v2sSI3HsRR2aafQr0DaUdFXodIn3f-a7WvnfTMIiZ_UgQlC5EMh_CRfARz_BK7e_6MMrAq9gCODRDvZqQR-n9K9N4LzBZ2JGnJ19ReZN7AWNIW3quB2MGWVHXver1Qog5el6tT-yqg0GMt1bypP9YXP-OGy4cdrc-RJ2rkQgcFJWhY-ZqXXE8PHQnf76NIVqrKS4KHHlDkspgpqhQLjey414zui4cKIYqRmiaNA1GXf3eOQ5rP6d8NOS68QJRxiQWLlpB7NuhBcPsIjBW-MYdUTTQbgRJg=w1158-h869-no?authuser=0)

Pinout: 
![image](https://user-images.githubusercontent.com/67884995/174512733-320b3090-c7c9-4b96-a728-2ff57a1596a4.png)

* RXI - VOL_R A
* TXO - VOL_R B
* 2 - VOL-L A
* 3 - VOL-L B 
* 4 - BT_ST
* 5 - BT_A
* 6 - BT_B
* 7 - BT_C
* 8 - BT_D
* 9 - FX_L
* 10 - FX_R

After everything is glued in and soldered, I put on the vinyl skin that was printed so the controller would look nice. With this being added, I can now put on the rest of the parts, which include the keycaps and the volume knobs. To finish, I put in the Micro-USB to USB-C adapter in and the controller is now complete. 

### **Firmware**
The firmware for the controller has already been released by [speedypotato](https://github.com/speedypotato) and available to [download here](https://github.com/speedypotato/Pocket-SDVX).
