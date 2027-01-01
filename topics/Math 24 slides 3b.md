<!--

### Pre-class brain teaser

Do direction fields for autonomous ODEs have any special features?
&nbsp;

![](/Images/slopeFieldCos.png){.mx-auto width=325}

---

## Recap from Wednesday: direction fields

A direction field, or slope field, is a grid of short arrows or line segments.  
The arrow originating at a point $(t, x)$ on the grid has slope $f(t, x)$.

We can use the direction field to sketch trajectories (graphs of solutions of IVPs).

![x](/Images/slopeFieldCosy1traj.png){.mx-auto width=325}

Today we'll work with the simplest method for approximating trajectories: 
step along the tangent line at your current location to your new location. 

---
-->

### Euler's method for first order ODEs

In introductory calculus courses, the function $x(t)$ is known, but the derivative $x'(t)$ isn't.  
Use secant lines to approximate the tangent line at a point.

In Euler's method, we use the tangent line at one point to approximate the secant line between two points&mdash;one that we know and one that we're computing.

![](/Images/secantTangentLines.png){.mx-auto width=225} 
![](/Images/EulersMethod1.png){.mx-auto width=225}

---

### Difference quotients

Euler's method uses the definition of the derivative as the limit of a difference quotient:
$$
x'(t) = \frac {dx}{dt}(t) = \lim_{h \to 0} \frac {x(t + h) - x(t)} h.
$$

For very small values of $h$, the value of the *finite difference quotient*
$$
\frac {x(t + h) - x(t)} {(t + h) - t}  \qquad \qquad \color{blue} {\frac {\text{rise}}{\text{run}}}
$$
is close to $x'(t)$. 

We'll use the symbol $\ \approx\ {}$ to denote "very close to", and perform algebraic manipulations involving $\ \approx\ {}$ as though it behaves like $\ =$. 

---

If we approximately solve 
$$
\frac {x(t + h) - x(t)} h \approx x'(t)
$$
for $x(t + h)$, we obtain
$$
x(t + h) \approx x(t) + h \, x'(t).
$$
<br/>

If we assume that $x$ is a solution of the first order ODE
$$
x'(t) = f(t, x(t)),
$$
then we can replace $x'(t)$ with $f(t, x(t))$.
<br>

If we know $f$, $h$, and $x(t_*)$ at some time $t_*$, we can "step" to the approximate value 
$$
x(t_* + h) \approx x(t_*) + h \, f(t_*, x(t_*)).
$$

---

### Euler's method for first order IVPs

Given an IVP
$$
x'(t) = f(t, x(t)) \qquad \qquad {\rm and} \qquad \qquad {\color{purple} x(t_0)} = {\color{purple}x_0}
$$
and a chosen time increment $h$, we construct the *discrete trajectory*
$$
\phantom{\int^\int} \{ {\color{purple}(t_0, x_0)}, {\color{blue}(t_1, x_1)}, {\color{green}(t_2, x_2)}, {\color{orange}(t_3, x_3)}, \ldots, (t_n, x_n) \}
$$
by setting
$$
\eqa{
{\color{blue}t_1} &= {\color{purple}t_0} + h \qquad \qquad \qquad {\color{blue} x_1} = {\color{purple} x_0} + h\,f({\color{purple}t_0, x_0}) \\
{\color{green}t_2} &= {\color{blue} t_1} + h \qquad \qquad  \qquad{\color{green}x_2} = {\color{blue}x_1} + h\, f({\color{blue}t_1, x_1}) \\
{\color{orange}t_3} &= {\color{green}t_2} + h \qquad \qquad \qquad {\color{orange}x_3} = {\color{green}x_2} + h \,f{\color{green}(t_2, x_2)}
}
$$
and so on.

For sufficiently small $h$, $\ x_j \approx x(t_j)$.

---

### Example

$$x' = f(t, x) = t \, x \sands x(0) = 2.$$

Time step: $h = 0.1$.

$$
\begin{align}
t_1 &= t_0 + h = 0.1 \qquad \quad x_1 = x_0 + h \,f(t_0, x_0) = 2 + 0.1 \times (0 \times 2) = 2 \\
\phantom{\sum}t_2 &= t_1 + h =  0.2 \qquad \quad x_2 = x_1 + h \,f(t_1, x_1) = 2 + 0.1 \times (0.1 \times 2) = 2.02 \\
\phantom{\sum}t_3 &= t_2 + h = 0.3 \qquad \quad x_3 = x_2 + h\, f(t_2, x_2) = 2.02 + 0.1 \times (0.2 \times 2.02) =  2.0604
\end{align}
$$
and so on.

![x](/Images/EulerMethodExample.png){.mx-auto width=325} 

---

The exact solution of 
$$x' = t \, x \sands x(0) = x_0$$
is 
$$x(t) = x_0 e^{\frac {t^2} 2},
$$ 
which grows *very* rapidly as $t$ increases.

In the plots below, the trajectory with $x_0 = 2$ is shown in blue.
The approximation given by Euler's Method is shown in black.

![](/Images/EulerMethodExampleCompShort.png){.mx-auto width=325} 
![x](/Images/EulerMethodExampleCompLong.png){.mx-auto width=325}

---

### Example: $y' = y \sin x$

In the app used to generate the following graphs, $y$ is the dependent variable, 
$x$ is the independent variable, and $\Delta x$ is the step size (previously denoted $h$).


![](/Images/Euler_example_med_step.png){.mx-auto width=325}

Step size $\Delta x = h = \frac 1 2$ 

---

![](/Images/Euler_example_small_step.png){.mx-auto width=325} 

![](/Images/Euler_example_big_step.png){.mx-auto width=325}

$\qquad \qquad \qquad{}\Delta x = h = \frac 1 {10} \qquad \qquad \qquad \qquad\qquad\qquad\Delta x = h = 1$
<br>

These are approximations of the same IVP as on the previous slide.

Euler's method is rarely used in practice, because it's inefficient and naive step size choices often give horribly misleading results.

---

### Higher order Runge Kutta methods

Euler's method is the simplest member of a family of methods for approximating trajectories using the relationship between secant and tangent lines.

This family, called *Runge Kutta*, or RK, methods, can be constructed by
- using implicit differentiation to calculate the first few terms in the Taylor series for $x$, 
- using cleverly rearranged finite difference quotients to approximate the derivatives appearing in the Taylor's series.

Computation of each step in the discrete trajectory is more expensive for methods giving more accurate approximations, but we can "safely" take much larger steps, so we can cover a given time interval more efficiently.
&nbsp;
Many trajectory-plotting apps use a method known as RK4, which is computationally efficient, easy to code, and "robust".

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
</center>

![](/Images/harvesting_direction_field_r_1.png){.mx-auto width=325}

---

<center> r = 0.5, h = 1
</center>

![](/Images/harvesting_direction_field_r_half.png){.mx-auto width=325}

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