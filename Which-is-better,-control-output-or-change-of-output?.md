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

# Short answer
Using the change of the output for controlling the perception is only relevant in the case of a pure Proportional Controller, it has some advantages:

* it can reach the Reference Value ([[a Proportional can't not|Why a Proportional Controller can not reach the Reference value]])

but some big disadvantages:

* very difficult to tune 
* almost impossible to avoid overreach

So short answer is: it is better to control output, not it change.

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
p_{i+1} = p_i + (o_{i-1} + K(r - p_{i-1}) + D)dt = p_i - p_{i-1}Kdt + o_{i-1}dt + (r + D)Kdt
$$

Simplifying with K=dt=1, r and D fixed:

$$
p_{i+1} = p_i + (o_{i-1} + r - p_{i-1}) + D = p_i - p_{i-1} + o_{i-1} + r + D
$$

So starting from $p_0 = 0$:

$$
p_1 = r + D
$$
$$
o_1 = 0
$$
$$
p_2 = r + D + r + D = 2r + 2D
$$
$$
o_2 = 0 + r + r + D = 2r + D
$$
$$
p_3 = 2r + 2D - r - D + 0 + r + D = 2r + 2D
$$
$$
o_3 = 2r + D + r - 2r - 2D = r - D
$$
$$
p_4 = 2r + 2D - 2r - 2D + 2r + D + r + D = 3r + 2D 
$$
$$
o_4 = r - D + r - 2r - 2D = -3D
$$
$$
p_5 = 3r + 2D -2r - 2D + r - D + r + D = 3r  
$$
$$
o_5 = -3D + r - 3r - 2D = -2r - 3D
$$
$$
p_6 = 3r - 3r - 2D - 3D + r + D = r - 4D  
$$
$$
o_6 = -2r - 3D + r - 3r = -4r - 3D
$$
$$
p_7 = r -4D - 3r -2r - 3D + r + D = -3r - 6D 
$$
$$
o_7 = -4r - 3D + r - r + 4D = -4r + D 
$$

so:

$$
p_i = f_r(i)r + f_d(i)D
$$

where:

$$
f_r = (1, 2, 2, 3, 1, -3)
$$

$$
f_d = (1, 2, 2, 2, 0, -4)
$$

Conclusion: I don't know

## Long version
Assuming r and D fixed, p(0) = 0 and

$$
X = (r + D)Kdt
$$

$$
p_1 = 0 + (0 + D)dt = Ddt
$$

$$
o_1 = Kr
$$

$$
p_2 = Ddt + (Kr + D)dt = (Kr + 2D)dt
$$

$$
o_2 = Kr + K(r - Ddt) = 2Kr - DKdt
$$

$$
p_3 = p_2 + (o_2 + D)dt = rKdt + 2Ddt + 2rKdt - DKdt^2 + Ddt = 3rKdt + 3Ddt - DKdt^2 = (3rK + 3D - DKdt)dt
$$

$$ 
o_3 = o_2 + K(r - p_2) = 2Kr - DKdt + Kr - (Kr + 2D)Kdt = 3rK - (Kr + 3D)Kdt
$$

$$
p_4 = p_3 + (o_3 + D)dt = 3rKdt + 3Ddt - DKdt^2 + 3Krdt - (Kr + 3D)Kdt^2 + Ddt = (6rK + 4D - (Kr + 4D)Kdt)dt 
$$

$$
o_4 = o_3 + K(r - p_3) = 3Kr - (Kr + 3D)Kdt + Kr - (3rKdt + 3Ddt - DKdt^2)K = 4rK - (4rK + 6D - DKdt)Kdt 
$$




