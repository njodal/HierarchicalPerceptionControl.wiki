# Problem description
There is a Cart with a freely moving Pole on it. The cart moves over a rail in just one dimension:

<img width="374" alt="Screen Shot 2023-05-31 at 11 19 05 AM" src="https://github.com/njodal/HierarchicalPerceptionControl/assets/28706901/36b71212-d6ba-4bd7-b2e2-4ad29ee14704">

# Kinematic Equations

<img width="373" alt="Screen Shot 2023-05-31 at 11 22 01 AM" src="https://github.com/njodal/HierarchicalPerceptionControl/assets/28706901/e1095f14-3f3c-4173-942f-db96ebb13b9e">

Source: [Design and application of adaptive PID controller based
on asynchronous advantage actor–critic learning method](https://d-nb.info/1208071297/34)

Other sources:

* [CartPole Equations](https://sharpneat.sourceforge.io/research/cart-pole/cart-pole-equations.html) for a more in deep analysis
* [Correct equations for the dynamics of the
cart-pole system](https://coneural.org/florian/papers/05_cart_pole.pdf) seems to correct some problems in the paper above
 
# Simulations

[[Gymnasium]] provides this [environment](https://gymnasium.farama.org/environments/classic_control/cart_pole/) to simulate a Cart with a freely moving Pole in it. 

The available sensor are:
* Pole Angle
* Pole Speed
* Cart Speed
* Cart Position

And the only actuator is to apply a fixed force in one of the two directions (right or left) which will cause to move the cart.

There are many control scenarios:

# Keep the pole upright
This is the most basic scenario: just keep the pole upright regarding any perturbation.

For this case the Rupert Young's [hierarchy of Control Units](https://perceptualrobots.github.io/pct/examples.html) was followed.

Basic idea: main perception is Pole Angle must be upright, but it is not possible to directly change it given the only actuator available is Action (which applies a force to the cart), so the following hierarchy is necessary:

* to control Pole Angle change Pole Speed
* to control Pole Speed change Cart Position
* to change Cart Position change Cart Speed
* to change Cart Speed apply Action

To experiment with different gains and pole angle references, create new examples in `CarPole.test` case 'test_control_pole_angle', to run it:

`python CartPole.py test_control_pole_angle`

To play with different tunning parameters use:

`python view_cart_pole_control.py` 

## Notes
* We were able to reproduce Rupert Young experiment with the same set of gains


# Move Cart to a given place
Another, little bit more complex case, is to move the cart to a given position keeping the pole upright the whole time.

For this case a new control unit was added on top of the hierarchy:

* to move Cart to a given position change Pole Angle
* feed this Pole Angle as reference to the existing control hierarchy

To see the effect of differents parameters values use:

`python view_cart_pole_move.py`

# Control Strategies

See [[Inverted Pendulum Control Strategies]]


