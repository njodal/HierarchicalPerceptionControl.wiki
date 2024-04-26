Suppose a variable p that changes over time. It is said is under control if it's value remains as close as possible to a given value r:

$$
p \approx r
$$

For example, if p is the speed (v) of a car and r is the reference speed the drive want to maintain, a good example of control is:

<img width="585" alt="Screen Shot 2024-04-26 at 12 08 39 PM" src="https://github.com/njodal/HierarchicalPerceptionControl/assets/28706901/107a7ae3-504c-48e6-84fe-3780954ba2c3">


see that at the start the reference is set to 5 and current speed is 0, but after that the speed starts approximate the reference in a slow but clear pathway (it takes approx 5 seconds).

The purpose of this article is to detail, just looking at the above graph, the signs of a good (or bad) control.

# Signs of good control

1. p actually match r
2. it did not take too much

# Signs of bad control

1. p runs out of bounds
2. p never comes close to r
3. p oscillate around r 
4. p overrun r (sometimes this is bad, but not always)

# How to quantify the quality of control

If it is possible to define a formula that measure the quality of control, some learning strategies can be applied in order to automatically adjust the controller parameters.

Given p and r both changes, seems better to measure the error instead:

$$
e = r - p
$$

a first approach to quantify the quality of control is:

$$
\sum_{0}^{n} |e| 
$$

where min values represent better control.


so the new criteria must be (assuming r remains unchanged):

1. e is smaller over time (good):

$$
|e| \to 0
$$

2. e converge quickly to 0 (good):

$$
\sum |e| 
$$
