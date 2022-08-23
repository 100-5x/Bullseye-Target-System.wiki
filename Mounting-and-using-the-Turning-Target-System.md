Welcome to the Bullseye-Target-System wiki!



## Basic Use
There are a few simple points.  First is power input.  7-24v input is acceptable.  The easiset setup would be to use a solenoid with a pneumatic actuator, as it generally has "automatic return."  It also helps that air pressure can adjust the travel speed.  Simply hook up INPUT Power, and the solenoid to OUTPUT PWR.  When the device receives the commands from the BusllseyeMatch app, it will enable the OUTPUT PWR blocks and run your system.  The voltage in is the voltage out.  Beware!  Cost for me to send to you: $125 (or 1k CCI Large Pistol Primers) + shipping. 

## Stepper Motor Use
You will need to supply constant power to both the board and the stepper motor driver at the same time.  You can use the trim pot to adjust the degree of turn +/- about 1/4 of a turn.  Cost: $200 + shipping

![GunRange](https://github.com/100-5x/Bullseye-Target-System/blob/main/IMG_0835.jpeg)


## External Relay
I wanted this to be as configurable as possible, so I added in a 3P Terminal block that supplies 12v +/- with a signal switch to allow someone to use an external relay module to make it more customized / extended.  When the system receives the "edge" command from the app, the SIG port goes "HIGH" and "face" the signal port is low.  Cost: $140 + shipping
