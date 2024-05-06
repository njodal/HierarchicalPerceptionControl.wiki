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
o_{i+1} = o_i + K(r - p_i)
$$

assuming a simple plant model:

$$
p_{i+1} = p_i + (o_i + D)dt
$$

where D is an outside disturbance (ex: an slope in the car path) and dt the time at which the applied.

$$
p_{i+1} = p_i + (o_{i-1} + K(r - p_{i-1}) + D)dt = p_i - Kp_{i-1}dt + o_{i-1}dt + K(r + D)dt
$$

Assuming r and D fixed, p(0) = 0 and

$$
X = K(r + D)dt
$$

$$
p_1 = 0
$$

$$
o_1 = Kr
$$

$$
p_2 = 0 + Krdt + Krdt + KDdt = (2r + D)Kdt
$$

$$
o_2 = Kr + K(r - 0) = 2Kr
$$

$$
p_3 = p_2 + (o_2 + D)dt = (2r + D)Kdt + 2Krdt + Ddt = (4r + D)Kdt + Ddt =  
$$

$$ 
o_3 = o_2 + K(r - p_2) = 2Kr + Kr - (2r + D)K^2dt
$$

$$
p_4 = p_3 + (o_3 + D)dt = 2X + (K(2r - X) + D)dt = 2X + 2Krdt - KXdt + Ddt = (2 - Kdt)X + (2Kr + D)dt
$$

$$
o_4 = o_3 + K(r - p_3) = K(2r - X) + K(r - 2X) = 3K(r - X)
$$




