Welcome to the Bullseye-Target-System wiki!

There are three different modes to my system.  Basic, Stepper Motor, External Relay. All require the same power in:

Powering the PCB: Most anything from 9-24v DC will work.  For portability, I use a Dewalt battery with a [Dock ~$10 on Amazon](https://www.amazon.com/Battery-Converter-Replacement-Compatible-Connector/dp/B08S6ZHT87/ref=sr_1_6?crid=2GR65H8BOTVJE&keywords=dewalt+battery+cradle&qid=1661265279&sprefix=dewalt+battery+cradle%2Caps%2C107&sr=8-6). See the image below! I've also used a [CCTV Power Pack ~$30 on Amazon]( https://www.amazon.com/TalentCell-Rechargeable-12000mAh-Multi-led-indicator/dp/B00ME3ZH7C/ref=sr_1_5?crid=32E4204WXPKGJ&keywords=12v+power+pack&qid=1661265086&sprefix=12v+power+pack%2Caps%2C181&sr=8-5).  Others have a more stationary target and use an old lawn mower 12v battery.

If you use Milwaukee cordless tools, [See this](https://a.co/d/0fXHSV7G) instead.  You get the idea.



## Pneumatic / Actuator Use
The easiset setup would be to use a solenoid with a pneumatic actuator, as it generally has "automatic return."  It also helps that air pressure can adjust the travel speed.  Simply hook up INPUT Power, and the solenoid to OUT PWR.  When the device receives the commands from the BusllseyeMatch app, it will enable the OUT PWR blocks and run your system.  The voltage in is the voltage out.  Beware! 

## Stepper Motor Use
You will need to supply constant power to both the board and the stepper motor driver at the same time.  A stepper motor does not have a "home" position, the target will need to be facing you when you power it up.  It will always return to the position it is in on power-up. I would recommend you use 20 AWG solid wire.  Anything from 18-22 AWG will work. 

1. You need to connect DIR +/- on the circuit board to DIR +/- on the Stepper Motor Driver (see below).
1. You need to connect PUL +/- on the circuit board to PUL +/- on the Stepper Motor Driver (see below).
1. ENA can be left alone.
2. Plug the 4 wires from the stepper motor into the stepper motor driver.  See color sequence below.
2. Set the Stepper Motor Driver to 4 microsteps [800 pulserev] (SW1 switch ON, all others off).
3. Supply 9-24v to both the stepper motor driver and the board itself in input +/-.
4. The circuit board has two potentiometers on it.  It will allow you to fine tune to the turn angle and the speed.  

Amazon List for supplies needed: [Bullseye TTS List](https://www.amazon.com/hz/wishlist/ls/1E4E2JYZZOTXX?ref_=wl_share). The list uses a NEMA 23 motor.  Depending on your needs, there are other options.  Stepper motors come in variety of sizes (NEMA 17, NEMA 23, NEMA 34, etc) and holding torque ( 1.2Nm, 2.4Nm, etc).  Any 4 wire, 1.8 deg. step angle(200 steps/rev) will work.  If you are building this for outdoor use in higher wind areas, use a larger motor. Larger motor has more power (strength), but comes at a cost (weight, power drain on battery).

For our indoor league, we use [NEMA 17](https://www.amazon.com/dp/B07TQS9ZL1/ref=sspa_dk_detail_4?psc=1&pd_rd_i=B07TQS9ZL1&pd_rd_w=fM9AV&content-id=amzn1.sym.f734d1a2-0bf9-4a26-ad34-2e1b969a5a75&pf_rd_p=f734d1a2-0bf9-4a26-ad34-2e1b969a5a75&pf_rd_r=K836GPED84B11Y09MNFF&pd_rd_wg=PSyUL&pd_rd_r=cfd1709c-84ca-4fd3-8af1-d63c1deaf0fc&s=hi&sp_csd=d2lkZ2V0TmFtZT1zcF9kZXRhaWw) (smaller, lighter motor). And it's matching [mounting](https://a.co/d/01FdAErU) bracket as well. 

For higher wind areas, others have used this: (https://a.co/d/03fc1spV).  

![](https://github.com/100-5x/Bullseye-Target-System/raw/main/photos/rangeUSA.jpeg)

Tip: If you use the stepper motor driver from the list above, set the first switch to "ON" for 800 micro steps as a starting point.  There are adjustments on the board for speed and rotation.

Tip 2: If you use the above motor wiring is as follows:
> * Black goes into A+
> * Green goes into A-
> * Red goes into B+
> * Blue into B-

Tip 3: To find the pairs of wires for _a different_ stepper motor, read this [tutorial](https://vslot-poland.com/stepper-motor-connection).

## External Relay
I wanted this to be as configurable as possible, so I added in a 3P Terminal block  (on the bottom of the board) that supplies 5v +/- with a signal switch to allow someone to use an external relay module to make it more customized / extended.  When the system receives the "edge" command from the app, the SIG port goes "HIGH" and "face" the signal port is LOW (HIGH level trigger).  The DC +/-, as part of the three pin screw terminal, goes to the respective +/- on the relay module.  SIG => Trigger. It might also be labeled as IN.  Watch humidity and time.  **Eventually**, the contact points will stick.  But they're inexpensive.  If you're at the range, give the relay a little tap and it'll free up.  Replace when you can.

[Amazon Relay](https://www.amazon.com/Channel-Module-Trigger-Optocoupler-Arduino/dp/B079FJSYGY/ref=sr_1_5?crid=1ONCBZ8SLIBRX&keywords=1+channel+5v+relay+module+with+high%2Flow+level+trigger&qid=1683825780&sprefix=5v+high+trigger+%2Caps%2C128&sr=8-5)

IF you're switching AC power, a [Solid State Relay](https://www.amazon.com/Module-1-Channel-Trigger-250VAC-Output/dp/B07PDZ975K/ref=sr_1_6?crid=YXC3IHR7Z2GN&keywords=Solid+State+Relay+High&qid=1680115001&sprefix=solid+state+relay+high%2Caps%2C143&sr=8-6) will work much better (no mechanical parts) and last longer.  
