# RC TANK

### Created By: The Matter Forge
#### PROJECT PERIOD: 06/2022 - 12/2022

<img src="photos/showcase.jpg" width="50%">

## Overview

This is a tank style robot that is controlled with an RC link Custom designed and printed in PETG. 

This was one of my first projects when I initially got into learning what kinds of things Arduino can do. It taught me a lot about designing assemblies in CAD and adjusting the holes and design tolerances to account for electronics integration. 

It was also the time when I started learning about FPV drones and how RC electronics work. 
Since I had my own 3D printer, I figured that this would be a great opportunity to test my abilities to combine what I learned with the arduino and RC drones and make something that was my own design. 

## How It Works

It uses continuous servos and the two to one gear ratio to drive to independent tank tracks. 
Its power scheme uses two separate power sources, one for the motors and one for the logic. 
It has an 18650 battery that uses a boost converter to power the ELEGOO Mega. 
Then, two 1S 85mah lipo batteries wired in series power the four servo motors driving the tank tracks. 

The control scheme for the remote was like a typical tank, which meant you would have both tracks move forward to go forward, both move back to move back, and one would move left and one would move right depending on which direction you wanted to go and visa versa. 

There Is a video on my page when it first started that shows the RC tank in action, if you were curious to see it. 

## Hardware & Components

Microcontroller / Development board:
- ELEGOO Mega

Modules:
- 4 x continuous servo motors
- Voltage Step-Up Converter
- FlySky receiver

Hardware:
- Various M3-5 hardware
- Small bearings
