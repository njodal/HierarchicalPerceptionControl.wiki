# Controls speed with two pedals

Let's start with a very simple car, one that only has two pedals: accelerator and brake.

The problem consist on keep the car's speed as close as possible to a given reference speed (which can be changed externally) moving the two pedals. 

These can be done with a controller that, perceiving the actual speed and the reference speed, output the acceleration needed. This acceleration is given as a reference value to two new controllers, one for the accelerator pedal and another one for the brake pedal.


