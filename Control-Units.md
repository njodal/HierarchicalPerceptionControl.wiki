A Control Unit in this framework is an artifact whose mission is, given a Reference signal and a Perception signal, send an Output signal in order to try the Perception signal be equal to the Reference one:

$$output = f(reference, perception)$$

# Definition

The control is defined in the [[Control Definition File]] using these parameters:

```
- control:
     name:       <name of the control> 
     reference:  <name of the reference signal, can be one defined in the references section or output of another control>
     sensor:     <name of the perception signal>
     definition: <defines the parameters of the control unit, see Types of Control Unit>
     output:     <name of the output signal>
```
Example: 

```
- control:
     name:       control_speed
     reference:  ref_speed
     sensor:     speed
     definition: {type: P, gain: 2.0, bounds: [-2.0, 2.0]}
     output:     ref_acceleration
```

# Types of Control Unit

This framework comes with a set of different types of Control Units, but all have a set of common parameters:

* name
  * useful for debugging
* dt
  * default control time period 
  * default: 0.1 seconds
* min_dt
  * discard derivative of error for dt less than this
  * default: 0.0001 seconds
* bounds
  * min and max value for output, useful to avoid sending an output to the plant that is invalid or can damage the machine
  * default: no constraint
* max_change
  * max allowed change in output in each cycle, useful to avoid some abrupt changes that the plant can not perform or is undesirable (ex: producing too much acceleration to a car that is is unconfortable for its users)
  * default: no constraint
* min_error
  * do not react to errors less than this value (absolute), useful when reacting to small errors can introduce same inestability
  * default: 0.0
* lag
  * expected plant lag, useful to predict next output in certain kind of control units
* debug
  * prints values

## Proportional 
This is probably the most used type of control unit. There are many variation, the ones implemented here are:

### P
It is one of the simplest control units, the output it's just a proportional value of the error:

$$output = P*error$$ 

So the only additional parameter is P.

Example: 

```
- control:
     name:       control_speed
     reference:  ref_speed
     sensor:     speed
     definition: {type: P, gain: 2.0, bounds: [-2.0, 2.0], lag: 0.2, debug: True}
     output:     ref_acceleration
```

### PID
The formula is:

$$output = P * error + I * \sum error + D * \Delta error$$

The particular parameters are:
* gains
  * it is a list with the 3 gains (P, I, D)
* i_windup
  * max absolute value the error integral can have. useful to avoid big values that cause instability
  * default: no restriction
* integrator_length
  * max number of item to use in the integral of error (just use the last 'integrator_length' items). similar useful of i_windup
* integrator_reset
  * whether reset the integral of error when the reference changes
  * default: False 

Example:

```
  - control:
      name:       control_speed
      reference:  ref_speed
      sensor:     speed
      definition: {type: PID, gains: [k_p, 0.0, 0.0], bounds: [-2.0, 2.0], lag: 0.2, debug: True}
      output:     ref_acceleration
```

### Incremental PID

In this case the formula is:

$$\Delta o = I * e + P * \Delta e + D * \Delta ^2 e$$

$$\Delta e  = e_t - e_{t-1}$$

$$\Delta ^2 e = e_t - 2 * e_{t-1} + e_{t-2}$$


The idea is to react to the error, the first derivative of the error and the second one (if error is a position, then the controller react to a mix of the position, the speed and acceleration). See [here](https://d-nb.info/1208071297/34) for more details.

```
  - control:
      name:       control_speed
      reference:  ref_speed
      sensor:     speed
      definition: {type: IncrementalPID, gains: [0.1, 1.0, 0.01], bounds: [-2.0, 2.0]}
      output:     ref_acceleration
```

### PCU

Acronym of Perceptual Control Unit, it's the most used controller in the [[PCT]] community. The control law is:

$$
\Delta o = \frac{(G*e - o)}{S}
$$

Where G and S are the parameters. G is known as Gain and S as Slow factor (because slow the change in the output).

See [[Analysis of PCU controller]] for more details.


Example: 

```
- control:
     name:       control_speed
     reference:  ref_speed
     sensor:     speed
     definition: {type: PCU, g: 2.0, s:1.0, bounds: [-2.0, 2.0]}
     output:     ref_acceleration
```

## BangBang

Also known as OnOff controller, it is the simplest kind of controller: the output is just one of two values.

It is the kind of controller used in refrigerators, where the motor is running or not. See [Wikipedia](https://en.wikipedia.org/wiki/Bang%E2%80%93bang_control) for more details.

Parameters:

* below_value
  * output value when error is negative
  * default: 0
* above_value
  * output value when error is positive
  * default: 0
* hysteresis
  * range around error=0 where the output must be equal as the last time. it is useful to avoid turning on and off a motor when the error is pretty small
  * default: 0  (no hysteresis)

