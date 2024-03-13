# Controls speed with two pedals

Let's start with a very simple car, one that only has two pedals: accelerator and brake.

The problem consists on keep the car's speed as close as possible to a given reference speed (which can be changed externally) moving the two pedals. 

This can be done with the following hierarchy of controls:

* Speed Controller
  * it's the highest one, in charge of controlling the speed.
  * the input is the perceived speed and the reference speed, the output is the acceleration.
* Accelerator Pedal
  * receive the accelerator from the upper controller and move the accelerator pedal
* Brake Pedal
  * same with the brake pedal

To view how the process react see:

`python view_car_speed.py`

To use different kind of controllers add a parameter one of the hiearchies defined in directory cars (like simple_speed_control.yaml or fuzzy_speed_control.yaml):

`python view_car_speed.py simple_speed_control.yaml`



