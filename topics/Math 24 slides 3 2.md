### The phase line

The *phase line* of an autonomous 1D ODE
$$\ x' = f(x)$$
is an image of the real line, with 
- a solid* dot at each equilibrium (zero of $f$) 
- a single arrowhead pointing left on each interval on which $f$ is negative
- a single arrowhead pointing right on each interval on which $f$ is positive
- an open dot at any point at which $f$ isn't defined.

![bg right:38% fit](Images/sample_trajectories_logistic.png)

---


## The phase line is your friend

When you're computing exact solutions, the phase line is a great reality check. 
<br>

Computation of explicit solutions is often a lengthy multi-stage process, and small mistakes can sneak in.  
<br>

Determining the phase line is (relatively) straightforward&mdash;less computation, so fewer opportunities for arithmetic/algebraic mistakes.
<br>

If the solutions you compute don't behave the way the phase line says they should,  
check your work!
<br>
<br

---

### Example: The solution of the logistic IVP
$$
x' = f(x) = r \, x \lp 1 - {x \over k} \rp  \qquad \qquad {\sf and} \qquad \qquad x(0) = x_0
$$
is 
$$
x(t) = \frac {x_0 e^{r \, t}}{1 + \frac {x_0} k (e^{r \, t} - 1)}.
$$
&nbsp;
Try sketching the graph of $x$ for $t > 0$ and various positive $x_0$ *without* using the DE. 

Try computing $\ \lim_{t \to \infty} x(t)$.
<br>
&nbsp;

---

## Stability of equilibria

If we slightly perturb a system away from equilibrium, will the perturbed system remain near the equilibrium, or potentially show very different behavior? 

When using a mathematical model to make predictions, if our measurement of the initial state is slightly off, will our prediction just be slightly off, or possibly horribly wrong?

Roughly speaking, an equilibrium is 
- *stable* if all trajectories starting "close" to the equilibrium stay nearby in the future, 
- *asymptotically stable* if all trajectories starting "close" to the equilibrium asymptotically approach it in the future,
- *unstable* if it's not stable.

---

In 1D, we'll say that an equilibrium of an autonomous ODE is *semi-stable* if some trajctories approach it, and others move away from it.
<br>

Determining stability can be challenging, but for 1D autonomous ODEs, the phase line shows us all we need to know!

If ***both*** of the arrows to either side of an equilibrium point ***towards*** it, the equilibrium is asympototically ***stable***.

If ***one*** of the arrows points ***away*** from the equilibrium, and the ***other*** arrow points ***towards*** the equilibrium, it's ***semi-stable***.

If ***both*** of the arrows point ***away*** from the equilibrium, it's ***unstable***.
<br>

---

### Example: Back to the logistic equation

![width:17cm](Images/logistic_graph_phase_line.png) &nbsp; &nbsp;![width:12cm](Images/sample_trajectories_logistic.png)
<br>

What is the stability of each of the equilibria?
<br>
<br>

---

*Side observation:* 

In 1D, stability without asymptotic stability is extremely rare.

It occurs when you have an interval consisting of infinitely many equilibria side by side.
<br>


In higher dimensions, you can have trajectories that circle around an equilibrium for eternity.

In applications, the circling trajectories that remain close to the equilibrium describe an endlessly repeating cycle of small fluctuations, called oscillations.

There are lots of important systems with families of oscillatory trajectories.
<br>

---

## Linear ODEs

Linear equations are constructed by first rescaling and then summing the unknowns, and then setting that sum equal to something known.

If an ODE is a *linear* equation with respect to the dependent variable and its derivatives (our unknowns), we call it a *linear ODE*.
<br>

A first order linear ODE with dependent variable $x$ and independent variable $t$ can be put in the form
$$
a_1(t) x'(t) + a_0(t) x(t) = b(t) %\qquad \qquad \qquad {\rm concise\ form:} \quad  a_1 x' + a_0 x = b
$$
for some (possibly constant) given functions $a_0$, $a_1$, and $b$. 

---


***Crucial:*** The linearity or nonlinearity of a DE is determined by the dependent variable, ***not*** the independent variable.
<br>

If the right hand side $b$ is identically zero, the linear ODE is called *homogeneous*. 

If $b(t) \neq 0$ for some value(s) $t$ in the domain of $b$, the linear ODE is *nonhomogeneous*. 
<br>

You may recall homogeneous and nonhomogenous systems of equations from linear algebra.

$$
A \xv = \bv 
$$
is homogeneous if $\bv = \bzero$, and nonhomegeneous if $\bv \neq \bzero$.

---

Matrix-vector multiplication is linear:
$$
A (\xv + \yv) = A \xv + A \yv 
\sands
A (s \, \xv ) = s \, A \xv,
$$
where $\xv$ and $\yv$ are vectors and $s$ is a scalar.
&nbsp;

Differentiation is linear, too!
$$
\ddt {} (x(t) + y(t)) = \ddt x(t) + \ddt y(t)
\sands
\ddt {} (s\, x(t)) = s \, \ddt x(t),
$$
where $x$ and $y$ are differentiable functions and $s$ is a constant. 
<br>

***Protip:*** Exploit the combination of linearity with the identities
$$c + 0 = c \qquad \qquad \text{and} \qquad \qquad c \times 0 = 0.$$

---

### Examples (some linear, some nonlinear)

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

---

## Nonautonomous ODEs and direction fields

Nonautonomous ODEs depend on the independent variable. (They typically depend on the dependent variable, too.)

Intuitively, the rate of change of the dependent variable in a  nonautonomous ODE is influenced by things that
- aren't entirely determined by the dependent variable(s), and
- are explicitly known.
&nbsp;

