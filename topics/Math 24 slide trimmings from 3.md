## Recap from Monday: the phase line 

The *phase line* of an autonomous 1D ODE
$$\ x' = f(x)$$
is an image of the real line, with 
- a solid* dot at each equilibrium (zero of $f$) 
- a single arrowhead pointing left on each interval on which $f$ is negative
- a single arrowhead pointing right on each interval on which $f$ is positive
- an open dot at any point at which $f$ isn't defined.

![bg right:38% fit](/Images/sample_trajectories_logistic.png)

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

![](/Images/logistic_graph_phase_line.png){.mx-auto width=325}
![](/Images/sample_trajectories_logistic.png){.mx-auto width=325}
<br>

What is the stability of each of the equilibria?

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