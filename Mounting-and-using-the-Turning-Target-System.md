Welcome to the Bullseye-Target-System wiki!

There are three different modes to my system.  Basic, Stepper Motor, External Relay. All require the same power in:

Powering the PCB: Most anything from 9-24v will work.  For portability, I use a Dewalt battery with a [Dock ~$10 on Amazon](https://www.amazon.com/Battery-Converter-Replacement-Compatible-Connector/dp/B08S6ZHT87/ref=sr_1_6?crid=2GR65H8BOTVJE&keywords=dewalt+battery+cradle&qid=1661265279&sprefix=dewalt+battery+cradle%2Caps%2C107&sr=8-6). See the image below! I've also used a [CCTV Power Pack ~$30 on Amazon]( https://www.amazon.com/TalentCell-Rechargeable-12000mAh-Multi-led-indicator/dp/B00ME3ZH7C/ref=sr_1_5?crid=32E4204WXPKGJ&keywords=12v+power+pack&qid=1661265086&sprefix=12v+power+pack%2Caps%2C181&sr=8-5).  Others have a more stationary target and use an old lawn mower 12v battery.

Amazon List for supplies needed: [Bullseye TTS List](https://www.amazon.com/hz/wishlist/ls/1E4E2JYZZOTXX?ref_=wl_share).  Beyond this, you just need to create a "T" frame, I used dowel rods.

## Basic Use
The easiset setup would be to use a solenoid with a pneumatic actuator, as it generally has "automatic return."  It also helps that air pressure can adjust the travel speed.  Simply hook up INPUT Power, and the solenoid to OUT PWR.  When the device receives the commands from the BusllseyeMatch app, it will enable the OUT PWR blocks and run your system.  The voltage in is the voltage out.  Beware! 

## Stepper Motor Use
You will need to supply constant power to both the board and the stepper motor driver at the same time.  You can use the trim pot to adjust the speed of the turn.  A stepper motor does not have a "home" position, the target will need to be facing you when you power it up.  It will always return to the position it is in on power-up.  The trim pot for turn angle will allow you to chose stepping up to 800 micro steps and adjust until you get the results you're looking for.  It adjusts the steps from 50 - 210. My default setup is 800 steps.  On the motor driver below, the first DIP switch is set to "On." 

You need to connect DIR +/- on the board to DIR +/- on the Stepper Motor Driver (see below).
You need to connect PUL +/- on the board to PUL +/- on the Stepper Motor Driver (see below).
ENA can be left alone.

To find the pairs of wires for your stepper motor, read this [tutorial](https://vslot-poland.com/stepper-motor-connection).

A NEMA 17 motor should work just fine ~$15: [Amazon](https://www.amazon.com/STEPPERONLINE-Stepper-Bipolar-Connector-compatible/dp/B00PNEQKC0/ref=sr_1_3?crid=1R7096GM9B81D&keywords=Nema+17+motor&qid=1661866834&sprefix=nema+17+moto%2Caps%2C162&sr=8-3)

You will need a stepper motor driver ~$10: [Amazon](https://www.amazon.com/Jusnboir-Stepper-Suitable-Engraving-Woodworking/dp/B09KN2TFXX/ref=sr_1_36?crid=1URMWLLM4MPE9&keywords=Nema+17&qid=1661866372&sprefix=nema+17%2Caps%2C196&sr=8-36)

![GunRange](https://github.com/100-5x/Bullseye-Target-System/blob/main/photos/IMG_0835.jpeg)


## External Relay
I wanted this to be as configurable as possible, so I added in a 3P Terminal block  (on the bottom of the board) that supplies 5v +/- with a signal switch to allow someone to use an external relay module to make it more customized / extended.  When the system receives the "edge" command from the app, the SIG port goes "LOW" and "face" the signal port is HIGH (low level trigger).  If you're only using the external relay option, you can power the PCB using the ESP32's MicroUSB port and a phone charger. The DC +/-, as part of the three pin screw terminal, goes to the respective +/- on the relay module.  SIG => Trigger. It might also be labeled as "IN";  See : [HiLetgo Low Trigger Relay](https://www.amazon.com/HiLetgo-Channel-optocoupler-Support-Trigger/dp/B00LW15A4W/ref=sr_1_5?crid=35KBZ88OKQG2B&keywords=low+level+relay&qid=1665619706&qu=eyJxc2MiOiIwLjAwIiwicXNhIjoiMC4wMCIsInFzcCI6IjAuMDAifQ%3D%3D&sprefix=low+level+relay%2Caps%2C89&sr=8-5) for an example LOW LEVEL trigger relay.  Watch humidity and time.  **Eventually**, the contact points will stick.  But they're inexpensive.  If you're at the range, give the relay a little tap and it'll free up.  Replace when you can.

IF you're switching AC power, a [Solid State Relay](https://www.amazon.com/Channel-Level-Solid-State-Module/dp/B07QM2D6C5/ref=sr_1_6?crid=A23QT3E8RR18&keywords=low+level+relay+SSR&qid=1665619839&sprefix=low+level+relay+ssr%2Caps%2C70&sr=8-6) will work much better (no mechanical parts) and last longer.  
