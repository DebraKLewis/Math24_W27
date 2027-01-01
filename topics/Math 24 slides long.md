
# Differential equations

Differential equations are equations in which the unknowns are functions, and the equations depend on those functions, their derivative(s), and their argument(s). 

The input to the unknown function is called the *independent variable*, the function is called the *dependent* or *state variable*.  

If the function is vector-valued, we follow tradition and refer to each component as a distinct dependent variable.

An *ordinary differential equation* (ODE) involves only one independent variable. 

A *partial differential equation* (PDE) involves multiple independent variables.

In this class, we'll only work with ODEs.


## Mathematical models

Mathematicians study differential equations for the sake of their intrinsic appeal, but most researchers use differential equations to understand other areas of science.

In mathematical models using ODEs, time is often used as the independent variable. 

The first derivative of the dependent variable tells us the *rate of change* of the dependent variable. 

We typically use DE models to predict what will happen in the future, knowing the current state of the system. 

For example, we can model the growth or decline of a total population using an ODE.

If we want to know the spatial distribution of a population over time, not just the total
population size, we need a PDE with time and space as independent variables.




### Example: exponential growth and decay

Let's look for a function $y$ whose rate of change is proportional to its current value
$$y' = r \, y, \qquad {\rm i.e.} \qquad y'(t) = r \,  y(t),$$
for some constant proportionality factor $r$.

In this example, $t$ is the independent variable and $y$ is the dependent variable, since $y$ is a function of $t$.

If we're modeling a population of size $y$, the constant $r$ may capture the combined effects of birth, death, removal, etc.

This ODE is called a *first order* DE, because the highest derivative appearing in the equation is a first derivative.



*Solution:* There are infinitely many solutions, all of the form
$$y(t) = y_0 e^{r \, t} $$
for some constant $y_0$. 

Note that 
$$y(0) = y_0 e^{0} = y_0.$$

A combination of a DE and an equation specifying the value $y_0$ of the dependent variable at a particular value $t_0$ of the independent variable is called an *initial value problem* (IVP).

("Initial value" because typically $t_0 = 0$.)



## Reverse engineering calculus 

We can describe the function $y(t) = y_0 e^{r \, t}$ in words as  
 -multiply the input $t$ by the constant $r$, *then* 
 -exponentiate, *then* 
 -multiply by the constant $y_0$.

 You learned in calculus how to differentiate compositions, products, and rescalings of functions.

When solving ODEs, we often need to recognize our DE as the outcome of a frosh calculus-style differentiation, and run that calculation backwards to find our solution.

We'll make heavy use of the Chain Rule, Product Rule, and Quotient Rule.

The Edfinity exercise sets include optional review problems, with explanations.



### Meta-example
$$y'(x) = f(x)$$
The Fundamental Theorem of Calculus guarantees that if $F$ is an anti-derivative of $f$, then for any constant $c \in {\mathbb R}$,
$$y(x) = F(x) + c$$
satisfies $y'(x) = f(x)$.

The initial value problem
$$y'(x) = f(x) \qquad {\rm and} \qquad y(x_0) = y_0$$
for some values $x_0$ and $y_0$ has the unique solution
$$y(x) = \int_{x_0}^x f(u) du + y_0.$$


## Can we always solve ODEs?

Sorry, but **NO**.

It's relatively rare that we completely solve a DE, in the sense that we obtain a tidy explicit expression in terms of familiar functions. 

In many cases, a "closed form" expression for the answer simply doesn't exist. 

In many other situations, a closed form expression exists, but is so complicated that it we can't gain any insight from it. 

We can still ***understand*** and ***apply*** a DE, even if we can't ***solve*** it!

You'll learn to recognize when you can probably (mostly) solve an ODE, and when you should probably analyze it without trying to solve it.



We’ll work with a blend of "traditional" and "modern" (dynamical systems) techniques for analyzing ODEs. 

Very roughly speaking, *traditional* methods involve construction of exact or approximate solutions, using techniques tailored to specific families of equations. 

Traditional approaches are well suited for precise design and tuning in largely well-understood and controlled situations (e.g. engineering applications).

*Dynamical systems* techniques emphasize direct analysis and interpretation of the equation(s) themselves, no solutions required! 

Modern methods support prediction of what will (or won't) happen even in novel situations, but aren't great at predicting *when* something will happen.



*First two weeks:* Interweave traditional and dynamical systems approaches, applying them to some simple but ubiquitous families of ODEs.

*The following 5+ weeks:* Apply traditional techniques to solve various special kinds of ODEs either 
- completely,  using "reverse engineering" and/or linear algebra,
- up to some integrals that we can't or won't evaluate ("reduction to quadrature"),
- up to some algebraic equations that we won't solve (implicit solutions), or
- approximately, using either Euler's Method or power series.

*After that:* Apply dynamical systems approaches to two dimensional systems of ODEs, obtaining precise info about special IVPs and qualitative info about generic IVPs. 

*Last week of instruction:* Consider an assortment of applications, applying the techniques best suited to the scenario and the information we want to obtain.



## The first of a pair of examples:

$$x'' = 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) = 4 \, x(t) - \sin t.$$

In this example, $t$ is the independent variable and $x$ is the dependent variable, since $x$ is a function of $t$.
This is called a *second order* DE, because the highest derivative appearing in the equation is a second derivative.  
It's also a *linear*, *nonhomogeneous* DE. 

*Solution:* There are infinitely many solutions! 

The solutions all have the form
$$x(t) = c_1 e^{2 \, t} + c_2 e^{-2 \, t} + \frac {\sin t} 5$$
for arbitrary constants $c_1, c_2$.



*Verify:* 
$$x'(t) = c_1 (2 \, e^{2 \, t}) + c_2 (- 2 \, e^{-2 \, t}) + \frac {\cos t} 5$$
and
$$
\begin{aligned}
x''(t) &= c_1 (2 \, (2 \, e^{2 \, t})) + c_2 (-2 \, (-2 \, e^{-2 \, t})) + \left (- \frac {\sin t} 5 \right )\\
&=  4 \, c_1 e^{2 \, t} + 4 \, c_2 e^{-2 \, t} + \left (\frac 4 5 - 1 \right) \sin t \\
&= 4 \left ( c_1 \, e^{2 \, t} + c_2  \, e^{-2 \, t} + \frac {\sin t} 5 \right ) - \sin t \\
&= 4 \, x(t) - \sin t.
\end{aligned}
$$




## The second example in the pair:

$$x'' = - 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) = - 4 \, x(t) - \sin t.$$

The only difference between this example and the previous one is that we now have *negative* 4, not *positive* 4.

What are the solutions of *this* DE?

*Solution:* Once again, there are infinitely many solutions! 

The solutions all have the form
$$x(t) = c_1 \cos 2 t + c_2 \sin 2 t - \frac {\sin t} 3$$
for arbitrary constants $c_1, c_2$.



*Verify:* 
$$x'(t) = c_1 (- 2 \, \sin 2 t) + c_2 (2 \, \cos 2 t) - \frac {\cos t} 3$$
and
$$
\begin{aligned}
x''(t) &= c_1 (- 2 \, (2 \, \cos 2 t)) + c_2 (2 \, (-2 \, \sin 2 t)) - \left (- \frac {\sin t} 3 \right )\\
&= - 4 c_1 \cos 2 t - 4 c_2 \sin 2 t - \left (1 - \frac 4 3 \right ) \sin t \\
&= - 4 \left ( c_1 \cos 2 t + c_2 \sin 2 t - \frac {\sin t} 3 \right ) - \sin t \\
&= - 4 \, x(t) - \sin t.
\end{aligned}
$$
<br/>
<br/>

# Classification of ODEs

## Autonomous ODEs

An *autonomous* ODE does ***not*** depend on the independent variable (e.g. time). 

A first order autonomous ODE with dependent variable $x$ can be put in the form 
$$x' = f(x)$$
 for some function $f$.

