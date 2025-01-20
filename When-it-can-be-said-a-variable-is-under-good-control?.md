Suppose a variable p that changes over time. It is said it is under control if it's value remains as close as possible to a given value r regarding the external disturbance:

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
3. actuator (output) does not have abrupt changes

# Signs of bad control

1. p runs out of bounds
2. p never comes close to r
3. p oscillate around r 
4. p overrun r (sometimes this is bad, but not always)

# How to quantify the quality of control

If it is possible to define a formula that measure the quality of control, some learning strategies can be applied in order to automatically adjust the controller parameters.

Given p and r both changes, seems better to measure the error instead:

$$e = r - p$$

a first approach to quantify the quality of control is to run the controller n times and sum all the errors:

$$q = \sum_{i=0}^{n} |e_i| $$

where smaller values of q represent better control.

Checking the formula with the above criteria:

## Good signs
1. p actually match r
  * this means $|e| \rightarrow 0$, so the formula is ok
2. it did not take to long
  * also correct, smaller values represent the match was achieved sooner
3. actuator does not have abrupt abrupt changes
  * not taken in count with this formula

## Bad signs
1. p runs out of bounds
  * correct, the summation will be big
2. p never match r
  * correct, summation will be also big (but not that bad as in case before)
3. p oscillate around r
  * correct, given the summation is with |e| summation will be big
4. p overrun r
  * incorrect, this case is not contemplated in the formula

In summary: the formula is good enough but for the case that no overrun is allowed.

An easy way to contemplate the overrun problem is to add a penalty in case of overrun:

$$q = \sum_{i=0}^{n} G_i|e_i| $$

$$
G_i = 
\begin{cases} 
100 & \text{if } sign(e_0) \neq sign(e_i) \\
1 & \text{otherwise}
\end{cases}
$$

Anyway, there is a one case to take in count: a brief but intense overrun:

<img width="433" alt="Image" src="https://github.com/user-attachments/assets/66f5fe15-a742-4808-aa03-78d27983e3b3" />

to contemplate this case another penalty must be included



 