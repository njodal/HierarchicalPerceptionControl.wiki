A Control Unit in this framework is an artifact whose mission is, given a Reference signal and a Perception signal, send an Output signal in order to try the Perception signal be equal to the Reference one:

`output = f(reference, perception)`

This framework comes with a set of different types of Control Units, but all have a set of common parameters:

* name
  * useful for debugging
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

# PID
This is probably the most used control unit. There are many variation, the ones implemented here are:

## P
It is the simplest control unit, the output it's just a proportional value of the error:
`output = P*error` 

## PID
The formula is:

`output = P*error + I*integral(error) + D*derivative(error)`

It has three gains:
* P: proportional
* I: integrative
* D: derivative