A second order autonomous ODE can be put in the form 
$$x'' = f(x, x').
$$

An $n$-th order autonomous ODE can be put in the form 
$$
x^{(n)} = f(x, x', x'', \ldots, x^{(n - 1)}).
$$

An ODE is *nonautonomous* if it's not autonomous. 



## Linear ODEs

Linear equations are constructed by first rescaling and then summing the unknowns, and setting that sum equal to something known.

If an ODE is a *linear* equation with respect to the dependent variable and its derivatives (our unknowns), we call it a *linear ODE*.

A first order linear ODE with dependent variable $x$ and independent variable $t$ can be put in the form
$$
a_0(t) x(t) + a_1(t) x'(t) = b(t) %\qquad \qquad \qquad {\rm concise\ form:} \quad a_0 x + a_1 x' = b
$$
for some (possibly constant) functions $a_0$, $a_1$, and $b$. 

$a_0$, $a_1$, and $b$ are given. We're trying to find functions $x$ that satisfy the equation.



A $k$-th order linear ODE can be put in the form
$$
a_0(t) x(t) + a_1(t) x'(t) + \cdots a_k(t) x^{(k)} (t)= b(t).
$$
for some (possibly constant) functions $a_0, a_1, \ldots, a_k$, and $b$. 

Things can get weird if $a_k$ ever equals zero. We'll often have $a_k = 1$. 

### Homogeneous linear ODEs

If the right hand side $b$ is identically zero, the linear ODE is called *homogeneous*. 

If the function $b$ is ever nonzero, the linear ODE is *nonhomogeneous*.  

The combination of linearity with the identities
$$c + 0 = c \qquad \qquad \textsf{and} \qquad \qquad c \times 0 = 0$$
for any number $c$ will be extremely useful.


### A few first order 1D examples:

Autonomous, linear, and homogeneous: $x' = 7 \, x$ 

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  \sinh t$

Nonautonomous and nonlinear: $x' = \frac {2 \,t^4}{x^3}$


<br/>
<br/>

# First order autonomous 1D IVPs and the phase line

***Very important question***: How do the solutions of initial value problems (IVPs) change as we change the initial values, keeping the rest of the IVP unchanged?

If 
- $x' = f(x)$ and $x(0) = x_0$, and
- $y' = f(y)$ and $y(0) = y_0$, 

what relationships are there between  $x$ and $y$?

**Extremely simple example**: Exponential growth
The IVP $\ x' = r \, x$ and $\ x(0) = x_0$ has the unique solution $\ x(t) = x_0 \, e^{r \, t}$.  
The IVP $\ y' = r \, y$ and $\ y(0) = y_0$ has the unique solution $\ y(t) = y_0 \, e^{r \, t}$.  



Any two solutions of the exponential growth (or decay) model are proportional:
$$\frac {y(t)}{x(t)} = \frac {y_0}{x_0}.$$ 

 $x' = r \, x$ is autonomous, linear, and 1D. The nice properties associated to each adjective all work together to determine extremely simple relationships between the solutions. 

If $x_0 \neq 0$, that constant ratio precisely determines the solution for any initial value $y_0$. 

If $x_0 = 0$, $x(t) = 0$ for all $t$.  

If the growth factor $r$ is positive, all solutions with positive initial value increase as $t$ increases; all solutions with negative initial value decrease as $t$ increases.

The equilibrium at zero separates the real line into regions with distinct qualitative behavior of IVP solutions.

The relationships between solutions are usually more complicated than for our exponential growth example, but are still very informative.

Since the rules for autonomous ODEs don't change, certain "special" solutions remain special forever. 

These special solutions form barriers that other solutions can't cross.  

For 1D autonomous first order ODEs, the special solutions are the constant solutions.  
A constant solution of an ODE is called an *equilibrium*.

If $\ f(x_0) = 0$, then the constant function $\ x(t) x_0$ satisfies
$$
x'(t) = 0 = f(x_0).
$$

The equilibria of $\ x' = f(x)$ are the zeroes of $f$. 


## Drawing phase lines
The sign of $f(x)$ can only change when $x$ passes through a zero of $f$.  
(We're considering only continuous functions.)

The *phase line* of $\ x' = f(x)$ is an image of the real line, with 
- a solid dot at each zero of $f$ 
- a single arrowhead pointing left on each interval on which $f$ is negative
- a single arrowhead pointing right on each interval on which $f$ is positive
- an open dot at any point at which $f$ isn't defined.
<br/>
<br/>
<br/>

**Example: The logistic equation**

$$
x' = f(x) = r \, x (1 - x/k)
$$
for positive constants $r$ and $k$.

The logistic equation models population growth with finite resources.  
$k$ is called the *carrying capacity*. Let's see why.

The zeroes of $f$ are 0 and $k$.  
$f(x) < 0$ if $\ x < 0$ or $\ x > k$.  
$f(x) > 0$ if $\ 0 < x < k$.

<br/>
<br/>
<br/>
<br/>



The phase line doesn't show you exactly when a non-equilibrium solution will pass through a particular point, but it does tell you what points it will pass through and what direction it will be traveling.

As a non-equilibrium solution $x(t)$ approaches an equilibrium, it slows down, because $f(x(t))$ is approaching zero.  
$x(t)$ never quite reaches the equilibrium. It never doubles back, either.

### The phase line is your friend

When you're computing exact solutions, the phase line is a great reality check. 

Computation of explicit solutions is often a lengthy multi-stage process, and small mistakes can sneak in.  
If the solutions you compute don't behave the way the phase line says they should,  
check your work!


### Back to the logistic equation

The solution of the IVP
$$
x' = f(x) = r \, x (1 - x/k) \qquad \qquad {\sf and} \qquad \qquad x(0) = x_0
$$
is 
$$
x(t) = \frac {x_0 e^{r \, t}}{1+ \frac {x_0} k (e^{r \, t} - 1)}.
$$
Let's use the phase line to figure out what the graph of $x$ looks like.

<br/>
<br/>



# Non-autonomous ODEs

Non-autonomous ODEs depend on the independent variable. (They typically depend on the dependent variable, too.)

Intuitively,  non-autonomous ODEs are influenced by things that
- aren't determined by the dependent variable(s), and
- are explicitly known.

Since the phase line only shows information about the dependent variable, it's not an appropriate tool for non-autonomous ODEs, but... 

We can sketch solutions of first order IVPs without actually solving them!  
We use both the independent and dependent variable values, so our solution  sketches are curves in the plane, called *trajectories*.


## Slope fields

A first order ODE 
$$x'(t) = f(t, x(t))$$ 
"steers" the dependent variable $x$ as the independent variable $t$ changes. Slope fields (also known as direction fields) provide a visualization of this steering.

*Calculus reminder:* The tangent line to the graph of a differentiable function $x$ at the point $(t, x(t))$ has slope $x'(t)$. 

If we assume that $x$ satisfies $x'(t) = f(t, x(t))$, we can use that information directly without knowing $x$!

A *slope field* is a grid of short line segments.  
The segment originating at the point (t, x) has slope $f(t, x)$.



Software is used to generate slope field plots with more than a few grid points.  
There are many options available. 

We can sketch approximate solutions to an IVP by drawing curves that are tangent to each of the line segments they touch. 

Geogebra has some nice, easy to use apps that plot both the slope field and sample solution graphs. 

Here are some samples from two different Geogebra slope field apps (both linked in Canvas).

The app that allows you to plot multiple trajectories in one graph will be the most useful, but the one with fewer features might be a good starter app.



![slope field nonautonomous ODE, no trajectories shown: ](slopeFieldLinearNA0traj.png)


![slope field nonautonomous ODE, no trajectories shown: ](slopeFieldLinearNA4trajs.png)


![slope field nonautonomous ODE, no trajectories shown: ](slopeFieldxCosy1traj.png)



### Brain teaser: slope fields for autonomous ODEs

We can plot slope fields for autonomous ODEs, too.

What special features, if any, does the slope field for an autonomoous ODE $x' = f(x)$ have?



![slope field autonomous ODE: y' = cos(y)](slopeFieldCos.png)



### A sample solution: Exponential growth with seasonal harvesting

Our exponential growth model $\ x' = r \, x$ has several nice attributes: it's autonomous and linear (and hence homogeneous). 

Let's break the autonomy and homogeneity, but retaining linearity, by considering periodic harvesting:

$$
x' = r \, x -  h (1 + \cos (2 \, \pi \, t))
$$
for positive constants $r$ and $h$. 

The rate of harvesting oscillates between zero and a peak of $2\,h$. 

In traditional form for linear ODEs:
$$
x' - r \, x =  - h (1 + \cos (2 \, \pi \, t)).
$$


We'll make an informed/inspired guess at a template for a solution, and see if anything fitting that template works.

Not only is the ODE linear, but the right hand side is a linear combination of two familiar functions: 
- the constant function identically equal to one
- $\cos (2 \, \pi \, t)$.

All this linearity suggests trying using linear combinations (weighted sums) of functions when attempting to construct a solution. 

What functions should we combine?

We have a constant and a multiple of $\cos (2 \, \pi \, t)$ on the RHS of the ODE, so we'll include them.



This is a differential equation, so we'll include the derivatives of these two functions.
- The derivative of a constant function is zero.
- The derivative of $\cos (2 \, \pi \, t)$ is $\ - 2 \, \pi \sin (2 \, \pi \, t)$.

We'll try the template
$$
x(t) = a \,\cos (2 \, \pi \, t) + b (- 2 \, \pi \sin (2 \, \pi \, t)) + c
$$
and see if there are values of $a, b, c$ such that $x$ is a solution.

$$
x'- r \, x =  - b (4 \pi^2 + r^2 )\cos (2 \, \pi \, t) - 2 \pi (a - b \, r) \sin (2 \, \pi \, t) - c \, r.
$$
This equals  $- h (1 + \cos (2 \, \pi \, t)) = - h - h \cos (2 \, \pi \, t)$ if 
$$
\begin{aligned}
c \, r &=   h  \\
b (4 \pi^2 + r^2 ) &= h \\
a - b \, r &= 0.
\end{aligned}
$$


Our template has reduced a differential equation to a system of linear equations for $a, b, c$. 

These equations have the unique solution
$$
\begin{aligned}
b  &= \frac h {4 \pi^2 + r^2} \\
a  &= b \, r \\
c &=  \frac h {r}.
\end{aligned}
$$

Substituting these values into our template gives a solution
$$
x(t) = \frac h {4 \pi^2 + r^2} (r \cos (2 \, \pi \, t) - 2 \, \pi \sin (2 \, \pi \, t)) + \frac h {r}
$$
of the periodic harvesting problem.



Is this the only solution of the ODE? 

***No!***

If $h$ were zero, we'd get back our homogeneous linear exponential growth model 
$$x' - r \, x = 0.$$

Any multiple of $e^{r \, t}$ satisfies that homogeneous ODE.

Since 
$$u + 0 = u$$ 
for any $u$, we can add a multiple of $e^{r \, t}$ to our template and still have a solution of the non-homogenous ODE.

That flexibility allows us to solve the associated IVP for any choice of $x(0) = x_0$.



Add $\ d \,e^{r \, t}$ to our template for $x$.
$$
x(t) = a \,\cos (2 \, \pi \, t) + b (- 2 \, \pi \sin (2 \, \pi \, t)) + c + d \,e^{r \, t}.
$$

Now set $t = 0$. 
$$
\begin{aligned}
x(0) &= a \,\cos (2 \, \pi \times 0) + b (- 2 \, \pi \sin (2 \, \pi \times 0)) + c + d \,e^{r \times 0} \\
& = a + c + d.
\end{aligned}
$$

Solving for $d$ gives
$$
d = x_0 - a - c,
$$ 
using the values of $a$ and $c$ we just derived, gives us a unique solution to the IVP.

<br/>
<br/>

# Well, it made sense on paper

When analysing mathematical models, we're often most interested in the behavior of solutions for some values of the dependent and independent variables.

Models that are simple enough to understand are often only even roughly realistic for some interval [0, T] of time and some set of initial values of the dependent variable. 

### Example: exponential growth, the logistic equation, and the Allee effect

The magnitude of a nonzero solution 
$$x(t) = x_0 e^{r \, t}
$$
of $x' = r \, x$ becomes increasingly large as $t$ increases if $r > 0$.  
If we're modeling a population, that doesn't make sense for large $t$. 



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



*However*, that model is still problematic for sufficiently small values of the dependent variable, because our ODEs need variables that lie on a continuum (so that we can use calculus), and the number of individuals in a population is a non-negative integer.

Appropriately interpreting a decline from 1.45 wombats to 1.08 wombats is a lot trickier than interpreting a decline from 745632.17 wombats to 559224.13 wombats. 

In both cases, the new value is $\frac 3 4$ the old value, but first rounding to the nearest integer and *then* computing the ratios gives 1 in the first case and 0.75 in the second case.

There's no easy fix. Modeling methods for discrete values are generally challenging. Just be cautious about interpretation.
<br/>
<br/>



## Putting on the brakes

A "good" model doesn't allow solutions with reasonable initial values to take unreasonable values in the future.  
(It helps to know *a priori* what range of values is reasonable for the scenario at hand.)

Many autonomous population models are formulated in terms of a *per capita* rate of change:  
$$
\frac {x'}{x} = g(x) \quad \qquad \Longleftrightarrow \quad \qquad x' = x \, g(x)
$$

$g(x)$ is the average (across the population) rate of change per individual, which is assumed to depend only on the total population size.

This is a "natural" way of thinking about the problem in many situations and has the mathematical advantage that zero is an equilibrium, so solutions can't escape $[0, \infty)$.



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



### Sub-example: the replicator equation

A family of two-bin population models called the *replicator equation* have the form
$$
p' = r(p) p (1 - p) \qquad \quad \Longleftrightarrow \qquad \quad \frac {p'}{p} = r(p) (1 - p)
$$
for some function $r: [0, 1] \to [0, 1]$. 

The endpoints of the domain are both equilibria, no matter what the function $r$ is, so trajectories that start within the domain never leave it!

If the function $r$ makes sense on the entire real line, we could interpret the ODE as being defined on the full real line, but the interpretation relevant to our modelonly applies to the unit interval. 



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



**Verify:** The Chain Rule implies that
$$
x'(t) = (-1)\Biggl (\frac 1 {x_0} - t \Biggr )^{-2} (-1) = \Biggl (\Biggl (\frac 1 {x_0} - t \Biggr )^{-1}\Biggr )^2 = x(t)^2.
$$ 
<br/>

The graph of $x(t)$ has a vertical asymptote at $\ t = \frac 1 {x_0}$.


<br/>
<br/>
<br/>



# Long term behavior of solutions of 1D ODEs

We've seen that the phase line encodes all of the qualitative behavior of solutions of autonomous ODEs. 

The solution of an autonomous 1D IVP demonstrates one of the following behaviors
- it's a equilibrium
- it always increases towards an equilibrium (but never quite reaches it)
- it always increases towards $\infty$ (but never reaches it)
- it always decreases towards an equilibrium (but never quite reaches it)
- it always decreases towards $-\infty$ (but never reaches it).

The behavior of non-autonomous 1D ODEs can be much more complicated, 
but we can still design useful models with relatively simple long term behavior.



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



What do the trajectories (graphs) of these solutions look like?
- The trig terms contribute oscillations of some magnitude that depends on $r$ and $h$.
- The constant term shifts the graph of $x$ vertically.
- The exponential term (if present) cranks up the magnitude of the solution as $t$ increases.


![](sampleTrajsExpHarvesting.png)



![](slopeFieldHarvesting3trajs.png)



Solutions with a positive coefficient for $e^{r \, t}$ tend towards $\infty$, wiggling as they go.

Solutions with a negative coefficient for $e^{r \, t}$ tend towards $-\infty$, also wiggling.

The solution with no exponential term oscillates around a constant average forever.

Given the resemblance to our vanilla exponential growth model, we might be tempted to say that the oscillating solution is unstable.
<br/>

Let's look at some sample trajectories for the ODE obtained by changing the sign of $f(t, x)$ in our harvesting model.

In this case, the population is "inherently" declining, but individuals are seasonally injected into the population (e.g. continuous restocking of streams).



![](negativeHarvestingTrajs.png)



In this case, the exponential terms are multiples of $e^{-r \, t}$, so they approach zero as $t$ approaches $\infty$.

We might be tempted to say that the oscillating solution is stable.

We can define stability for non-constant solutions, but we need to make precise the notion that two *functions* are near each other.

Standard formulations have the rough form "A solution $x_p$ of $x' = f(t, x)$ is stable if for any initial value $x_0$ sufficiently near $x_p(0)$ the solution $x$ with domain $[0, \infty)$ of the IVP
$$
x' = f(t, x) \qquad \qquad x(0) = x_0
$$
is near $x_p$." 

However, there are many different ways of measuring the "distance" between two functions with a common domain.



This is well beyond the scope of this course! 

For non-autonomous ODEs, you'll just be asked to say "tends to infinity", "oscillates", etc., *not* to address stability.



Non-autonomous 1D ODEs can have solutions with oscillations of increasing, descreasing, or oscillating magnitude:

![](resonanceBeating.png)



## Recap from last week: <br/> First order autonomous 1D IVPs, equilibria, and the phase line

An *autonomous* ODE does ***not*** depend on the independent variable (e.g. time). 

A first order autonomous ODE with dependent variable $x$ can be put in the form 
$$x' = f(x)$$
 for some function $f$.
  
A constant solution of an ODE is called an *equilibrium*.

If $\ f(x_0) = 0$, then the constant function $\ x(t) = x_0$ satisfies
$$
x'(t) = 0 = f(x_0).
$$
$\Longrightarrow$ the equilibria of $\ x' = f(x)$ are the zeroes of $f$.



The *phase line* of $\ x' = f(x)$ is an image of the real line, with 
- a solid dot at each zero of $f$ 
- a single arrowhead pointing left on each interval on which $f$ is negative
- a single arrowhead pointing right on each interval on which $f$ is positive
- an open dot at any point at which $f$ isn't defined.

If $f$ is a continuous function, the sign of $f(x)$ can only change when $x$ passes through a zero of $f$.  

The sign doesn't need to change, but it usually does!



<br/>
<br/>



# Stability of equilibria

An equilibrium $x_0$ is *stable* if all solutions with initial values sufficiently near $x_0$ approach $x_0$ as the dependent variable approaches $\infty$. 

An equilibrium $x_0$ is *unstable* if it isn't stable.  

### Example: the logistic equation 

The logistic equation
$$
x' =  r \, x \Bigl (1 - \frac x k\Bigr )
$$
has equilibria 0 and $k$, and phase line

<br/>

The origin is unstable.  The carrying capacity $k$ is stable. 



Representative trajectories for $r = 1$ and $k = 4$

![h:500](logisticTrajs.png)


### Another population example: the allee effect

Modify the logistic equation to model species that die out if the population is too small:  
Here "too small" means less than some value $0 < a < k$. 
$$
x' =  r \, x  \Bigl ( \frac x a - 1 \Bigr )\Bigl (1 - \frac x k\Bigr )
$$
has equilibria 0, $a$, and $k$, and phase line

<br/>
<br/>

The origin and the carrying capacity $k$ are both stable.  
The new equilibrium $a$ is unstable.  

A population initially just below $a$ will die out.
A population initially just above $a$ will thrive, eventually approaching the carrying capacity.  



Representative trajectories for $r = 1$, $a = 2$, and $k = 4$
<br/>

![h:400](alleeEffectTrajs.png)



## Determining stability from the graph of $f$

We don't need an explicit expression for the function $f$ to draw the phase line for $x' = f(x)$.

We only need to know where $f$ is positive, negative, or zero. 

The graph shown here determines an autonomous ODE with five equilibria.  
(All zeroes are shown.)

Two equilibria are stable,  
three are unstable.

![bg right h:325](sampleWigglyGraph.png)



### Example shown on previous slide:

$$
f(x) = \frac{x}{3}+\sqrt{\operatorname{abs}\left(x\right)}\sin\left(x\right)^{3}
$$
<br/>

The graph of $f$ over a larger interval:

![h:250](sampleWigglyGraphBigDomain.png)


-

## Phase lines from tangent lines at zeroes of $f$

If we know
-  the zeroes $\ x_1,\ldots, x_k$ of $f$, 
- the values of $f'(x_1),\ldots, f'(x_k)$, and
- that $f'(x_j) \neq 0$ for $j = 1, \ldots, k$,

then we can draw the phase line of $x' = f(x)$ and determine the stability of the equilibria.

If $f'(x_j) > 0$, then $f$ is **increasing** at $x_j$, and the sign of $f(x)$ changes from negative to positive as $x$ increases through $x_j$. The equilibrium $x_j$ is **unstable**.

If $f'(x_j) < 0$, then $f$ is **decreasing** at $x_j$, and the sign of $f(x)$ changes from positive to negative.  The equilibrium $x_j$ is **stable**.



### Example: 

Draw the phase line for $x' = f(x)$, where the zeroes of $f$ are $-2, 1, 3$, and
$$
f'(-2) = -3 \qquad \qquad f'(1) = 2 \qquad \qquad f'(3) = -1.
$$

<br/>
<br/>
<br/>

**Brain teaser**

Is it possible to have a differentiable function $f$, defined on the entire real line, whose only zeroes are $-2, 1, 3$, and
$$
f'(-2) = -3 \qquad \qquad f'(1) = 2 \qquad \qquad f'(3) = 1?
$$
(Same as above, but with $-1$ replaced by $1$.)

## Looking ahead: 

Using the first derivative $f'(x_0)$ to determine the stability of an equilibrium $x_0$
is often the long way round in 1D, but is extremely useful in higher dimensions. 

A vector-valued function $\mathbb{f}: \mathbb{R}^n \to \mathbb{R}^n$ determines an autonomous $n$-dimensional ODE 
$$\mathbb{x}' = \mathbb{f}(\mathbb{x}).$$ 

The equilibria of this ODE are the zeroes of $f$, as in 1D, and the definitions of stability and instability are the same.

***What's different?***

Different trajectories with initial values close to an equilibrium $x_0$ can have very different qualitative behavior! 

The linearization $Df(x_0)$ of $f$ at $x_0$ and some linear algebra will help us determine those behaviors when they're not easy to see directly from $f$ or the graph of $f$.a


## If there's time: 1D from 2D with pigeonholes

Consider a population that can be sorted into two "bins" or "pigeonholes":  
everyone in the population is either an $x$ or a $y$, but never both.

If the total population size is fixed, so that 
$$
x(t) + y(t) = P
$$ 
for some constant $P$ and all $t$, then we can express one of the subpopulations in terms of the other. E.g.
$$
y(t) = P - x(t)
$$
and reduce a pair of differential equations relating $x$ and $y$ to a single ODE involving only $x$.



## Example fragment: hawks and doves

See *Modeling Life* for the derivation  of the *replicator equation*:

![h:450](replicatorEqnML.png)



![h:600](hawk-doveML.png)


<br/>
<br/>

# Separable ODEs

A 1D ODE is *separable* if it can be put in the form
$$
x' = f(t, x) = g(t) h(x)
$$
for some functions $g, h: \{\mathbb R\} \to \{\mathbb R\}$.

We "separate" the terms depending on the independent variable from those depending on the dependent variable. 

We can then find *implicit solutions* of separable ODEs by finding and equating two anti-derivatives. 

***Heads up!***   In many situations it's more useful to directly interpret the (now algebraic) equation relating the independent and dependent variables.  
Explicitly solving for the dependent variable often results in a horrible mess.



## The "don't ask why it works, just do it!" version

Without stopping to think about whether it makes sense, multiply both sides of the ODE
$$
\frac {dx}{dt}  = g(t) h(x)
$$
by $dt$, and divide both side by $h(x)$, to obtain
$$
\frac {dx}{h(x)} = g(t) dt.
$$
Now integrate both sides, adding a constant of integration of one of the integrals:
$$
\int \frac {dx}{h(x)} = \int g(t) dt + c.
$$

If we stop here, we have an implicit solution of the ODE.



## Meta-example: 1D autonomous ODEs

An autonomous ODE $\ x' = f(x)$ is also separable. We can set $g \equiv 1$, the constant function identically equal to 1, and $h = f$.

The traditional indefinite integral notation means "an antiderivative of", regarding the antiderivative as a function of the variable of integration.

We can choose
$$
\int_0^t 1 \, du = t
$$
as our preferred anti-derivative of $g \equiv 1$.

If $m: \{\mathbb R\} \to \{\mathbb R\}$ is an anti-derivative of $\frac 1 f$, then the implicit solution is
$$
m(x) = \int \frac {dx}{f(x)} = t + c.
$$



### Sub-example: exponential growth

For this autonomous (and hence separable) ODE, $\ h(x) = f(x) = r \, x\ {}$ for some positive constant $r$.

One anti-derivative of $\ \frac 1 {f(x)} = \frac 1 {r \, x}\ {}$ is
$$
m(x) = \frac {\ln(|x|)} r.
$$
This choice of anti-derivative gives the implicit solution
$$
\frac {\ln(|x|)} r = m(x) = t + c
$$
for some arbitrary constant $c$.



In this case, we can solve for $x$. We first multiply both sides by $r$, then exponentiate:
$$
|x| = e^{\ln(|x|)} = e^{r (t + c)} = e^{r \, t}e^c.
$$
Now comes the tricky bit: We have an absolute value on the left, and an arbitrary strictly positive constant $e^c$ on the right. 
$$
|x| = e^{r \, t}e^c \qquad \quad \Longleftrightarrow x = e^c e^{r \, t}  \quad {\rm or} \quad x = \bigl (- e^c \bigr) e^{r \, t}.
$$
We can see 'bare hands' that $x \equiv 0\ {}$ is also a solution of the ODE. 

We can capture all of these possibilities by replacing $e^c$ with a new arbitrary constant $C$ that can be positive, negative, or zero.

The resulting family of explicit solutions is the by now familiar
$$
x(t) = C \, e^{r \, t}.
$$


## A non-autonomous example

$$
x' = f(t, x) = x^2 \sin t
$$
is separable, with factorization $f(t, x) = g(t) h(x)$ for
$$
g(t) = \sin t \qquad {\rm and} \qquad h(x) = x^2.
$$
$G(t) = -\cos t$ is an anti-derivative of $g$, and 

$m(x) = - x^{-1}$ is an anti-derivative of $\frac 1 {h(x)} = x^{-2}$.

The implicit solution is
$$
- x^{-1} = m(x) = G(t) + c = c - \cos t,
$$
with explicit solution
$$
x(t) = \frac 1 {\cos t - c} \qquad {\rm for} \qquad  t \neq \arccos c.
$$



## What's really going on here?

There are a few different issues to address:

Can we really multiply by $dt$?

When we integrate one side of the equation with respect to the dependent variable, and integrate the other side with respect to the independent variable, why should those integrals be equal?

Why do we need a constant of integration?

Why do we only add a constant of integration to one side of the equation?

What happens if $h(x) = 0$ for some value(s) of $x$?



***Reminder:*** Our dependent variable $x$ is really a function of the independent variable $t$. 

If we explicitly show the dependence of $x$ on $t$ in our ODE, we have
$$
\frac {dx}{dt}(t) = x'(t) = f(t, x(t)) = g(t) h(x(t)).
$$ 

Let's assume for now that $h(x)$ never equals zero. 

Dividing both sides of this equation by $h(x(t))$ gives
$$
\frac 1 {h(x(t))} \frac {dx}{dt}(t) = g(t).
$$ 
The left hand side is the product of a function of $x(t)$ and the derivative of $x$ with respect to $t$. This should bring the Chain Rule to mind.



If $m: \{\mathbb R\} \to \{\mathbb R\}$ is an antiderivative of the reciprocal of $h$, then 
$$
 \frac {d\ }{dt}m(x(t)) =  m'(x(t)) \frac {d x}{dt}(t) = \frac 1 {h(x(t))} \frac {dx}{dt}(t).
$$
If $G: \{\mathbb R\} \to \{\mathbb R\}$ is an antiderivative of $g$, then 
$$
 \frac {d\ }{dt} (m(x(t)) - G(t)) =  \frac {d\ }{dt}m(x(t)) -  \frac {dG}{dt}(t) =  \frac 1 {h(x(t))} \frac {dx}{dt}(t) - g(t).
$$
The right hand side equals zero for all $t$ if and only if the left hand side equals zero for all $t$.

We want $m \circ x - G$ to be a constant function.

Here $m \circ x$ denotes the *composition* of $m$ and $x$, i.e.
$$
(m \circ x)(t) = m(x(t)).
$$



It doesn't matter which constant function $\ m \circ x - G\ {}$ equals!  

That arbitrary constant is the lone "constant of integration" appearing in our "just do it" formulation.

To solve IVPs, we need families of solutions, not just one solution. 

***Caution!***

That arbitrary constant must be introduced at this stage
$$
m \circ x - G = c. 
$$ 
If $m$ is invertible, then we can find the explicit solution
$$
x = m^{-1} \circ (G + c), \qquad {\rm i.e.} \qquad x(t) = m^{-1}(G(t) + c).
$$

The constant should ***not*** added to $m^{-1} \circ G$.



## In case you were wondering about the factorization

$$
f(t, x) = g(t) h(x) \qquad \quad \Longleftrightarrow \qquad \quad f(t, x) = (s g(t)) \Bigl (\frac {h(x)} s \Bigr )
$$
for any nonzero constant $s$, so the factorization of $f$ is ***not*** unique. But...

$$
\int \frac {dx}{\Bigl (\frac {h(x)} s \Bigr )} =  \int \frac {s\, dx} {h(x)} = s \int \frac {dx} {h(x)}
$$
and 
$$
\int s \, g(t) dt + c = s \Biggl (\int g(t) dt + \frac c s \Biggr ).
$$
The constant of integration is arbitrary, so the implicit equation for the new factorization is just a nonzero rescaling of the old one, and has the same solutions.



## Dividing by zero

There's no problem with $\ h(x) = 0\ {}$ in $\ x' = g(t) h(x)$, but what about $\ \int \frac {dx}{h(x)}\ {}$?

### Reminder: Improper integrals.  

If $h(x) = 0$ for some values of $x$, there might (or might not) be functions $m$ such that
$$
m'(x) = \frac 1 {h(x)}
$$
whenever $h(x) \neq 0$, and
$$
\lim_{x \to x_*} h(x) \, m'(x) = 1
$$
at zeroes $x_*$ of $h$.



### Example: 
Consider 
$$
x' = 2 \, t \,x^p 
$$
for $0 < p < 1$ and $x \geq 0$.

$g(t) = 2 \, t\ {}$ has an antiderivative $\ G(t) = t^2$.

$$
m(x) = \frac {x^{1 - p}}{1 - p}
$$ 
satisfies
$$
h(x) m'(x) = x^p \, x^{-p} = 1
$$
for all $x \geq 0$.



Our implicit solution is
$$
\frac {x^{1 - p}}{1 - p} = t^2 + c.
$$
Solving for $x$ gives the explicit solution
$$
x(t) = \Bigl ((1 - p) \Bigl (t^2 + c \Bigr )\Bigr )^{\frac 1 {1 - p}} .
$$

If, say, $p = \frac 1 2$, then 
$$
x(t) = \Bigl (\frac 1 2 \Bigl (t^2 + c \Bigr ) \Bigr )^2
$$
and the associated IVP has solution
$$
x(t) = \Biggl (\frac {t^2} 2 + \sqrt{x_0} \Biggr )^2.
$$

<br/>
<br/>

# Integrating factors

A first order ODE that can be put in the form
$$
x'(t) + p(t) x(t) = f(t)
$$
for some functions $p, f: \{\mathbb R\} \to \{\mathbb R\}$ is said to be a first order *linear* ODE.

Our strategy will be to modify this equation by multiplying both sides by a function $r$, called an *integrating factor*, satisfying the autonomous ODE
$$
r' = p \, r.
$$
If we can find such a function $r$, then
$$
(r \, x)' = r \, x' + r' \, x = r \, x' + r \, p \, x = r (x' + p \, x), 
$$
where the first equality follows from the Product Rule.



It follows that if $x$ is a solution of $x' + p \, x = f$, then 
$$
(r \, x)' = r (x' + p \, x) = r \, f, 
$$
i.e. $r \, x$ is an antiderivative of $r \, f$.
<br/>

If $r(t) \neq 0$ for all $t$, we can run this relationship in reverse:  
If $m$ is an antiderivative of the product $r \, f$, then 
$$
x(t) = \frac {m(t)}{r(t)}
$$
satisfies
$$
r \, f = m' = (r \, x)' = r \, x' + r' \, x = r (x' + p \, x),
$$
and hence $\ x' + p \, x = f$.



## Solving r' = p r to find an integrating factor

If $p$ were constant, $r(t) = r_0 e^{p \, t}$ would work for any nonzero $r_0$.

Key insight: If $p$ is constant, $p \, t$ is an antiderivative of $p$.  In fact,
$$
r_0 e^{p \, t} = e^{p \, t + c} \qquad {\rm for} \qquad c = \ln r_0,
$$
so all of the possible choices of $r$ in this case are exponentials of $p$.

Let's see if that works for non-constant $p$ too:  
If $P$ is an antiderivative of $p$, then the Chain Rule implies
$$
\frac {d \ }{dt} e^{P(t)} = e^{P(t)}\frac {d P }{dt}(t) =e^{P(t)}p(t),
$$ 
so $\ r(t) = e^{P(t)} \ {}$ is an integrating factor. 
($r$ is always nonzero!) 



Now we need to find an antiderivative $m$ of $r f$. 

$x = \frac m r$ is a solution of our original ODE.

As we did with separable ODEs, we've traded solving one ODE for finding two antiderivatives, plus some algebra.  
Unlike separable ODEs, here one antiderivative builds on the other.

It's not obvious, but in the end it won't matter which of the possible antiderivatives of $p$ we choose for $P$.

<br/>
<br/>
<br/>



## A simple family of examples: 

$$
x'(t) + p(t) \, x(t) = s \, p(t)
$$
for some constant $s$, so that $f = s \, p$.

$r = e^P$ for some antiderivative $P$ of $p$, and 
$$
r\, f = e^P (s \, p) = s \Bigl (e^P \Bigr)' = s \, r'.
$$
Hence the antiderivatives of $r \, f$ all have the form $\  m = s \, r + c, \ {}$ for $c \in \{\mathbb R\}$.

We get the family of solutions 
$$
x = \frac m r = \frac {s \, r + c} r = s + \frac c r = s + c \, e^{-P}, 
$$
i.e.
$$
x(t) = s +  c \, e^{-P(t)}.
$$



### Subexample

$$
x' + 2 \, t \, x = t
$$
is a member of that convenient family, with 
$$
p(t) = 2 \, t \qquad {\rm and} \qquad  s = \frac 1 2.
$$  

If we use $P(t) = t^2$ as our antiderivative of $p$, we obtain the solutions
$$
x(t) = s + c \, e^{-P(t)} = \frac 1 2 + c\,e^{-t^2}.
$$
<br/>
<br/>
<br/>



## A mixing example
We'll first solve the linear ODE
$$
x' + \frac {2 \, x}{200 + t} = 9 \, t (1 - t)
$$
and then briefly explain the derivation of this ODE as a model of contamination of a water system. 

We will only consider $0 \leq t \leq 1$.

In this example 
$$
p(t) = \frac 2 {200 + t} \qquad {\rm and} \qquad f(t) = 9 \, t (1 - t).
$$
Since we only consider $0 \leq t \leq 1$, we can take $P(t) = 2 \, \ln(200 + t)$  
as our antiderivative of $p$. 



This choice gives 
$$
r(t) = e^{P(t)} =e^{2 \, \ln(200 + t)} = (200 + t)^2.
$$
The product
$$
(r \, f)(t) = (200 + t)^2 (9 \, t (1 - t)) =  -9 \Bigl (t^4 + 399 t^3 + 39600 t^2 - 40000 t \Bigr)
$$
has antiderivatives
$$
m(t) =  c - 9 \Bigl (\frac {t^5} 5 + \frac {399} 4 t^4 + 13200 \, t^3 - 20000 \, t^2 \Bigr) 
$$
and the solutions of the ODE are the rational functions (ratios of polynomials)
$$
x(t) = \frac {m(t)}{r(t)}.
$$
$c = 200^2 x_0 = 40000 x_0\ {}$ satisfies the IVP $\ x(0) = x_0$.



This example is a modification of [a modeling example from Paul's Online Notes](https://tutorial.math.lamar.edu/classes/de/modeling.aspx).  

$x(t)$ models the amount of some chemical in a overflowing waste pond at time $t$. 

### Modeling simplifications
Rate of change of $x$ =	(rate at which $x$ enters the pond) – (rate at which $x$ exits the pond)

Rate at which $x$ enters the field: 
(flow rate of liquid entering the pond) x (concentration of substance in liquid entering).  

Analogous for exiting.

We assume that both inflow and pond contents are "well mixed", so that the concentrations are just the ratios of the amounts of the chemical to the volumes of liquid.

### Choosing our constants
We assume that the inflow rate is 9 gallons/day and the outflow rate is 6 gallons/day.



### Resetting the clock

The original example uses a trig function to model oscillating inflow concentrations.

Here we use a polynomial, and restrict the duration of our model to the interval [0, 1]. 
(Using a polynomial for $f$ made finding the antiderivative $m$ easier.)

If we want to model several cycles, each lasting one day, we can 'reset the clock' and track the solutions with successive initial conditions:

Let $x(t; x_0)$ denote the solution at time $t$ with initial value $x(0; x_0) = x_0$. 

Given a starting value of $x_0$, the amount of the chemical in the pond after one day will be  
$x_1 = x(1; x_0)$.

After two days, the amount will be $x_2 = x(1; x_1)$. 

After $k$ days, the accumulated amount will be $x_k = x(1; x_{k - 1})$.


<br/>
<br/>

# Shortest linear algebra course *ever*:

A *real vector space* is a set $V$ equipped with two operations and a few properties.  
Elements of a vector space $V$ are called *vectors*.

- *Scalar multiplication.* Any vector $x$ in $V$ can be *rescaled* by any real number $a$. 
The rescaling $a \, x$ of $x$ by $a$ belongs to $V$, and $\ a(b \, x)= (a \, b) x$.
- *Vector addition.* Any two vectors $x$ and $y$ in $V$ can be *added* together.   
The sum $x + y$ belongs to $V$. 
- Vector addition is *commutative*: $x + y = y + x$ 
- Vector addition is *associative*: $(x + y) + w = x + (y + w)$ 
- There is a *zero vector* $z$ of $V$ such that for any $x \in V$, $x + z = x$.
- Scalar multiplication is *distributive*: for any scalars $a, b \in {\mathbb R}$, and any vectors $x$ and $y$ of $V$
$$
(a + b) x = a \, x + b \, x \qquad {\rm and} \qquad a (x + y) = a \, x + a \, y.
$$



Heads up! The number 0 is typically used to denote the zero vector $z$.

The distributive property implies that for any scalar $a$ and any vector $x$
$$
a \, z = z \qquad \quad {\rm and} \qquad \quad
0 \, x = z.
$$

A *linear combination* of two vectors $x$ and $y$ of $V$ has the form
$$
a \, x + b \, y 
$$
for some scalars $a, b \in {\mathbb R}$.

A linear combination of $n$ elements $x_1, \ldots, x_n$ of $V$ has the form
$$
a_1 \, x_1 + a_2 \, x_2 + \cdots + a_n \, x_n 
$$
for some scalars $a_1, \ldots,  a_n\in {\mathbb R}$.

A map $L: V \to W$ between vector spaces $V$ and $W$ is called *linear* if 
$$
L(a \, x + b \, y) = a \, L(x) + b \, L(y)
$$
for all $x, y \in V$ and $a, b \in {\mathbb R}$. 



## Linear equations

A *linear equation* on a vector space $V$ has the form
$$
L(x) = r
$$
for some linear map $L:  \to V$, vector $r \in V$, and unknown $x \in V$. 

A linear equation is *homogeneous* if the right hand side equals $z$, the zero vector. 

Any linear combination of solutions of the homogeneous equation $L(x) = z$ is also a solution of the homogenous equation.

If $L(x) = z$ and $L(y) = z$, then for any scalars $a, b \in {\mathbb R}$
$$
\begin{aligned}
L(a \, x + b \, y) &= a\, L(x) + b \, L(y) \\
&= a \, z + b \, z \\
&= z + z\\
&= z.
\end{aligned}
$$



## Families of solutions

We can use a solution of the corresponding homogenous equation to create a family of solutions of a non-homogenous equation from one particular solution:

If $L(x) = r$ and $L(y) = z$, then for any scalars $a, b \in {\mathbb R}$
$$
\begin{aligned}
L(a \, x + b \, y) &= a\, L(x) + b \, L(y) \\
&= a \, r + b \, z \\
&= r + z\\
&= r.
\end{aligned}
$$

More generally, if $L(x) = r$ and there are vectors $y_1\ldots, y_k$ satisfying $L(y_j) = z$  
for $j = 1, \ldots, k$,  then for any scalars $a_1, \ldots, a_k$,
$$
\begin{aligned}
L(x + a_1 y_1 + a_2 y_2 + \cdots + a_n  y_n) &= L(x) + a_1 L(y_1) + a_2 L(y_2) + \cdots + a_n  L(y_n)\\
&= r + a_1 z + a_2 z + \cdots + a_n z \\
&= r.
\end{aligned}
$$



## Differentiation is linear

Let $V$ be the set of all smooth functions $f: {\mathbb R} \to {\mathbb R}$.  
($f$ is smooth if $f$ can be differentiated arbitrarily many times.)

$V$ is a real vector space with the following operations:
- *Scalar multiplication.*  $(a \, f)(t) = a \, f(t)$.  
Evaluate the rescaled function by evaluating the function and then rescaling the output.
- *Vector addition.* $(f + g)(t) = f(t) + g(t)$.  
Evaluate the sum by evaluating each summand, then summing the outputs.

The zero $z$ is the constant function $z(t) = 0$ for all $t$.

By construction, evaluation at a point $t$ is a linear map $E_t: V \to {\mathbb R}$
$$
E_t(f) = f(t).
$$


Differentiation determines a linear map from $D: V \to V$.
$$
D(f) = f', \qquad {\rm i.e.} \qquad (D(f))(t) =\frac {df}{dt} (t).
$$

If $a, b \in {\mathbb R}$ and $f, g \in V$, then 
$$
\frac {d \ }{dt}(a \, f + b \, g)(t) = a \, \frac {df}{dt}(t) + b\, \frac {dg}{dt}(t).
$$

More concisely, 
$$
D(a \, f + b \, g) = a \, D(f) + b \, D(g).
$$

<br/>

Differentiating twice (or $n$ times) is also a linear map.
$$
D^2 (f) = D(D(f)) = (f')' = f'', \qquad {\rm i.e.} \qquad (D^2(f))(t) = \frac {d^2f}{dt^2} (t).
$$

***Jargon:*** A linear map between vector spaces of functions is often called a *linear operator*.




### Example: differentiating polynomials

Let $m_k: {\mathbb R} \to {\mathbb R}$ denote the monomial $\ m_k(t) = t^k$.

We know that
$$
m_k'(t) = k t^{k - 1} = k \, m_{k - 1}{t}, \qquad {\rm i.e.} \qquad D m_k = k \,m_{k - 1}  \qquad {\rm if} \ \ k > 0
$$
and $\ m_0' = 0.\ {}$ Hence if 
$$
p = a_k m_k + a_{k - 1} m_{k - 1} + \cdots + a_1 m_1 + a_0 m_0
$$
i.e.
$$p(t) = a_k t^k + a_{k - 1} t^{k - 1} + \cdots + a_1 t + a_0, 
$$
then 
$$
D(p) = a_k \, k \, m_{k - 1} +  a_{k - 1} (k - 1) m_{k - 1} + \cdots + a_1 m_0.
$$



## *Heads up!*   Antidifferentiation isn't quite linear

The obstacle keeping antidifferentiation from being a linear map isn't so much that it's not linear,  
but that it's not a map.

Antiderivatives aren't unique! A map needs to assign each input one output.  

If $F$ is an antiderivative of $f$ and $G$ is an antiderivative of $g$, then $a\, F + b \, G$ is an antiderivative of $a\, f + b \, g$, since linearity of differentiation implies that
$$
\begin{aligned}
\frac {d \ }{dx} (a\, F + b \, G) (x) &= \frac {d \ }{dx} (a\, F(x) + b \, G(x)) \\ 
&= a\, \frac {d F}{dx}(x) + b \, \frac {d G}{dx}(x) \\
&= a \, f(x) + b \, g(x) \\
&= (a \, f + b \, g)(x).
\end{aligned}
$$



***Side observation:***  
The non-uniqueness of antiderivatives is the reason why first integrating, then differentiating gets you back the function you started with (Fundamental Theorem of Calculus), but first differentiating, then integrating only gets you back to where you stated up to a constant.



### A simple example

Find the solution of the second order linear IVP
$$
x'' = 2 \qquad \qquad x(0) = 5.
$$
If we take $t$ as our independent variable, then one particular solution of $x'' = 2$ is $x_p(t) = t^2$, but that function doesn't satisfy the initial condition $x(0) = 5$.

Let's use the solutions of the corresponding homogenous equation to modify that function.

The homogeneous equation $y'' = 0$ has solutions $y(t) = a \, t + b$ for any constants $a, b$. 

To put this into the framework we're developing, the monomials 
$$
m_0(t) = 1 \qquad {\rm and} \qquad m_1(t) = t
$$
satisfy
$$
D^2(m_0) = m_0'' = z\qquad {\rm and} \qquad D^2 (m_1) = m_1'' = z, 
$$
where $z(t) = 0$ for all $t$ is the zero function.



The function
$$
x_p + a \, m_1 + b \, m_0 \qquad \qquad (x_p + a \, m_1 + b \, m_0) (t) = t^2 + a \, t + b
$$
satisfies the differential equation and has initial value
$$
(x_p + a \, m_1 + b \, m_0)(0) = x(0) + a \, m_1(0) + b \, m_0(0) = 0 + 0 + b,
$$
so setting $b = 5$ gives a solution of the IVP for any choice of $a$. 

We could add the extra initial condition $x'(0) = 3$. Since
$$
(x_p + a \, m_1 + b \, m_0)'(0) = x_p'(0) + a \, m_1'(0) + b \, m_0'(0) = 0 + a + 0,
$$
setting $a = 3$ gives a function 
$$
x = x_p + 3 \, m_1 + 5 \, m_0 \qquad \qquad x(t) = t^2 + 3 \, t + 5
$$
satisfying $x'' = 2$, $x(0) = 5$, and $x'(0) = 3$.



## How do integrating factors fit in with this?

On Wednesday, we worked with linear first order ODEs
$$
x'(t) + p(t) x(t) = f(t).
$$
That ODE is homogenous if $f = z$, the zero function, and non-homogeneous if $f \neq z$.  
($f$ can equal 0 for some input values without equalling the function $z$ that outputs 0 for all inputs.)

I included a constant of integration into my antiderivatives $m$, so that I was actually using the same symbol $m$ for the entire family of antiderivatives. 

If I/we just chose *one particular* antiderivative $m_p$, we'd only get one particular solution $x_p$ of the nonhomogeneous ODE. 

To find the rest of the solutions, we would solve the associated homogeneous problem
$$
x' + p \, x = z \qquad \quad {\rm i.e.} \qquad \quad x'(t) + p(t) x(t) = f(t).
$$



***Recap from Wednesday:*** 

If $P$ is an antiderivative of $p$, then $r = e^P$ is an integrating factor for the ODE.

If $m$ is an antiderivative of the product $r \, f$, then 
$$
x(t) = \frac {m(t)}{r(t)}
$$
satisfies
$$
r \, f = m' = (r \, x)' = r \, x' + r' \, x = r (x' + p \, x),
$$
and hence $\ x' + p \, x = f$.

If $f$ is the zero function $z$, then any antiderivative $m$ of 
$$
r \, f = r \, z = z
$$ 
is a constant function.  


Hence the solutions of the homogeneous problem have the form
$$
x(t) = \frac {m(t)}{r(t)} = \frac c {e^{P(t)}} = c \, e^{-P(t)}
$$ 
for some constant $c$.

To use our new jargon and notation, every solution of the first order nonhomogeneous ODE
$$
x'(t) + p(t) x(t) = f(t)
$$
is the vector sum of the particular solution and a scalar multiple of a (nonzero) solution of the associated homogeneous ODE, and hence has the form 
 $$
 x = x_p + c \, m_0,
$$
where $x_p$ is our particular solution and $m_0(t) = 1$ for all $t$ is the zero-th order monomial.



### A second order example we've seen before 
(Not covered in class on Friday - we'll revisit it next week.)

$$x'' - 4 \, x = - \sin t.$$

Let's make an educated/inspired guess of a particular solution. 

The second derivative of $\sin t$ is $-\sin t$, so plugging $\sin t$ into the left hand side gives

$$\frac {d^2 \ }{dt^2} \sin t - 4 \, \sin t  = - \sin t - 4 \, \sin t = - 5 \sin t.
$$
Close, but no cigar. 

However, since the left hand side is linear, we know without needing to redo the calculations that $\ x_p(t) = \frac 1 5 \sin t \ {}$ is a solution.

Now we need the solutions of the homogenous equation 
$$
x'' - 4 \, x = z, \qquad \quad {\rm i.e.} \qquad \quad  x'' = 4 \, x.
$$



$$
y_1(t) = e^{-2 \, t}\qquad \quad {\rm and} \qquad \quad  y_2(t) = e^{2 \, t}
$$
are two solutions of the homogeneous equation, so 
$$x = x_p + c_1 y_1 + c_2 y_2, \qquad \quad {\rm i.e.} \qquad \qquad
x(t) = \frac {\sin t} 5 + c_1 e^{-2 \, t} + c_2 e^{2 \, t} $$
is a solution for arbitrary constants $c_1, c_2$.

Are there others?

$$
x(0) = c_1 + c_2 \qquad \quad {\rm and} \qquad \quad x'(0) = \frac 1 5 + 2 (c_2 - c_1).
$$
Since we can find $c_1$ and $c_2$ satisfying those equations for any choice of $x(0)$ and $x'(0)$, the uniqueness theorem tells us that we've found all of the solutions. 

 
<br/>
<br/>

# Eigenvectors and eigenvalues

An *eigenvector* of a linear map $L: V \to V$ from a real vector space back into the same space is a nonzero vector $x$ satisfying
$$
L(x) = \lambda \, x
$$ 
for some scalar $\lambda$. $\lambda$ is called the *eigenvalue* of $L$ associated to $x$.

Any nonzero multiple of an eigenvector is also an eigenvector, with the same eigenvalue $\lambda$.

If $k \in {\mathbb N} = \{1, 2, 3, \ldots \}$, $L^k$ is the map obtained by composing $L$ with itself $k$ times:
$$
L^2(x) = L(L(x)),  \qquad L^3(x) = L(L(L(x))), \qquad {\rm etc.}
$$

If $x$ is an eigenvector of $L$ with eigenvalue $\lambda$, then $x$ is an eigenvector of $L^k$ with eigenvalue $\lambda^k$, since
$$
L^k(x) = L^{k - 1}(L(x)) = L^{k - 1}(\lambda \, x) = \lambda \, L^{k - 1} (x)
$$
and so on.



### Example: Some eigenvectors of differentiation

$x(t) = e^{r \, t}$ is an eigenvector of the differentiation operator $D$, with eigenvalue $r$,
since
$$
(D(x))(t) = x'(t) = r \,e^{r \, t} = r \, x(t).
$$

$x(t) = e^{r \, t}$ is also an eigenvector of $D^2$, now with eigenvalue $r^2$, since
$$
D^2(x) = D(D(x)) = D(r \, x) = r \, D(x) = r (r \, x) = r^2 x.
$$
<br/>

Does $D^2$ have any eigenvectors with negative eigenvalues?

$$
x_1(t) = \cos( s \, t) \qquad {\rm and} \qquad x_2(t) = \sin( s \, t)
$$ 
are eigenvectors of $D^2$, with eigenvalue $-s^2$, for any $s \in {\mathbb R}$.



$$
(D(x_1))(t) = x_1'(t) = (- s \,\sin(s \, t) ) = - s \, x_2(t)
$$
and
$$
(D(x_2))(t) = x_2'(t) = (s \,\sin(s \, t) ) = s \, x_1(t).
$$
Differentiating again gives
$$
D^2(x_1) = D(D(x_1)) = D (- s \, x_2) = - s \, D(x_2) = -s (s \, x_1) = - s^2 \, x_1
$$
and
$$
D^2(x_2) = D(D(x_2)) = D (s \, x_1) = s \, D(x_1) = s (-s \, x_2) = - s^2 \, x_2.
$$

***Foreshadowing***:  
In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]' =
\Biggl [\begin{array}{cc} 0 & - s \\ s & 0  \end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$



## Putting eigenvectors to work

Consider the homogeneous linear ODE 
$$
x'' - b \, x = 0, \qquad {\rm i.e.} \qquad D^2(x) = b \, x.
$$

If $b > 0$, set $r = \sqrt{b}.\ {}$ Then $x(t) = e^{r \, t}\ {}$ is a solution of the ODE, since
$$
x'' = r^2 \, x = b \, x.
$$
Any scalar multiple of $x$ is also a solution.

If $b < 0$, set $s = \sqrt{-b}.\ {}$ Then $x_1$ and $x_2$ are solutions of the ODE, since
$$
x_j'' = - s^2 \, x_j = - (-b) x_j = b \, x_j.
$$
for $j = 1, 2$. Any linear combination of $x_1$ and $x_2$ is also a solution.

Finally, if $b = 0$, $x(t) = v_0 t + x_0$ is a solution for any values of $x_0$ and $v_0$.



# Constant coefficient homogenous linear second order ODEs

Consider the homogeneous ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
for some constants $a, b, c \in {\mathbb R}$.

Can we use eigenvectors of differentiation to solve this ODE? 

Plugging $x(t) = e^{r \, t}$ into the left hand side of the ODE gives
$$
a \, x'' + b \, x' + c \, x = (a \, r^2 + b \, r + c) x,
$$
so $x(t) = e^{r \, t}$ is a solution if and only if
$$
a \, r^2 + b \, r + c = 0.
$$

If this  polynomial has two distinct real roots $r_1$ and $r_2$, then any linear combination
$$
x(t) = u_1 e^{r_1 \, t} + u_2 e^{r_2 \, t} 
$$ 
is a solution.



We can solve
$$
x(0) = u_1 + u_2 
\qquad {\rm and} \qquad
x'(0) = r_1 u_1 + r_2 u_2
$$
for $u_1$ and $u_2$, so the uniqueness theorem tells us these are all the solutions.

### Example

$$
x'' - 5 \, x' + 6 \, x = 0.
$$
The associated quadratic polynomial
$$
r^2 - 5 \, r + 6  = (r - 2)(r - 3)
$$
has roots $r = 2, 3$. Hence the solutions of the ODE are
$$
x(t) = u_1 e^{2 \, t} + u_2 e^{3 \, t} 
$$ 
for arbitrary constants $u_1, u_2$.



## When the polynomial has purely imaginary roots

The roots of the quadratic polynomial $a \, r^2 + b \, r + c$  are
$$
\frac {-b \pm \sqrt{b^2 - 4 \, a \, c}}{2 \, a}.
$$
The roots are purely imaginary when $b = 0$ and $a \, c > 0$. 
The roots are $\ \pm s \, i \ {}$ for $\ s = \sqrt{\frac c a}$.

In this case we have 
$$
a \, x'' + b \, x' + c \, x = a \Bigl (x'' + \frac c a  x \Bigr) = a (x'' + s^2 x),
$$
and we already know the solutions of $x'' + s^2 x = 0$.

Our solutions are
$$
x(t) = u_1 \cos( s \, t) + u_2 \sin( s \, t)
$$
for $\ s = \sqrt{\frac c a}$ and arbitrary constants $u_1$ and $u_2$.



## When the polynomial has complex roots

If $b \neq 0$ and $b^2 < 4 \, a \, c$, the roots of the quadratic polynomial are complex, with nonzero real and imaginary parts.

Let $\alpha + \beta \, i$ and $\alpha - \beta \, i$ be the complex roots. 

There are multiple ways to approach solving the homogeneous ODE in this case. 

One approach "complexifies" the context, not by making it complicated, but by using complex-valued functions and linear algebra over the complex numbers ${\mathbb C}$. 

Another approach makes use of the Product Rule and the solutions we've already found for situations with purely real and purely imaginary roots.
<br/>



Those two approaches are linked by Euler's formula for the exponential of a complex number $w = x + y \, i$
$$
e^w = e^{x + y \, i} = e^x (\cos y + i \, \sin y).
$$
Recall that the real and imaginary parts of a complex number $w$ can be expressed as linear combinations of $w$ and its complex conjugate $\overline w$.

Euler's Formula states that the real part of $e^w = e^{x + y \, i}$ is
$$
e^x \cos y = \frac {e^{x + y \, i} + e^{x - y \, i}} 2 = \frac {e^w + e^{\overline w}} 2
$$
and the imaginary part is
$$
e^x \sin y = \frac {e^{x + y \, i} - e^{x - y \, i}} {2 \, i} = \frac {e^w - e^{\overline w}} {2\, i}.
$$
<br/>
<br/>



## Approach 1. Use a complex-valued dependent variable

If you're comfortable with complex arithmetic and linear algebra, the conceptually simplest approach is to shift to complex-valued functions $w: {\mathbb R} \to {\mathbb C}$, i.e.
$$
w(t) = u(t) + i \, v(t)
$$
for some $u, v:{\mathbb R} \to {\mathbb R}$, and work on the complex vector space (the scalars are now complex numbers) of smooth functions with real input and complex output. 

Everything works as before, but... our solutions output complex numbers, and the original problem asked for real-valued solutions.

Linearity to the rescue! Since the real and imaginary parts of the solutions are real-valued functions that can be expressed as complex linear combinations of the complex-valued solutions, those real and imaginary parts are also solutions of the ODE.

This is the approach used in *Notes on DiffyQs* and *Boyce & DiPrima*. 



## Approach 2. Keep it real

Use the products of our solutions for real roots and solutions for purely imaginary roots as informed guesses. Set
$$
x_1(t) = e^{\alpha \, t} \cos (\beta \, t) \qquad \quad {\rm and} \qquad \quad
x_2(t) = e^{\alpha \, t} \sin (\beta \, t).
$$

Application of the Product Rule gives
$$
x_1'(t) = \alpha \, e^{\alpha \, t} \cos (\beta \, t) + e^{\alpha \, t} (- \beta \sin(\beta \, t) ) 
= \alpha x_1(t) - \beta x_2(t)
$$
and 
$$
x_2'(t) = \alpha \, e^{\alpha \, t} \sin (\beta \, t) + e^{\alpha \, t} (\beta \cos(\beta \, t) ) 
= \beta x_1(t) + \alpha x_2(t).
$$

In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]' =
\Biggl [\begin{array}{cc} \alpha & - \beta \\ \beta & \alpha  \end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$



Differentiating again gives
$$
\begin{aligned}
x_1'' &= \alpha x_1' - \beta x_2'\\
&= \alpha (\alpha \, x_1 - \beta \, x_2) - \beta (\beta x_1 + \alpha x_2) \\
&= \Bigl (\alpha^2 - \beta^2 \Bigr ) x_1 - 2 \, \alpha \beta \, x_2
\end{aligned}
$$
and 
$$
\begin{aligned}
x_2'' &= \beta x_1' + \alpha x_2'\\
&= \beta (\alpha \, x_1 - \beta \, x_2) + \alpha (\beta x_1 + \alpha x_2) \\
&= 2 \, \alpha \beta \, x_1 + \Bigl (\alpha^2 - \beta^2 \Bigr ) x_2.
\end{aligned}
$$
In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]'' =
\Biggl [\begin{array}{cc} \alpha^2 - \beta^2 & - 2 \, \alpha \, \beta \\ 2 \, \alpha \, \beta & \alpha^2 - \beta^2\end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$



If we plug $\ x_1(t) = e^{\alpha \, t} \cos (\beta \, t)\ {}$ into the second order ODE, we obtain
$$
a \, x_1''(t) + b \, x_1'(t) + c \, x_1(t) = p \,  x_1 - q\,  x_2
$$
for 
$$ p = a \left (\alpha^2-\beta^2 \right )+\alpha \,  b+c
\qquad {\rm and} \qquad
q =\beta  (2 a \alpha +b).
$$ 
<br/>

Plugging $\ x_2(t) = e^{\alpha \, t} \sin (\beta \, t)\ {}$ into the ODE gives
$$
a \, x_2''(t) + b \, x_2'(t) + c \, x_2(t) = q \,  x_1 +  p \,  x_2.
$$
If 
$$
\alpha = - \frac b {2 \, a} \qquad {\rm and} \qquad
\beta^2 = \frac {4 \, a \, c - b^2}{(2 \, a)^2},
$$
then $\ p = 0 = q$, and any linear combination of $x_1$ and $x_2$ satisfies the ODE.



Why don't we need to know the sign of $\beta$?

Because cosine is an even function and sine is an odd function.

$$
\cos(- \beta \, t) = \cos(\beta \, t)
\qquad {\rm and} \qquad
\sin(- \beta \, t) = - \sin(\beta \, t).
$$

<br/>

The solution
$$
x = u_1 x_1 + u_2 x_2, 
\qquad {\rm i.e.} \qquad
x(t) = e^{\alpha \, t} (u_1 \cos(\beta \, t) + u_2 \sin(\beta \, t) 
$$
of a given IVP can also be expressed in the form
$$
x(t) = e^{\alpha \, t} (u_1 \cos(-\beta \, t) - u_2 \sin(-\beta \, t).
$$
No violation of uniqueness of solutions, since this is just another way of writing the same solution.
<br/>



### Example 

Find the solutions of the homogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.
$$

<br/>

Plugging $x(t) = e^{r \, t}$ into the ODE and then factoring gives 
$$
\left ( r^2 - 2 \, r + 5 \right ) x = 0.
$$
The quadratic polynomial has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  
(We could choose $\beta = - 2$, instead.)
<br/>



Plugging these values into our formula gives the family of solutions
$$
x(t) = e^t (u_1 \cos (2 \, t) + u_2 \sin(2 \, t)).
$$ 

<br/>

Now for the initial conditions:
$$
x_0 = x(0) = u_1 \qquad{\rm and} \qquad v_0 =  x'(0) = x(0) + 2 \, u_2,
$$
so $\ u_1 = x_0\ {}$ and $u_2 = \frac 1 2 (v_0 - x_0)$. 

<br/>

Our solution to the IVP is
$$
x(t) = e^t \Bigl ( x_0 \cos (2 \, t) + \frac {v_0 - x_0} 2 \sin(2 \, t) \Bigr ).
$$
<br/>
<br/>

# Constant coefficient nonhomogeneous ODEs

## A little more linear algebra

When solving nonhomogeneous constant coefficient ODEs 
$$
a \, x'' + b \, x' + c \, x = f,
$$
for some constants $a, b, c \in {\mathbb R}$ and function $f$, what makes $f$ "(un)cooperative"?

To answer that question, and make explicit some of the machinery underlying the techniques we've already developed, we'll use the concepts of linear independency, bases, and subspaces.

### Linear independence

A set $\{x_1, \ldots, x_k\}$ of vectors in $V$ is *linearly independent* if 
$$
c_1 x_1 + \cdots + c_k x_k = z = 0 \qquad \Longrightarrow \qquad c_1 = \cdots = c_k = 0,
$$
i.e. if the only linear combination of those vectors that equals the zero vector is the trivial combination in which all of the coefficients equal 0.



When our vectors are functions, we typically use evaluation and/or differentiation to demonstrate linear independence, since 
$$z(t) = 0, \qquad z'(t) = 0, \qquad z''(t) = 0,
$$
etc., for any $t$.

***Example***

If $x_1(t) = \cos t$ and $x_2(t) = \sin t$, then $\{x_1, x_2\}$ is linearly independent, since 
$$
c_1 x_1 + c_2 x_2 = z 
$$
implies that
$$
0 = z(0) = (c_1 x_1 + c_2 x_2)(0) = c_1 \cos 0 + c_2 \sin 0 = c_1 \times 1 + c_2 \times 0 = c_1
$$
and
$$
0 = z\left (\frac \pi 2 \right ) = (c_1 x_1 + c_2 x_2)\left (\frac \pi 2 \right ) = c_1 \cos\left (\frac \pi 2 \right )  + c_2 \sin \left (\frac \pi 2 \right ) = c_1 \times 0 + c_2 \times 1 = c_2.
$$




## Bases

A *basis* of a vector space $V$ is a linearly independent set $\{x_1, \ldots, x_k\}$ of vectors in $V$ such that any vector in $V$ can be expressed as a linear combination $c_1 x_1 + \cdots + c_k x_k$.

***Example***

The set of monomials $\{m_0, m_1, m_2 \}$ are a basis for the space of polynomials of degree two or lower.
$$
a \, t^2 + b \, t + c = a\, m_2(t) + b \, m_1(t) + c \, m_0(t),
$$
so any polynomial of degree at most two can be expressed as a linear combination of $m_0, m_1$, and $m_2$. 

Are those monomials linearly independent? 

We'll use a combination of differentiation and evaluation at a convenient input value to show that they are independent.



If 
$$
c_2\, m_2 + c_1 \, m_1 + c_0 m_0 = z = 0,
$$
then
$$
\begin{align}
0 = z(0) &= c_2\, m_2(0) + c_1 \, m_1(0) + c_0 m_0(0) = c_0 \\
0 = z'(0) &= c_2\, m_2'(0) + c_1 \, m_1'(0) + c_0 m_0'(0) = c_1 \\
0 = z''(0) &= c_2\, m_2''(0) + c_1 \, m_1''(0) + c_0 m_0''(0) = 2 c_2 .
\end{align}
$$
We could have used evaluation at multiple points, a different choice of input, etc., but this combination of differentiation and evaluation gave tidy algebraic expressions.

<br/>
In this class, we'll often want to find bases for the space of solutions of a given homogeneous ODE.

If the homogeneous ODE is second order, the space of solutions will have bases consisting of two vectors.



## The Wronskian

A convenient test for linear independence of two scalar functions, which will be useful in solving nonhomogeneous ODEs with "uncooperative" $f$, involves a determinant. 

Given functions $x_1$ and $x_2$, the *Wronskian* 
$$
W(x_1, x_2) = x_1 x_2' - x_1 ' x_2
$$
is the determinant of the matrix
$$
\left [ \begin{matrix} x_1 & x_2 \\ x_1' & x_2 ' \end{matrix} \right].
$$
If $W(x_1, x_2) \neq z = 0$, then $\{x_1, x_2 \}$ is linearly independent.

Heads up! There may be isolated values of $t$ for which $W(x_1, x_2)(t) = 0$ even if $\{x_1, x_2 \}$ is linearly independent. 

## Undetermined coefficients and variation of parameters

If the function $f$ on the right hand side of the ODE
$$
L(x) = a \, x'' + b \, x' + c \, x = f,
$$
has the property that all of the derivatives of $f$ belong to a space with a finite basis $\{g_1, g_2, \ldots, g_k \}$, then we try a linear combination of the $g_j$'s as a template for a solution. 

This approach is called the *method of undetermined coefficients*.  
Our examples from Wednesday fit this pattern.

What happens if the derivatives $f', f'', f''', \ldots$ can't all be expressed as linear combinations of a finite basis?

We won't be able to find a particular solutions using only a template and linear algebra. 

We'll need to compute some antiderivatives.



The *method of variation of parameters* is a souped up version of the mystery multiplier strategy we used to find all the solutions of a homogeneous ODE with repeated roots. 

First find the complentary solution $x_c = C_1 x_1 + C_2 x_2.\ {}$  $\{x_1, x_2 \}$ is basis for the space of solutions of the homogeneous ODE. 

Next, construct what resembles a linear combination, but now with functions $u_1$ and $u_2$ (not constants) multiplying $x_1$ and $x_2$,
$$
x = u_1 x_1 + u_2 x_2,
$$
and try to find choices of $u_1$ and $u_2$ such that $x$ satisfies the nonhomogeneous ODE.

The sneaky/clever part: in the tradition of "solve two equations for two unknowns", toss another ODE into the recipe.

We swap one second order ODE involving $u_1$ and $u_2$ for a pair of first order ODEs that we can solve with linear algebra and integration.



We seek $u_1$ and $u_2$ satisfying
$$
\begin{aligned}
u_1' x_1 + u_2' x_2 &= 0\\
L(x) = L(u_1 x_1 + u_2 x_2) &= f.
\end{aligned}
$$

The crucial trick is to assume $u_1' x_1 + u_2' x_2 = 0$ when evaluating the $x''$ term in $L(x)$.

This is the ODE analog of Gaussian elimination!

If $u_1' x_1 + u_2' x_2 = 0$, then 
$$
(u_1 x_1 + u_2 x_2)' = u_1' x_1 + u_1 x_1' + u_2' x_2 + u_2 x_2' = u_1 x_1' + u_2 x_2',
$$
so
$$
(u_1 x_1 + u_2 x_2)'' = (u_1 x_1' + u_2 x_2')' = u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' 
$$
No second derivatives of $u_1$ or $u_2$. 



The combination of $L(x_1) = L(x_2) = 0\ {}$ and $\ u_1' x_1 + u_2' x_2 = 0\ {}$  yields wonderful cancellations in $L(u_1 x_1 + u_2 x_2)$.

$x =u_1 x_1 + u_2 x_2$ satisfies
$$
\begin{aligned}
L(x) &= a \, x'' + b \, x' + c \, x \\
&= a \left (u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' \right) + b \left (u_1 x_1' + u_2 x_2'  \right) + c \left (u_1 x_1 + u_2 x_2  \right) \\
&=a \left (u_1' x_1'  + u_2' x_2' \right) + u_1 L(x_1) + u_2 L(x_2) \\
&=a \left (u_1' x_1'  + u_2' x_2' \right) .
\end{aligned}
$$

The pair of ODEs for $u_1$ and $u_2$ is simply
$$
\begin{matrix} u_1' x_1 + u_2' x_2 = 0 \\u_1' x_1'  + u_2' x_2' = \frac 1 a f \end{matrix}
\qquad \Longleftrightarrow \qquad 
\left [ \begin{matrix} x_1 & x_2 \\x_1' & x_2' \end{matrix} \right ]\left [ \begin{matrix} u_1' \\ u_2' \end{matrix} \right ]
= \left [ \begin{matrix} 0 \\ \frac 1 a f\end{matrix} \right ].
$$

Linear independence of $\{x_1, x_2 \}$ guarantees that we can solve for $u_1'$ and $u_2'$.

Finally, find antiderivatives of $u_1'$ and $u_2'$, and construct $x$.



### Example

$$
x'' + 3 \, x' + 2 \, x = \frac 1 {1 + e^t}.
$$
The first few derivatives of $f(t) = \frac 1 {1 + e^t}\ {}$ are
$$
f'(t) = \frac{1}{e^t+1}, \quad f''(t) = -\frac{e^t}{\left(e^t+1\right)^2}, \quad f'''(t) = \frac{e^t
   \left(e^t-1\right)}{\left(e^t+1\right)^3}, \quad f^{(4)} = -\frac{e^t \left(-4 e^t+e^{2
   t}+1\right)}{\left(e^t+1\right)^4}.
$$
The derivatives don't cycle around or drop dead, so undetermined coefficients won't work.

The characteristic equation for the associated homogeneous ODE is 
$$
r^2 + 3 \, r + 2 = 0, \qquad {\rm with\ roots} \qquad r = -1, -2,
$$
so the functions 
$$
x_1(t) = e^{-t} \qquad {\rm and} \qquad x_2(t) = e^{-2t} 
$$
form a basis of the solution space of the homogeneous ODE.



Following the variation of parameters recipe gives
$$
\begin{aligned}
e^{-t} u_1'(t)+e^{-2 t} u_2'(t) &=0 \\
- e^{-t} u_1'(t) - 2 \, e^{-2 t} u_2'(t) &=\frac 1 {1 + e^t}.
\end{aligned}
$$
Adding the first equation to the second gives
$$
 -e^{-2t} u_2'(t) =\frac 1 {1 + e^t}  \qquad \Longleftrightarrow \qquad u_2'(t) = - \frac {e^{2 t}} {1 + e^t}.
$$
Substituting this expression into the first of our pair of equations gives
$$
0 = e^{-t}u_1'(t) + e^{-2 t} \left ( - \frac {e^{2t}} {1 + e^t} \right )  \qquad \Longleftrightarrow \qquad u_1'(t) = \frac {e^t} {1 + e^t}.
$$
<br/>

Now we need antiderivatives of $u_1'$ and $u_2'$.



If we take 
$$
u_1(t) = \ln \left (1 + e^t \right) \qquad {\rm and} \qquad u_2(t) = \ln \left (1 + e^t \right) - e^t .
$$
then our particular solution is
$$
x_p(t) = (u_1 x_1 + u_2 x_2)(t) = e^{-t} \ln \left (1 + e^t \right) + e^{-2 t} \left (\ln \left (1 + e^t \right) - e^t \right) .
$$

<br/>
<br/>


