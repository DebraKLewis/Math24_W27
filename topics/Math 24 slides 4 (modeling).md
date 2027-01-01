## Mathematical models

The *rate of change* of the dependent variable is the first derivative of the dependent variable with respect to the independent variable. 

A "known" (conjectured) relationship between the states of a system and the rates of change of those states determines a DE with solutions describing the response of the system to changes in the quantity represented by the independent variable.

In many mathematical models using ODEs, the independent variable represents time, and the model is used to predict what will happen in the future, given the current state of the system. 

For example, we can model the growth or decline of a total population using an ODE.

---

### Per capita rate of change

Many population models are formulated in terms of a *per capita* rate of change:  
$$
\frac {x'}{x} = r(x) \quad \qquad \Longleftrightarrow \quad \qquad x' = x \, r(x).
$$

$r(x)$ is the average (across the population) rate of change per individual, which is assumed to depend only on the total population size.

We try to understand the change in the total population in terms of the changes relevant to individuals.

Zero is an equilibrium of any autonomous *per capita* model, since $\, 0 \times r(0) = 0$.

***Heads up!*** Most 1D population models ignore the specifics of reproduction.
For example, the "population size" may really be the number of reproductive age females.

*Modeling Life* has lots of good information about designing population models.

---

### Simplest population model: exponential growth and decay

The exponential model is the special case where the function $r$ is constant.

Let's look for a function $y$ whose rate of change is proportional to its current value
$$y' = r \, y, \qquad {\rm i.e.} \qquad y'(t) = r \,  y(t),$$
for some constant proportionality factor $r$.

In this example, $t$ is the independent variable and $y$ is the dependent variable, since $y$ is a function of $t$.

If we're modeling a population of size $y$, the constant $r$ may capture the combined effects of birth, death, removal, etc.

---

*Solution:* There are infinitely many solutions $y: \R \to \R$, all of the form
$$y(t) = y_0 e^{r \, t} $$
for some constant $y_0$. 

Note that 
$$y(0) = y_0 e^{0} = y_0.$$

A combination of a DE and an equation specifying the value $y_0$ of the dependent variable at a particular value $t_0$ of the independent variable is called an *initial value problem* (IVP).

("Initial value" because typically $t_0 = 0$.)

***Heads up!***If we want to know the spatial distribution of a population over time, not just the total
population size, we need a PDE with time and space as independent variables.

---

## Limitations of mathematical models

When analysing mathematical models, we're often most interested in the behavior of solutions for some values of the dependent and independent variables.


### Example: exponential growth, the logistic equation, and the Allee effect

The IVP
$$x' = r \, x \qquad \qquad x(0) = x_0$$
has the unique solution  $x: \R \to (\R \ \text{or} \ \C)
$$
x(t) = x_0 e^{r \, t}
$$
for any choices of $x_0$ and $r$ in $\R$ or $\C$. 

If $x_0$ and $r$ are both real and positive, $x(t)$ grows (and grows, and grows) as $t$ increases. 

---

## Knowing when to stop

Models that are simple enough to understand are often have plausible solutions only for some interval $[0, T]$ of time and some initial values of the dependent variable. 

A "good" model doesn't allow solutions with reasonable initial values to take unreasonable values in the future.  
(It helps to know *a priori* what range of values is reasonable for the scenario at hand.)

Many autonomous population models are formulated in terms of a *per capita* rate of change:  
$$
\frac {x'}{x} = r(x) \quad \qquad \Longleftrightarrow \quad \qquad x' = x \, r(x).
$$

$r(x)$ is the average (across the population) rate of change per individual, which is assumed to depend only on the total population size.

The exponential model is the special case where the function $r$ is constant.

Per capita rate of change is a "natural" way of describing many population problems, and has the mathematical advantage that zero is an equilibrium, so solutions can't escape $[0, \infty)$.

---

A real world population will run short on space, food, patience with each other, etc. No matter what the initial condition (unless it's zero), the exponential model eventually breaks down.

MORE ABOUT LOGISTIC MODEL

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

Interpeting the results of a model predicting a decline from 1.45 wombats to 1.08 wombats is If you're working as a consultant and predict a decline from 745632.17 wombats to 559224.13 wombats over a five year period, most people will overlook the fractions of wombats. 

In both cases, the new value is $\frac 3 4$ the old value, but first rounding to the nearest integer&mdash;fractions of wombats aren't alive&mdash;and *then* computing the ratios gives 1 in the first case and 0.75 in the second case.

There's no easy fix. Modeling methods for discrete values are generally challenging. Just be cautious about interpretation.
<br/>
<br/>

---

## Finite codomain example: 1D from 2D with pigeonholes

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


<br/>
<br/>
<br/>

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
