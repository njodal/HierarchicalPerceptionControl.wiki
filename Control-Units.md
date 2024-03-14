This framework comes with a set of Control Units, but all have a set of common parameters:

* name
  * useful for debugging
* min_error
  * do not react to errors less than this value (absolute)
  * default: 0.0
* bounds
  * min and max value for output
  * default: no constraint
* max_change
  * max allowed change in output in each cycle
  * default: no constraint
* lag
  * expected plant lag, useful to predict next output in certain kind of control units
* debug
  * prints values

# PID
This is probably the most used control unit. There are many variation, the one implemented here are:

## PID
It has three gains:
* P: proportional
* I: integrative
* D: derivative


