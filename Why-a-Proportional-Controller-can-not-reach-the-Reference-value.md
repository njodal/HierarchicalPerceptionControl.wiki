A known fact in Control Theory is a pure Proportional Controller can't achieve the Reference values (there is always some offset between the perceived and reference value). The purpose of this article is to demonstrate why this happens.

Suppose a Proportional Controller:

$$e = r - p$$

$$o = Ke$$

Where:
* p: perceived value
* r: reference value
* o: output value
* K: proportional constant

and a simple model (based on acceleration) to obtain the following p after obtaining o:

$$\Delta p = (o + D)t$$

Where:
* D: a disturbance found in the environment (ex: counter wind in a car)
* t: time at which each o is calculated

Suppose that r and D remains constant, so taking both equations:

$$\Delta p = (K(r - p) + D)t = (Kr + D - Kp)t = Y - Ktp$$

where

$$Y = (Kr + D)t$$

Then:

$$p_{i+1} = p_{i} + Y - Ktp_{i} = (1 - Kt)p_i + Y = Xp_i + Y$$

where 

$$X = 1 - Kt$$

Developing the equations:

$$p_0 = 0$$

$$p_1 = Y$$

$$p_2 = XY + Y = Y(X + 1)$$


$$p_3 = YX(X + 1) + Y = Y(X^2 + X + 1) $$

$$p_4 = XY(X^2 + X + 1) + Y = Y(X^3 + X^2 + X + 1)$$

In general:

$$p_{i + 1} = Y * \sum_{j=0}^{i} X^j $$

Given the formula:

$$\sum_{j=0}^{i-1} X^j = \frac{1 - X^i}{1 - X}$$

$$p_{i+1} = Y \sum_{j=0}^{i} X^j = Y \frac{1 - X^i}{1 - X} $$

One interesting corollary is X must be less than 1:

$$
|1 - Kt| < 1
$$

so:

$$
Kt < 1
$$

Which implies that to allow a bigger K, t must be smaller.

Going back to the main question, in the long term it is required that p equals r, so:

$$
r = Y \frac{1 - X^n}{1 - X} = (1 - X^n)\frac{Y}{1 - X} = (1 - X^n)\frac{(Kr + D)t}{Kt} = (1 - X^n)\frac{(Kr + D)}{K}
$$

if n is big enough $X^n \rightarrow 0$, so:

$$
r \approx \frac{(Kr + D)}{K}
$$

so the only way to $p \rightarrow r$ is with $D = 0$

**QED**

Another corrolary is the p will be:

$$ 
p = \frac{(Kr + D)}{K}
$$