Since the phase line only shows information about the dependent variable, it's not an appropriate tool for nonautonomous ODEs.

We can still "guesstimate" solutions without actually knowing them, but we need a graphical representation that includes both the independent and dependent variables.

---

### Exploiting the geometry of calculus

We can sketch the graph of a solution of a first order IVP without knowing the solution!
&nbsp;

***Reminder:*** The tangent line to the graph of $x$ at the point $(t, x(t))$ has slope $x'(t)$. 

***Key geometric insight:*** If we know that a function $x$ satisfies 
$$
x'(t) = f(t, x(t)),
$$
we know the slope of the tangent line to the graph at any point $(t_*, x_*)$ on the graph.
&nbsp;

If we have very good hand/eye coordination, starting from a given initial condition 
$$
x(t_0) = x_0,
$$
we can sketch a curve passing through the point $(t_0, x_0)$ such that the tangent line  at any point $(t, x)$ on the curve has slope $f(t, x)$.

---
$\qquad \qquad {}$ ![width:20cm](Images/tangent_lines.png)

&nbsp;
Most of us use software to evaluate the slopes, and plot tangent line segments and curves!
There are many software options available, with various bells and whistles.
&nbsp;

A *direction field* or *slope field* is a grid of short arrows or line segments.  
The arrow originating at a point $(t, x)$ on the grid has slope $f(t, x)$.


---

<center>y' = x + y</center>

![height:16cm](Images/slopeFieldLinearNA0traj.png)

---

### Approximating trajectories using direction fields

The graphs of solutions of ODEs are called *trajectories*.
&nbsp;
We can use the direction field to sketch representative trajectories.

To sketch the part of the graph of the solution of the IVP
$$
x' = f(t, x) \sands x(t_0) = x_0
$$
contained in a region $[t_{\rm min}, t_{\rm max}] \times [x_{\rm min}, x_{\rm max}]$ containing $(t_0, x_0)$,
- generate the direction field for $f$ on the region $[t_{\rm min}, t_{\rm max}] \times [x_{\rm min}, x_{\rm max}]$, then
- starting at $(t_0, x_0)$, draw a curve that is tangent to every line segment in the direction field that it touches. 

With practice, it's feasible to sketch reasonably good approximations of trajectories by hand, but most tools for generating direction fields also generate approximate trajectories.

---

<center>y' = x + y &nbsp; again, now with a few approximate solutions</center>

![height:16cm](Images/slopeFieldLinearNA4trajs.png)

---

<center>y' = x cos(y)</center>

![height:16cm](Images/slopeFieldxCosy1traj.png)

---

## Application: Exponential growth with seasonal harvesting

The autonomous ODE 
$$x' = r \, x$$ 
serves as a population model in which *all* significant influences on growth or decline of the population are proportional to the population size.
<br>

Let's add seasonal harvesting/hunting to our system.
$$
x' = r \, x -  h (1 + \cos (2 \, \pi \, t)),
$$
with positive constants $r$ and $h$, is a simple model of periodic harvesting uninfluenced by the population size, with a peak harvesting rate of $2 h$.

Regrouping terms, we have 
$$
x' - r \, x = - h (1 + \cos (2 \, \pi \, t)). 
$$

---

<center> r = 1, h = 1

![height:16cm](Images/harvesting_direction_field_r_1.png)
</center>

---

<center> r = 0.5, h = 1

![height:16cm](Images/harvesting_direction_field_r_half.png)
</center>

---

The solution for this harvesting model, with $x(0) = x_0$, is
&nbsp;
$$
x(t) = C \, e^{r t} + h \lp \frac{1}{r} + \frac{2 \pi  \sin (2 \pi  t)-r \cos (2 \pi  t)}{r^2+4 \pi^2} \rp
$$
for
$$
C = x_0 - \frac{4 \pi^2 h}{r \lp r^2 + 4 \pi^2\rp}.
$$

If $C > 0$, the population thrives, despite fluctuations.

If $C = 0$, the population size oscillates forever.

If $C < 0$, the population eventually dies out.

If we know $r$ and $x_0$, can we determine a cap on harvesting that will allow the population to survive?

---

## Integral curves and solution domains

![bg right:45% fit](Images/circles_direction_field.png)

In this image, the blue circles are tangent to the arrows in the direction field of 
$$
y' = - \frac x y,
$$
but those circles aren't the graphs of solutions!
&nbsp;

An *integral curve* $C$ of an ODE is a curve such that any function whose graph is a subset of $C$ is a solution of the ODE. 

---

The upper (resp. lower) arc of each circle is the graph of a solution $y_\pm: (-r, r) \to {\mathbb R}$
$$
y_+(x) = \sqrt{r^2 - x^2} \sands y_-(x) = -\sqrt{r^2 - x^2}.
$$
&nbsp;
Integral curves that aren't graphs are usually best understood in terms of implicit solutions. (More about that later in the course.)

Implicit differentiation of the equation
$$
x^2 + y(x)^2 = r^2
$$
gives
$$
2 \, x + 2 \, y(x) y'(x) = 0,
$$
which we can regroup as
$$
y'(x) = - \frac x {y(x)} \qquad \qquad  \text{if} \quad y(x) \neq 0.
$$

---

## Brain teaser: direction fields for autonomous ODEs

We can plot direction fields for autonomous ODEs, too.

What special features, if any, does the direction field for an autonomous ODE $x' = f(x)$ have?
<br>
<br>
<br>
<br>
<br>

---

![height:16cm](Images/slopeFieldCos.png)
