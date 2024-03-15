The goal of this project is to implement a simple implementation of [Perceptual Control Theory](https://en.wikipedia.org/wiki/Perceptual_control_theory) (aka [[PCT]]) to be applied in the robotics field.

Following the PCT, a plant can be controlled by a hierarchy of [[Control Units]]. In this framework the hierarchy is defined in a declarative way in an YAML file (like [Inverted Pendulum Control](https://github.com/njodal/HierarchicalPerceptionControl/blob/master/car_pole_control/pct_cart_pole_at_angle.yaml)), so no any Python programming is needed. See [[Control Definition File]].

# Examples

## Gymnasium Classical Control Samples
[[Gymnasium]] provides a simulation environment [here](https://gymnasium.farama.org/environments/classic_control/) for a set of classical control examples. Some of them:

* [[CartPole]]

## Other Playgrounds
This [playground](http://janismac.github.io/ControlChallenges/?utm_source=weekly_robotics&utm_medium=newsletter&utm_campaign=weekly-robotics-267) provides a set of examples (pendulum, cruise control, steering control, etc.) to be controlled with a JS code. 

## Other Control Examples

* [[CarControl]]


