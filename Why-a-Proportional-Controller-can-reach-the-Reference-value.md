Suppose a Proportional Controller:

```
e = r - p
o = K*e
```

Where:
* p: perceived value
* r: reference value
* o: output value
* K: proportional constant

and a simple rule (based on acceleration) to obtain the following p after obtaining o:

```
p(i+1) = p(i) + (o(i) + D)*dt
```

Where:
* D: a disturbance found in the environment (ex: counter wind in a car)
* dt: time at which each o is calculated

Suppose that r and D remains constant, so taking both equations:

```
p(i+1) = p(i) + (K*(r - p(i) + D)*dt
p(i+1) = (1 - K*r*dt)*p(i) + (r + D)*K*dt

```

