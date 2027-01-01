### Well, it made sense on paper

When analysing mathematical models, we're often most interested in the behavior of solutions for some values of the dependent and independent variables.

Models that are simple enough to understand are often only even roughly realistic for some interval [0, T] of time and some set of initial values of the dependent variable. 

### Example: exponential growth, the logistic equation, and the Allee effect

The magnitude of a nonzero solution 
$$
x(t) = x_0 e^{r \, t}
$$
of $x' = r \, x$ becomes increasingly large as $t$ increases if $r > 0$.  
If we're modeling a population, that doesn't make sense for large $t$. 

---

Eventually the population will run short on space, food, patience with each other, etc. No matter what the initial condition (unless it's zero), the model eventually breaks down.

The logistic equation 
$$x' = r \, x \Bigl ( 1 - \frac x k \Bigr)
$$ 
doesn't allow unlimited growth, but is often unrealistic for very small populations. (Small relative to what?!?) 

Including the Allee effect gives an ODE 
$$
x' = r \, x \Bigl ( \frac x a - 1 \Bigr) \Bigl ( 1 - \frac x k \Bigr)
$$ 
that captures the common (but not universal) phenomenon of failure of a very small population to thrive. 

---

*However*, that model is still problematic for sufficiently small values of the dependent variable, because our ODEs need variables that lie on a continuum (so that we can use calculus), and the number of individuals in a population is a non-negative integer.

Appropriately interpreting a decline from 1.45 wombats to 1.08 wombats is a lot trickier than interpreting a decline from 745632.17 wombats to 559224.13 wombats. 

In both cases, the new value is $\frac 3 4$ the old value, but first rounding to the nearest integer and *then* computing the ratios gives 1 in the first case and 0.75 in the second case.

There's no easy fix. Modeling methods for discrete values are generally challenging. Just be cautious about interpretation.

---

## Putting on the brakes

A "good" model doesn't allow solutions with reasonable initial values to take unreasonable values in the future.  
(It helps to know *a priori* what range of values is reasonable for the scenario at hand.)

Many autonomous population models are formulated in terms of a *per capita* rate of change:  
$$
\frac {x'}{x} = g(x) \quad \qquad \Longleftrightarrow \quad \qquad x' = x \, g(x)
$$

$g(x)$ is the average (across the population) rate of change per individual, which is assumed to depend only on the total population size.

This is a "natural" way of thinking about the problem in many situations and has the mathematical advantage that zero is an equilibrium, so solutions can't escape $[0, \infty)$.

---

## Finite domain example: 1D from 2D with pigeonholes

Consider a population that can be sorted into two "bins" or "pigeonholes":  
everyone in the population is either an $x$ or a $y$, but never both.

The fraction of the total population in the "$x$" pigeonhole is
$$
p(t) = \frac {x(t)}{x(t) + y(t)}.
$$

The fraction of the total population in the "$y$" pigeonhole is
$$
\frac {y(t)}{x(t) + y(t)} = 1 - p(t).
$$

The only values of $p(t)$ relevant to the model are those in the interval $[0, 1]$.

---

### Sub-example: the replicator equation

A family of two-bin population models called the *replicator equation* have the form
$$
p' = r(p) p (1 - p) \qquad \quad \Longleftrightarrow \qquad \quad \frac {p'}{p} = r(p) (1 - p)
$$
for some function $r: [0, 1] \to [0, 1]$. 

The endpoints of the domain are both equilibria, no matter what the function $r$ is, so trajectories that start within the domain never leave it!

If the function $r$ makes sense on the entire real line, we could interpret the ODE as being defined on the full real line, but the interpretation relevant to our modelonly applies to the unit interval. 

---

## Finite time blow up

**Claim:** The function 
$$
x(t) = \frac 1 {\frac 1 {x_0} - t} = \Biggl (\frac 1 {x_0} - t \Biggr )^{-1}
$$
satisfies the IVP
$$
x' = x^2 \qquad \qquad x(0) = x_0
$$
if $x_0 \neq 0$.

$x_0 = 0$ is an equilibrium.

---

**Verify:** The Chain Rule implies that
$$
x'(t) = (-1)\Biggl (\frac 1 {x_0} - t \Biggr )^{-2} (-1) = \Biggl (\Biggl (\frac 1 {x_0} - t \Biggr )^{-1}\Biggr )^2 = x(t)^2.
$$ 
<br/>

The graph of $x(t)$ has a vertical asymptote at $\ t = \frac 1 {x_0}$.

---

## Long term behavior of solutions of 1D ODEs

We've seen that the phase line encodes all of the qualitative behavior of solutions of autonomous ODEs. 

The solution of an autonomous 1D IVP demonstrates one of the following behaviors
- it's a equilibrium
- it always increases towards an equilibrium (but never quite reaches it)
- it always increases towards $\infty$ (but never reaches it)
- it always decreases towards an equilibrium (but never quite reaches it)
- it always decreases towards $-\infty$ (but never reaches it).

The behavior of non-autonomous 1D ODEs can be much more complicated, 
but we can still design useful models with relatively simple long term behavior.

---

## Recap from last Friday: exponential growth with seasonal harvesting

We first found one particular solution of the linear, nonhomogeneous ODE
$$
x' - r \, x =  - h (1 + \cos (2 \, \pi \, t)),
$$
for positive constants $r$ and $h$, using the template
$$
x(t) = a \,\cos (2 \, \pi \, t) + b (- 2 \, \pi \sin (2 \, \pi \, t)) + c.
$$

We set
$$
x'- r \, x =  - b (4 \pi^2 + r^2 )\cos (2 \, \pi \, t) - 2 \pi (a - b \, r) \sin (2 \, \pi \, t) - c \, r
$$
equal to 
$$- h (1 + \cos (2 \, \pi \, t)) = - h - h \cos (2 \, \pi \, t),$$

---

matched coefficients, and then solved for $a, b$, and $c$, obtaining the unique solutions 
$$
\begin{aligned}
b  &= \frac h {4 \pi^2 + r^2} \\
a  &= b \, r \\
c &=  \frac h {r}.
\end{aligned}
$$

We then observed that since any multiple of $e^{r \, t}$ satisfies the homogeneous linear ODE
$$x' - r \, x = 0,$$
we can add $d \, e^{r \, t}$ to our particular solution for any choice of $d$ to obtain a new solution.

---

What do the trajectories (graphs) of these solutions look like?
- The trig terms contribute oscillations of some magnitude that depends on $r$ and $h$.
- The constant term shifts the graph of $x$ vertically.
- The exponential term (if present) cranks up the magnitude of the solution as $t$ increases.

<br/>
<br/>
<br/>
<br/>

---

![](sampleTrajsExpHarvesting.png)

---

![](slopeFieldHarvesting3trajs.png)

---

Solutions with a positive coefficient for $e^{r \, t}$ tend towards $\infty$, wiggling as they go.

Solutions with a negative coefficient for $e^{r \, t}$ tend towards $-\infty$, also wiggling.

The solution with no exponential term oscillates around a constant average forever.

Given the resemblance to our vanilla exponential growth model, we might be tempted to say that the oscillating solution is unstable.
<br/>

Let's look at some sample trajectories for the ODE obtained by changing the sign of $f(t, x)$ in our harvesting model.

In this case, the population is "inherently" declining, but individuals are seasonally injected into the population (e.g. continuous restocking of streams).

---

![](negativeHarvestingTrajs.png)

---

In this case, the exponential terms are multiples of $e^{-r \, t}$, so they approach zero as $t$ approaches $\infty$.

We might be tempted to say that the oscillating solution is stable.

We can define stability for non-constant solutions, but we need to make precise the notion that two *functions* are near each other.

Standard formulations have the rough form "A solution $x_p$ of $x' = f(t, x)$ is stable if for any initial value $x_0$ sufficiently near $x_p(0)$ the solution $x$ with domain $[0, \infty)$ of the IVP
$$
x' = f(t, x) \qquad \qquad x(0) = x_0
$$
is near $x_p$." 

However, there are many different ways of measuring the "distance" between two functions with a common domain.

---

This is well beyond the scope of this course! 

For non-autonomous ODEs, you'll just be asked to say "tends to infinity", "oscillates", etc., *not* to address stability.

---

Non-autonomous 1D ODEs can have solutions with oscillations of increasing, descreasing, or oscillating magnitude:

![width:800](resonanceBeating.png)

---
### Lunar modeling (just for fun!)

![](oldLunarPaper1.png)

---

![](oldLunarPaper2.png)
