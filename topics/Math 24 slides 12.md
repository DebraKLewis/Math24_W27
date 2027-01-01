## Approximating solutions of IVPs

The methods we developed over the past two weeks rely crucially on linearity, and can't be applied to nonlinear ODEs.

There are specialized methods for other families of ODEs, but most nonlinear ODEs can't be solved explicitly.

Even for linear ODEs, it may not be easy to interpret the solution once we've obtained it.

Approximate solutions can be constructed in situations where exact solutions can't be found, and can provide valuable insights when exact solutions are unwieldy. 

Approximations are constructed using known properties of a solution $x$ of an ODE, e.g.
$$
x'(t) = f(t, x(t)),
$$
without having an explicit expression for $x(t)$.

---

### Local approximations

This week we'll take a quick glimpse at the world of approximation techniques, focusing on two *local* methods: Euler's method and power series methods. 

These methods rely on approximations of the solution $x(t)$ that are typically only reasonable for values of $t$ sufficiently close to some $t_0$, starting from a given value $x(t_0)$.

### Spectral methods

Template-based approximation approaches, particularly *spectral methods*, employ a  
"use a good template to replace ODEs with algebraic equations" strategy.

In appropriate circumstances, spectral methods can give good approximations over a wide range of values of the independent variable.  

The best known member of the spectral family is Fourier series approximation.

---

## Euler's method for first order ODEs

In introductory calculus courses, the function $x(t)$ is known, but $x(t)$ isn't.  
Use secant lines to approximate the tangent line at a point.

In Euler's method, the derivative $x'(t) = f(t, x(t))$ is known, but $x(t)$ isn't.  
Use the tangent line at a point to approximate the secant line between two points.

${}\qquad \qquad {}$ ![height:310px](secantTangentLines.png) ${}\qquad \qquad {}$ ![height:350px](EulersMethod1.png)

---

### Finite differences

Euler's method uses the definition of the derivative as the limit of a difference quotient:
$$
x'(t) = \frac {dx}{dt}(t) = \lim_{h \to 0} \frac {x(t + h) - x(t)} h.
$$
<br/>

For very small values of $h$, the *finite difference*
$$
\frac {x(t + h) - x(t)} h - x'(t) 
$$
is close to zero. 

We'll use the symbol $\ \approx\ {}$ to denote "very close to", and perform algebraic manipulations involving $\ \approx\ {}$ as though it behaves like $\ =$. 

---

If we approximately solve 
$$
\frac {x(t + h) - x(t)} h - x'(t) \approx 0
$$
for $x(t + h)$, we obtain
$$
x(t + h) \approx x(t) + h \, x'(t).
$$
<br/>

If $x$ is a solution of the first order ODE
$$
x'(t) = f(t, x(t)),
$$
we can use that information in our approximation
$$
x(t + h) \approx x(t) + h \, f(t, x(t)).
$$
If we know the value of $x(t_0)$, we can approximate future (or past) values of $x(t)$ step by step by step...

---

## Applying Euler's method to IVPs

Given the IVP
$$
x'(t) = f(t, x(t)) \qquad \qquad {\rm and} \qquad \qquad x(t_0) = x_0
$$
and a chosen time increment $h$, construct the *discrete trajectory*
$$
\{ (t_0, x_0), (t_1, x_1), (t_2, x_2), (t_3, x_3), \ldots, (t_n, x_n) \}
$$
by setting
$$
\begin{align}
t_1 &= t_0 + h \qquad \qquad \qquad x_1 = x_0 + h f(t_0, x_0) \\
t_2 &= t_1 + h \qquad \qquad  \qquad x_2 = x_1 + h f(t_1, x_1) \\
t_3 &= t_2 + h \qquad \qquad \qquad x_3 = x_2 + h f(t_2, x_2) 
\end{align}
$$
and so on.

For sufficiently small $h$, $x_j$ is reasonably close to $x(t_j)$.

---

### Example

IVP: $x' = t \, x \ {}$ and $x(0) = 2$.  
Time step: $h = 0.1$.

$$
\begin{align}
t_1 &= t_0 + h = 0 + 0.1 = 0.1 \qquad \qquad \quad x_1 = x_0 + h f(t_0, x_0) = 2 + 0.1 \times 0 \times 2 = 2 \\
t_2 &= t_1 + h = 0.1 + 0.1 = 0.2 \qquad \qquad x_2 = x_1 + h f(t_1, x_1) = 2 + 0.1 \times 0.1 \times 2 = 2.02 \\
t_3 &= t_2 + h = 0.2 + 0.1 = 0.3 \qquad \qquad x_3 = x_2 + h f(t_2, x_2) = 2.02 + 0.1 \times 0.2 \times 2.02 =  2.0604
\end{align}
$$
and so on.
<br/>
${}\qquad \qquad {}$ ![height:250px](EulerMethodExample.png) 

---

What is the exact solution of $x' = t \, x \ {}$ and $x(0) = 2$?  
<br/>
<br/>
<br/>
<br/>

${}\qquad {}$ ![height:250px](EulerMethodExampleCompShort.png) ${}\qquad \qquad {}$ ![height:250px](EulerMethodExampleCompLong.png)

---

[Desmos Euler's method app](https://www.geogebra.org/m/kBRvtP4u)

---

## Limitations of Euler's method

In practice, Euler's method requires too many incremental steps, even for computers.

If $h$ is too large, the discrete trajectories are garbage.

If $h$ is too small, the discrete trajectories eventually are garbage. (Accumulated roundoff error)

Some qualitative information about $f$ is needed to make "safe" choices of $h$.
<br/> 
<br/> 
<br/> 
<br/> 

---

[Desmos secant and tangent line app](http:geogebra.org/m/eXSgJ2gy)

---

### Higher order Runge Kutta methods

Euler's method is the simplest member of a family of methods for generating discrete trajectories.

This family, called *Runge Kutta*, or RK, methods, can be constructed 
- using implicit differentiation to determine the first few terms in the Taylor series for $x(t)$, 
- using cleverly rearranged finite difference quotients to approximate the required derivatives,
- algebraically solving for the next point in the discrete trajectory, using the the known derivative values at previously computed points.

Computation of each new point in the discrete trajectory is more expensive for higher order methods, but we can "safely" take much larger steps, so we can cover a given time interval more efficiently.