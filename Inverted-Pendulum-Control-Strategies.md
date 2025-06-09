# Perceptual Control Theory based
* [Implementation of a Perceptual Controller for an Inverted Pendulum Robot](https://www.researchgate.net/publication/340134899_Implementation_of_a_Perceptual_Controller_for_an_Inverted_Pendulum_Robot)
  * it has a complete implementation (including the constants) and a comparison with an LQR controller
  * one of the conclusions is that the PCT controller behaves similarly to the LQR under normal conditions, but handles disturbances much better (in the sense that it returns to equilibrium more quickly)
  
* [Cart Pole Control using PCT](https://perceptualrobots.github.io/pct/examples.html) is an implementation from Rupert Young

* [Evolving PCT: inverted pendulum](https://www.patreon.com/posts/evolving-pct-45373120?utm_medium=post_notification_email&utm_source=post_link&utm_campaign=patron_engagement&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJyZWRpc19rZXkiOiJpbnN0YW50LWFjY2VzczplMmViNjBkMC0zNmU5LTRlNmYtYjU0Yy1jMDFlMGE3NDI3YzIifQ.y0KzNJB2t2zGensvzyOggmEtNMOR-Pg7mVRVlL2mOUM) presents how to automatically build a control system for an inverted pendulum