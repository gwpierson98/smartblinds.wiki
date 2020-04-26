# Building the Motor Circuit
## Part 1: Start Here!

I've got to say, even though I did tons of research on the wiring and have taken multiple electrical engineering classes, I was not ready to build this circuit. The reason for that is I am a poor college student and I was trying to mail order all the parts (from China!) for this project as COVID-19 was ramping up, so everything I needed wasn't as readily available, and I had to settle for some sub-par Ace Hardware parts.

So, fair warning, DO NOT try and solder everything. Some of these parts have pins that are extremely close together, and soldering is a nightmare, especially if you don't have a nice soldering set up. Get a nice wire stripper to save your hands, and a nice crimper with some Dupont connectors to save your sanity. Make sure you are using very thin, flexible wire. If you must solder, make sure you have a nice kit with one of those solder suckers.

You will need a bipolar stepper motor, a stepper driver, an Arduino or similar board (I used a NodeMCU), a DC buck converter, and a power supply, along with all the tools and wire you need. Also, don't forget your blinds!

To convert an average stepper motor into a bipolar stepper motor, take off the blue casing and scratch away the center trace with a screwdriver. You'll also want to clip the red wire. 

Next, go ahead and attach the motor to the stepper driver board, and assemble the circuit (schematics below). Make sure you test the circuit and motor by loading the Arduino/NodeMCU with simple code that turns the motor continuously, which is pretty common and can be found on many hobbyist websites. 

![Schematics](https://github.com/gwpierson98/smartblinds/blob/master/schematics.png)