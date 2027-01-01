---
marp: true
---

## Autonomous ODEs

An *autonomous* ODE does ***not*** depend on the independent variable (e.g. time). 

A first order autonomous ODE with dependent variable $x$ can be put in the form 
$$
x' = f(x)
$$
for some function $f$.

A second order autonomous ODE can be put in the form 
$$
x'' = f(x, x').
$$

An $n$-th order autonomous ODE can be put in the form 
$$
x^{(n)} = f(x, x', x'', \ldots, x^{(n - 1)}).
$$

An ODE is *nonautonomous* if it's not autonomous. 

---

## A few first order 1D examples:

Autonomous: $x' = 7 \, x$. 

Autonomous: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous: $x' = e^{3 \, t} \, x$ 

Nonautonomous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

You tell me: $x' = 2 \, x^2 - 2 \, t$

${}\qquad x' = e^{3 \, x}$ 

${}\qquad x' = \frac {2 \,t^4}{x^3}$

---

## Linear ODEs

Linear equations are constructed by first rescaling and then summing the unknowns, and setting that sum equal to something known.

If an ODE is a *linear* equation with respect to the dependent variable and its derivatives (our unknowns), we call it a *linear ODE*.

A first order linear ODE with dependent variable $x$ and independent variable $t$ can be put in the form
$$
a_1(t) x'(t) + a_0(t) x(t) = b(t) %\qquad \qquad \qquad {\rm concise\ form:} \quad  a_1 x' + a_0 x = b
$$
for some (possibly constant) functions $a_0$, $a_1$, and $b$. 

$a_0$, $a_1$, and $b$ are given. We're trying to find functions $x$ that satisfy the equation.

If the right hand side $b$ is identically zero, the linear ODE is called *homogeneous*. 

If $b(t) \neq 0$ for some value(s) $t$ in the domain of $b$, the linear ODE is *nonhomogeneous*. 

---

## Examples:

Autonomous, linear, and homogeneous: 
We can regroup the terms in the ODE
$$x' = 7 \, x$$
to obtain
$$
x' - 7 \, x  = 0,
$$
so this is linear first order ODE with $a_1 = 1$, $a_0 = - 7$, and $b = 0$.

Since $a_1$, $a_0$, and $b$ are all constants, the ODE is autonomous.

Since $b = 0$, the ODE is homogeneous.

*Note:* We can also write this ODE in the form
$$- x' + 7 \, x + x' = 0,$$
with $a_1 = -1$, $a_0 = 7$, and $b = 0$. 

***Are these different differential equations?*** 

In some sense, yes, but since a function $x(t)$ will satisfy all three of the DEs if (and only if) it satisfies any one of them, we usually regard these ODEs as equivalent. 



Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

***Very important:*** The linearity or nonlinearity of a DE is determined by the dependent variable, ***not*** the independent variable.

---

A $k$-th order linear ODE can be put in the form
$$
a_k(t) x^{(k)} (t) + a_{k - 1}(t) x^{(k - 1)(t) + \cdots + a_1(t) x'(t) +a_0(t) x(t) 
}= b(t).
$$
for some (possibly constant) functions $a_0, a_1, \ldots, a_k$, and $b$. 

Things can get weird if $a_k$ equals zero for some value(s) in its domain.  

***Protip:*** The combination of linearity with the identities
$$c + 0 = c \qquad \qquad \textsf{and} \qquad \qquad c \times 0 = 0$$
for any number $c$ will be extremely useful.

---

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

Nonautonomous and nonlinear: $x' = \frac {2 \,t^4}{x^3}$

### Very important: The linearity or nonlinearity of a DE is determined by the dependent variable, ***not*** the independent variable.

---

## First order autonomous 1D IVPs and the phase line

***Very important question***: How do the solutions of initial value problems (IVPs) change as we change the initial values, keeping the rest of the IVP unchanged?

If 
- $x' = f(x)$ and $x(0) = x_0$, and
- $y' = f(y)$ and $y(0) = y_0$, 

what relationships are there between  $x$ and $y$?

**Extremely simple example**: Exponential growth
The IVP $\ x' = r \, x$ and $\ x(0) = x_0$ has the unique solution $\ x(t) = x_0 \, e^{r \, t}$.  
The IVP $\ y' = r \, y$ and $\ y(0) = y_0$ has the unique solution $\ y(t) = y_0 \, e^{r \, t}$.  

---

Any two solutions of the exponential growth (or decay) model are proportional:
$$\frac {y(t)}{x(t)} = \frac {y_0}{x_0}.$$ 

 $x' = r \, x$ is autonomous, linear, and 1D. The nice properties associated to each adjective all work together to determine extremely simple relationships between the solutions. 

If $x_0 \neq 0$, that constant ratio precisely determines the solution for any initial value $y_0$. 

If $x_0 = 0$, $x(t) = 0$ for all $t$.  

If the growth factor $r$ is positive, all solutions with positive initial value increase as $t$ increases; all solutions with negative initial value decrease as $t$ increases.

The equilibrium at zero separates the real line into regions with distinct qualitative behavior of IVP solutions.
<br/>

---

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

---
### Drawing phase lines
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
---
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

---

The phase line doesn't show you exactly when a non-equilibrium solution will pass through a particular point, but it does tell you what points it will pass through and what direction it will be traveling.

As a non-equilibrium solution $x(t)$ approaches an equilibrium, it slows down, because $f(x(t))$ is approaching zero.  
$x(t)$ never quite reaches the equilibrium. It never doubles back, either.

### The phase line is your friend

When you're computing exact solutions, the phase line is a great reality check. 

Computation of explicit solutions is often a lengthy multi-stage process, and small mistakes can sneak in.  
If the solutions you compute don't behave the way the phase line says they should,  
check your work!

---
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
<br/>
<br/>
<br/>