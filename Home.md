This framework provides a Domain Specific Language to easily create a set of controllers to control a plant (usually a robot), without the need of programming in Python.

It follows the [Perceptual Control Theory](https://en.wikipedia.org/wiki/Perceptual_control_theory) (aka [[PCT]]) so the controllers are arranged in a hierarchy in a YAML file known as the [[Control Definition File]] (ex: [Inverted Pendulum Control](https://github.com/njodal/HierarchicalPerceptionControl/blob/master/car_pole_control/pct_cart_pole_at_angle.yaml)).

Some of the examples that comes built in are:

* [[CartPole]]
  * contains many examples of control an Inverted Pendulum
* [[CarControl]]
  * control a simple model of a car


# Other

[[Playgrounds]]





The intended use is to define all the controllers needed to control a given plant (like an [[Inverted Pendulum Control]]) in a declarative way (without need to programming anything in Python) 

Following the PCT, a plant can be controlled by a hierarchy of [[Control Units]]. In this framework the hierarchy is defined in a declarative way in an YAML file (like [Inverted Pendulum Control](https://github.com/njodal/HierarchicalPerceptionControl/blob/master/car_pole_control/pct_cart_pole_at_angle.yaml)), so no Python programming is needed. See [[Control Definition File]].

# Examples

## Gymnasium Classical Control Samples
[[Gymnasium]] provides a simulation environment [here](https://gymnasium.farama.org/environments/classic_control/) for a set of classical control examples. Some of them:

* [[CartPole]]

## Other Playgrounds
This [playground](http://janismac.github.io/ControlChallenges/?utm_source=weekly_robotics&utm_medium=newsletter&utm_campaign=weekly-robotics-267) provides a set of examples (pendulum, cruise control, steering control, etc.) to be controlled with a JS code. 

## Other Control Examples

* [[CarControl]]


