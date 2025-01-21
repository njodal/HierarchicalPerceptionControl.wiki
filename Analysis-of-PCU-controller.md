PCU is an acronym of Perceptual Control Unit, it's the most used controller in the [[PCT]] community. The control law is:

$$
\Delta o = \frac{(Ge - o)}{S}
$$

Where G and S are the parameters. G is known as Gain and S as Slow factor (because slow the change in the output).

According to Rupert Young the relationship between G and S is:

* if G < S then p will meet r without overshooting. The bigger S the time to meet will be longer
* if G/2 < S then p will meet r but with overshooting
* else the controller will produce bigger and bigger oscillations

# Stable state

In the stable state:

$$
\Delta o = 0
$$

so:

$$
\frac{(Ge - o)}{S} = 0
$$

$$
Ge - o = 0
$$

$$
G(r - p) = o
$$

if a simple model is assumed:

$$
p = o + d
$$

then:

$$
G(r - o - d) = o
$$

$$
G(r - d) = (1 + G)o
$$

$$
\frac{G(r - d)}{1 + G} = o
$$

and:

$$
p = \frac{G(r - d)}{1 + G} + d = \frac{G(r - d) + (1 + G)d}{1 + G} = \frac{Gr - Gd + d + Gd}{1 + G} = \frac{Gr + d}{1 + G} 
$$

and:

$$
e = r - p = r - \frac{Gr + d}{1 + G} = \frac{(1 + G)r - Gr - d}{1 + G} = \frac{r - d}{1 + G}
$$

so the only way to obtain $e = 0$ is with $r = d$.

in case the model is a little more sophisticated:

$$
\Delta p = o + d
$$

the stable state is:

$$
\Delta p = 0 = o + d
$$

so 

$$ 
o = - d
$$

then
 
$$
G(r - p) = o = -d
$$

$$
p = \frac{Gr + d}{G}
$$

$$
e = r - p = r - \frac{Gr + d}{G} = \frac{d}{G}
$$

So the bigger G the error will be smallest, but anyway never be 0.




