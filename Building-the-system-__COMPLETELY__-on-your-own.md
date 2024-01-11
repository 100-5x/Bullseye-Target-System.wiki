## Circuit Board
1. The longest time you have is getting the circuit board "printed."  I use JLCPCB (China based).  You have to order in qty of 5.  Upload this [file](https://github.com/100-5x/Bullseye-Target-System/blob/main/PCB%20Design/production/gerber.zip) and follow the default prompts (choose your own color though).  It will take a few weeks to arrive.
2. Order the PCB components.  You will need:
* [ESP32](https://a.co/d/ivIemI3)
* [Value Pack](https://a.co/d/e0khkVU) of resistors
* [Buck Converters](https://a.co/d/jlqySqr)
* [Pin Headers](https://a.co/d/4dtk1ZU)
* [Screw Terminals](https://a.co/d/axFoTlH)
* [Capacitors](https://a.co/d/0KUznxQ)
* [2 pos, 3 pin switch](https://www.ebay.com/itm/202853955269)
* [1k Pots](https://www.ebay.com/itm/142062831177)
* [Antennas](https://a.co/d/4RRE9yo)
* [Diode](https://www.ebay.com/itm/324737891529?var=513743438869)
## Order the motor assembly pieces
* Figure out portable power.  I prefer to use my drill battery (Dewalt style) so I use this [Dock](https://www.amazon.com/dp/B0B1G88W4R/?coliid=I3J0QTMMSUW20I&colid=1E4E2JYZZOTXX&psc=1&ref_=cm_sw_r_cp_ud_lstpd_Z3M01J18SJQQGP82QY77)
* Order some [Standoff's](https://www.amazon.com/dp/B0B1G88W4R/?coliid=I3J0QTMMSUW20I&colid=1E4E2JYZZOTXX&psc=1&ref_=cm_sw_r_cp_ud_lstpd_Z3M01J18SJQQGP82QY77) to hold the board off your backboard.
* Indoor motor, [NEMA17](https://a.co/d/5p4X9cw), outdoor -OR- larger target: [NEMA23](https://a.co/d/b1FXeJj)
* Mounting bracket [NEMA17](https://a.co/d/47IvFZn) -OR- [NEMA23](https://a.co/d/0F3H0nY)
* [Stepper Motor Driver](https://a.co/d/4BjnMHk)
## Attaching the target to the motor
* The NEMA 17 has a 5mm shaft.  The NEMA23 has an 8mm shaft.  Choose a shaft coupler: [NEMA17](https://a.co/d/0o3BHnD) OR [NEMA23](https://a.co/d/ccM2pqv) both options leave you with an 8mm coupler end.
* Get your chosen length of 8mm rod off amazon
* Choose a means to attach your crossbar to the rod.  I prefer [these](https://a.co/d/bmQOnAc)
## Target mounting
You can see where the rods are going.  Use a furring strip from Lowes, a 1x2, or whatever to attach to the down rod and the rod rail support. 

## Still with me?  Good.
When you receive the esp32, you need to load the software onto it.  
1. Download and install the [Arduino IDE](https://www.arduino.cc/en/software)
2. Follow this tutorial to [Install the ESP32 software into the Arduino IDE](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)
3. Download this [file](https://github.com/100-5x/Bullseye-Target-System/blob/main/TTS_stand_work/TTS_stand_work.ino)
4. open it with the Arduino IDE, and upload it to the micro controller.  
5. If all goes well, when the software uploads, you should see a new Wifi Hotspot "Target.Wifi" with it still plugged into your computer.

Solder the components to the board, then wire the Motor to the motor driver (There will be an attached diagram in your motor packaging).  Connect the circuit board to the motor driver matching PUL+, PUL-, DIR+, DIR- on the two components
Supply 12-24v of power to both the motor driver and the circuit board. I like to use these [lever connector](https://a.co/d/1ALd4M6) but they're not required.  You can join the wires or put them together however you want.