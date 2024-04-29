This framework provides a Domain Specific Language to easily create a set of controllers to control a plant (usually a robot), without the need of programming in Python.

It follows the Perceptual Control Theory (aka [[PCT]]) so the controllers are arranged in a hierarchy in a YAML file known as the [[Control Definition File]] (ex: [Inverted Pendulum Control](https://github.com/njodal/HierarchicalPerceptionControl/blob/master/car_pole_control/pct_cart_pole_at_angle.yaml)).

Some of the examples that comes built in are:

* [[CartPole]]
  * contains many examples of control an Inverted Pendulum
* [[CarControl]]
  * control a simple model of a car


# Other

[[Playgrounds]]

# Some random thoughts about control

* [[When it can be said a variable is under good control?]]
* [[Why a Proportional Controller can not reach the Reference value]]
* [[Which is better, control output or change of output?]]




