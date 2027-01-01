### Nonautonomous ODEs and direction fields

Nonautonomous ODEs depend nontrivially on the independent variable.<br/>
(They typically depend on the dependent variable, too.)

The rate of change of the dependent variable is influenced by features that
- aren't entirely determined by the dependent variable(s), but
- are explicitly known.
&nbsp;

The phase line only shows information about the dependent variable, so it's not an appropriate tool for nonautonomous ODEs.

We can still "guesstimate" solutions without actually knowing them, but we need a graphical representation that includes both the independent and dependent variables.

---

### Reverse engineering a curve from its tangent lines

We can sketch the graph of a solution of a first order IVP without knowing the solution!
&nbsp;

<!--
***Reminder:*** The tangent line to the graph of $x$ at the point $(t, x(t))$ has slope $x'(t)$. 
-->

***Key geometric insight:*** If we know that a function $y$ satisfies 
$$
y'(x) = f(x, y(x)),
$$
we know the slope of the tangent line to the graph of $y$ at any point $(x_*, y_*)$ on the graph.
&nbsp;

If we have very good hand/eye coordination, starting from a given initial condition 
$$
y(x_0) = y_0,
$$
we can sketch a curve passing through the point $(x_0, y_0)$ such that the tangent line  at any point $(x, y)$ on the curve has slope $f(x, y)$.

---

### Find your path by following directions!

You know how to compute and sketch the tangent lines to the graph of a known function $y$. We'll now use a collection of "tangent lines" to sketch the graphs of unknown functions!

![width:20cm](/Images/tangent_lines.png){.mx-auto width=350}

Given a nonautonomous ODE
$\ y'(x) = f(x, y(x)), \ {}$
we can use software to 
- plot line segments with slopes $f(x, y)$ passing through sample points, and
- plot curves that are (approximately) tangent to those lines segments.

---

### Direction fields

A *direction field* or *slope field* is a grid of short arrows or line segments. 

The arrow originating at a point $(x, y)$ on the grid has slope $f(x, y)$.

![](/Images/slopeFieldLinearNA0traj.png){.mx-auto width=350}

---

### Brain teaser: direction fields for autonomous ODEs

What special features, if any, does the direction field for an autonomous ODE have?

***Example:*** $y' = \cos y$

![](/Images/slopeFieldCos.png){.mx-auto width=350}

What information does the direction field for an autonomous ODE show that the phase line doesn't?
---

### Approximating trajectories using direction fields

The graphs of solutions of ODEs are called *trajectories* or *solution curves*.
<Spacer/>

We can use the direction field to sketch representative trajectories.

To sketch the part of the graph of the solution of the IVP
$$
y' = f(x, y) \sands y(x_0) = y_0
$$
contained in a region $[x_{\rm min}, x_{\rm max}] \times [y_{\rm min}, y_{\rm max}]$ containing $(x_0, y_0)$,
- generate the direction field for $f$ on the region $[x_{\rm min}, x_{\rm max}] \times [y_{\rm min}, y_{\rm max}]$, then

- starting at $(x_0, y_0)$, draw a curve that is tangent to every line segment in the direction field that it (almost) touches. 

<!--
With practice, it's feasible to sketch reasonably good approximations of trajectories by hand, but most tools for generating direction fields also generate approximate trajectories.
-->

---

### Example: $y' = x + y$

![](/Images/slopeFieldLinearNA4trajs.png){.mx-auto width=450}

---

### Example: $y' = x \,\cos y$

![](/Images/slopeFieldxCosy1traj.png){.mx-auto width=450}

$f(x, y) = x \,\cos y$ is odd with respect to $x$ and even with respect to $y$. <br/>
What does that imply about the direction field?

---

### Application: Exponential growth with seasonal harvesting

The autonomous ODE $\ x' = r \, x\ {}$
serves as a population model in which *all* significant influences on growth or decline of the population are proportional to the population size.
<br>

Let's add seasonal harvesting/hunting to our system.

We'll remove part of the population at a rate that depends on the time, but not the population size.
$$
x' = r \, x -  h (1 + \cos (2 \, \pi \, t)),
$$
with positive constants $r$ and $h$, is a simple model of periodic harvesting, with a peak harvesting rate of $2 h$.

Regrouping terms, we have 
$$
x' - r \, x = - h (1 + \cos (2 \, \pi \, t)). 
$$

---

#### Sample parameter values $\ r = 1, h = 1$

![](/Images/harvesting_direction_field_r_1.png){.mx-auto width=375}

If the population is initially "too small", it dies out. <br/>
If the population is initially "big enough", it thrives despite the harvesting.

---

#### Sample parameter values $\ r = \frac 1 2, h = 1$

![](/Images/harvesting_direction_field_r_half.png){.mx-auto width=375}

Any conjectures?

---

#### The exact solution of the periodic harvesting model

$$
x(t) = h \lp C \, e^{r t} + \frac{1}{r} + \frac{2 \pi  \sin (2 \pi  t)-r \cos (2 \pi  t)}{r^2+4 \pi^2} \rp
$$
for
$$
C := \frac {x_0} h  - \frac{4 \pi^2}{r \lp r^2 + 4 \pi^2\rp}.
$$

If $C > 0$, the population thrives, despite fluctuations.

If $C = 0$, the population size oscillates forever.

If $C < 0$, the population eventually dies out.
<Spacer/>

If we know $r$ and $x_0$, can we set a cap on harvesting that will allow the population to survive?

<!--
---

## Integral curves and solution domains

![](/Images/circles_direction_field.png){.mx-auto width=375}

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

-->