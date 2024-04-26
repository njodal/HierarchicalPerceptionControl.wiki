Suppose a Proportional Controller:

$$
e = r - p
$$

$$
o = K*e
$$

Where:
* p: perceived value
* r: reference value
* o: output value
* K: proportional constant

and a simple rule (based on acceleration) to obtain the following p after obtaining o:

$$
p(i+1) = p(i) + (o(i) + D)*dt
$$

Where:
* D: a disturbance found in the environment (ex: counter wind in a car)
* dt: time at which each o is calculated

Suppose that r and D remains constant, so taking both equations:

$$
p(i+1) = p(i) + (K * (r - p(i) + D) * dt = (1 - K * dt) * p(i) + (r + D) * K * dt
$$

Just for simplifying calculus it is possible to define:

$$
p(0) = 0
$$

$$
X = 1 - K * dt
$$

$$
Y = (r + D) * K * dt
$$

Then:

$$
p(i+1) = X*p(i) + Y
$$

Developing the equations:

$$
p(0) = 0
$$

$$
p(1) = Y
$$

$$
p(2) = X * Y + Y = Y * (X + 1)
$$


$$
p(3) = X * Y(X + 1) + Y = Y * (X^2 + X + 1)
$$

$$
p(4) = X * Y * (X^2 + X + 1) + Y = Y * (X^3 + X^2 + X + 1)
$$

In general:

$$
p(i + 1) = Y * \sum_{j=0}^{i} X^j 
$$

Given the formula:

$$
\sum_{j=0}^{i-1} X^j = \frac{1 - X^i}{1 - X}
$$

$$
p(i+1) = Y* \sum_{j=0}^{i} X^j = Y * \frac{1 - X^i}{1 - X} 
$$

One interesting corollary is X must be less than 1:

$$
|1 - K * dt| < 1
$$

so:

$$
K * dt < 1
$$

Which implies that to allow a bigger K, dt must be smaller.

Going back to the main question, in the long term it is required that p equals r, so:

$$
r = Y * \frac{1 - X^n}{1 - X} = (1 - X^n)\frac{Y}{1 - X} = (1 - X^n)\frac{(r + D) * K * dt}{K * dt} = (1 - X^n) * (r + D)  
$$

if n is big enough X^n will tend to 0, so:

$$
r \approx \frac{Y}{1 - X} \approx \frac{(r + D) * K * dt}{K * dt} \approx r + D
$$

so the only way to p tend to r is with D = 0

**QED**







