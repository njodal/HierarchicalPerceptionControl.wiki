[[Gymnasium]] provides this [environment](https://gymnasium.farama.org/environments/classic_control/cart_pole/) to simulate a Cart with a freely moving Pole in it. 

The available sensor are:
* Pole Angle
* Pole Speed
* Cart Speed
* Cart Position

And the only actuator is to apply a fixed force in one of the two directions (right or left) which will cause to move the cart.

There are many control scenarios 


Implements Rupert Young hierarchy of Control Unit to control OpenAI Gym Cart Pole (https://perceptualrobots.github.io/pct/examples.html).

Basic idea: main perception is Pole Angle must be upright, but it is not possible to directly change it given the only actuator available is Action (which applies a force to the cart), so the following hierarchy is necessary:

* to control Pole Angle change Pole Speed
* to control Pole Speed change Cart Position
* to change Cart Position change Cart Speed
* to change Cart Speed apply Action

To experiment with different gains and pole angle references, create new examples in CarPole.test.

Run CartPole.py to test it.
