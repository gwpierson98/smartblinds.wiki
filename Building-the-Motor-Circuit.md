# Building the Motor Circuit
## Part 1: Start Here!

I've got to say, even though I did tons of research on the wiring and have taken a couple electrical engineering classes, I was not ready to build this circuit. The reason for that is I am a poor college student and I was trying to mail order all the parts (from China!) for this project as COVID-19 was ramping up, so everything I needed wasn't as readily available, and I had to settle for some sub-par Ace Hardware parts.

So, fair warning, DO NOT try and solder everything. Some of these parts have pins that are extremely close together, and soldering is a nightmare, especially if you don't have a nice soldering set up. Get a nice wire stripper to save your hands, and a nice crimper with some Dupont connectors to save your sanity. Make sure you are using very thin, flexible wire, I suggest CAT5. If you must solder, like on the buck converter, make sure you have a nice kit with one of those solder suckers, especially if you're a beginner. I would also suggest getting some twist on wire connectors.

You will need a 28BYJ-48 stepper motor, a DRV8825 stepper driver, an Arduino or similar board (I used a NodeMCU), an MP1584EN DC buck converter, and a power supply that you can attach wires to, along with all the tools and wire you need. I'll go over more about the blinds you should get later on, for now, you can skip them.

The reason I chose a DRV8825 driver, and not a ULN2003 (which is much easier to use) is that I noticed, while measuring the blinds to write my code, that more torque is needed when closing the blinds to prevent light from getting through. More torque means more voltage, so I had to convert my motor into a bipolar motor, therefore, I needed a bipolar stepper driver. I also liked the idea of microstepping at first, however I found I didn't need it. 

To convert a 28BYJ-48 stepper motor into a bipolar stepper motor, take off the blue casing and scratch away the center trace with a screwdriver. You'll also want to clip the red wire. 

Next, go ahead and attach the motor to the stepper driver board, and assemble the rest of the circuit (schematics below). Make sure you test the circuit and motor before continuing to the next step. 

![Schematics](https://github.com/gwpierson98/smartblinds/blob/master/schematics.png)