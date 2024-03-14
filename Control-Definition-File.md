In order to control a given plant (like a car or and inverted pendulum) a Control Definition File must be created.

The best way to learn how to create one is just to look an existing one (in this case the purpose is to control the speed of a car):

```
general:  # the file is in yaml format. it has many sections, order is not important, but the order given here is recommended for readability
  desc: control of linear speed of a car with an accelerator and brake pedals. # purpose of the file

references:  # section to define the reference signals that comes from outside (usually defined by the user)
  - reference:   # reference definition
      name:  ref_speed  # name of the signal, must be unique among all signals, it will be used in the controls section
      value: 0.0        # initial value

sensors:     # section to define the signal that comes directly from the plant sensors
  - sensor:
      name: speed
  - sensor:
      name: acceleration

actuators:   # defines the plant actuators
  - actuator:
      name: accelerator
      min_value: 0
      max_value: 100
  - actuator:
      name: brake
      min_value: 0
      max_value: 100

parameters:  # defines all the constants (usually control gains) to be used elsewhere
  - parameter:  # this is an example of gain used in the control 'control_speed'
      name:  k_p
      value: 2.0

controls:    # defines all the control units that used
  - control:
      name:       control_speed
      reference:  ref_speed
      sensor:     speed
      definition: {type: PID, gains: [k_p, 0.0, 0.0], bounds: [-2.0, 2.0], lag: 0.2, debug: True}
      output:     ref_acceleration
  - control:
      name:       control_acceleration
      reference:  ref_acceleration
      sensor:     acceleration
      definition: {type: IncrementalPID, gains: [0.2, 0.2, 0.2], bounds: [-10, 10], debug: False}
      output:     desired_acceleration
  - control:
      name:       control_accelerator
      reference:  desired_acceleration
      definition: {type: Lineal, gain: 10.0, input_bounds: [0, 10], bounds: [0, 100], debug: False}
      output:     accelerator
  - control:
      name:       control_brake
      reference:  desired_acceleration
      definition: {type: Lineal, gain: -10.0, input_bounds: [-10, 0], bounds: [0, 100]}
      output:     brake
```