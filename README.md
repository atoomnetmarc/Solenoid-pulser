# Status

Prototype. The circuit works on a breadboard, but has not been made into a PCB.

# Ding!?

This circuit makes a solenoid strike a reception desk bell to produce a ding sound.

It charges a 2200uF capacitor through a 100 ohm resistor and pulses a 12V JF-0530B solenoid for about 15ms with an NE555 timer chip. The NE555 is configured as a non-retriggerable one-shot timer, so the length of the trigger pulse does not matter. The 100 ohm resistor limits triggering to a maximum of once per second.

Add a 6mm bushing to the solenoid axle to shorten its throw.

![](Kicad/Solenoid%20pulser-render.jpg)
![](3d/Bell%20holder.png)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)