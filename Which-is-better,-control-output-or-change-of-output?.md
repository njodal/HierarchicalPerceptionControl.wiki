The most general form of control law is:

$$
o = f(p, r)
$$

where p is the perceived value (the one to control), r the reference value, and o the output that will affect the next value of p.

The purpose of this article is discuss whether a law of the following type is better than the above one:

$$
\Delta o = f(p, r)
$$

Notes:

* in real case scenarios the o variable has two types of constraints:
  * min and max values
     * ex: in car the accelerator pedal must be contrainted from 0 to 100
  * the rate of change
     * ex: in the above example it is not physically possible to go from 0 to 100 immediately

# Example with a proportional law

For example a simple proportional law:

$$
\Delta o = K(r - p)
$$

$$
o_(i+1) = o(i) + K(r - p(i))
$$

assuming a simple plant model:

$$
p(i+1) = p(i) + (o(i) + D)dt
$$

where D is an outside disturbance (ex: an slope in the car path) and dt the time at which the applied.

$$
p(i+1) = p(i) + (o(i-1) + K(r - p(i-1)) + D)dt = p(i) - K * dt * p(i-1) + o(i-1)dt + K(r + D)dt
$$

Assuming r and D fixed, p(0) = 0 and

$$
X = K(r + D)dt
$$

$$
p(2) = X
$$

$$
o(2) = Kr
$$

$$
p(3) = X + X = 2X
$$

$$ 
o(3) = Kr + K(r - X)dt = K(r + rdt - Xdt)
$$




