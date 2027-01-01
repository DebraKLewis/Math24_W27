---
marp: true
paginate: true
---

## General advice

$\newcommand{\R}{\mathbb{R}}
\newcommand{\av}{\mathbf{a}}
\newcommand{\bv}{\mathbf{b}}
\newcommand{\fv}{\mathbf{f}}
\newcommand{\gv}{\mathbf{g}}
\newcommand{\pv}{\mathbf{p}}
\newcommand{\xv}{\mathbf{x}}
\newcommand{\yv}{\mathbf{y}}
\newcommand{\uv}{\mathbf{u}}
\newcommand{\vv}{\mathbf{v}}
\newcommand{\wv}{\mathbf{w}}
\newcommand{\zv}{\mathbf{z}}
\newcommand{\zerov}{\mathbf{0}}
\newcommand{\id}{\text{\rm Id}}
\newcommand{\idm}[1]{{\mathbb 1}_{\!#1}}
\newcommand{\sands}{\qquad \text{and}\qquad}
\newcommand{\smallfrac}[2]{{\textstyle {#1 \over #2}}}
\newcommand{\ddt}[1]{\smallfrac {d #1 }{d t}}
\newcommand{\lp}{\left (}
\newcommand{\rp}{\right )}
\newcommand{\lsb}{\left [}
\newcommand{\rsb}{\right ]}
\newcommand{\matx}[1]{\lsb \begin{matrix} #1 \end{matrix} \rsb}
$Read everything carefully.

Don't jump straight to the equations.

Pay attention to quantifiers and adjectives.

Write carefully, too. 
&nbsp;

Assess the situation before diving in.

Look for simplifying structures, familiar situations, etc.
&nbsp;

![bg right](Images/FarSideGinger.png)

---

![h:100](Images/blank.png)![h:600](Images/FarSideGinger.png)

---

## 2D linear ODEs, phase portraits

The typical situations, called *hyperbolic*, are 
- ***sink*** both eigenvalues are strictly negative
- ***source*** both eigenvalues are strictly positive
- ***saddle*** one eigenvalue is strictly negative and the other is strictly positive 
- ***spiral sink*** complex conjugate eigenvalues with strictly negative real part
- ***spiral source*** complex conjugate eigenvalues with strictly positive real part.

The *non-hyperbolic* (uncommon) situations are 
- ***trivial*** zero matrix
- ***nilpotent*** both eigenvalues are zero, but the matrix is nonzero
-  one zero eigenvalue, one nonzero eigenvalue 
- ***center*** purely imaginary eigenvalues.

---

### The trace-determinant plane

The *trace* of a square matrix is the sum of its diagonal elements. 

The characteristic polynomial $\, \chi_A(\lambda)\, {}$ of ${\displaystyle\ A = \matx{a & b \\ c & d} \ {}}$ is 
$$
\begin{align}
\chi_A(\lambda)&= \text{det} (A - \lambda \, \idm 2)\phantom{int^\int} \\
&= (a - \lambda)(d - \lambda) - b \, c \phantom{int^\int} \\
&= \lambda^2 - (a + d) \lambda + a \, d - b \, c \phantom{int^\int}\\
&= \lambda^2 - ({\rm trace} \, A) \lambda + \text{det} \, A,\phantom{int^\int}
\end{align}
$$
so $({\rm trace} \, A, {\rm det}\, A) \in \R^2$ determines the eigenvalues of $A$. 
&nbsp; 
Since the eigenvalues of $A$ determine the classification of the ODE $\, \xv' = A \, \xv,\,{}$
let's map the regions in the trace-determinant plane associated to each pigeonhole.

---

![h:100](Images/blank.png)![h:600](Images/traceDetPlane.png)

---

### Which way does it go?

 We can determine the direction of travel using sample points.
 
 ${\mathbf e}_1 = (1, 0)$ and ${\mathbf e}_2 = (0, 1)$ are convenient points to use, since $A {\mathbf e}_j$ equals the $j$-th column of $A$.
 &nbsp; 

 If, for example, both entries of the first column of $A$ are positive, then trajectories must be moving upward and to the right as they cross the positive x-axis. 
 
 If the first entry of the first column of $A$ is positive and the second entry is negative, then trajectories must be moving downward and to the right as they cross the positive x-axis, and so on. 
&nbsp;
This strategy can be used to determine the handedness (clockwise or counter-clockwise rotation) of centers and spiral sinks and sources. 

---

### Meta-example of a 2D constant coefficient linear system with purely imaginary eigenvalues

$$
A = \left [ \begin{matrix} 0 &  -\beta  \\  \beta & 0 \end{matrix} \right ] = \beta \, S
$$
has characteristic polynomial
$$
\chi_A(\lambda) = {\rm det}\, (A - \lambda \idm 2)
= \lambda^2 + \beta^2,
$$
with roots $\lambda = \pm \beta \, i.$
&nbsp;
$$U(t) = R(\beta \, t) \qquad \Longrightarrow \qquad
U'(t) = \beta \, R'(\beta t) = \beta  \, S\, R(\beta \, t) = A U(t).
$$
and
$$
U(0) = R(\beta \, 0) = R(0) =
\left [ \begin{matrix}
\cos 0& - \sin 0\\
\sin 0 &  \cos 0
\end{matrix} \right ] = 
\left [ \begin{matrix}
1 & 0\\
0 & 1
\end{matrix} \right ] = \idm 2.
$$

---

### Shifting eigenvalues

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda$, then for any scalar $c$,  
${\mathbf v}$ is also an eigenvector of $A_c = A - c \, I$, since
$$
A_c {\mathbf v} =(A - c \, I) {\mathbf v} = A {\mathbf v} - c \, {\mathbf v} = \lambda \, {\mathbf v} - c \, {\mathbf v} = (\lambda - c) {\mathbf v}.
$$
&nbsp;
If ${\mathbf y}(t)$ satisfies ${\mathbf y}'(t) = A_c {\mathbf y}(t)$, then the Product Rule implies that
$$
{\mathbf x}(t) = e^{c \, t} {\mathbf y}(t)
$$
satisfies
$$
\begin{align}
{\mathbf x}'(t) &= c \, e^{c \, t} {\mathbf y}(t) + e^{c \, t} {\mathbf y}'(t) \\
&=  c \, {\mathbf x}(t) + e^{c \, t} A_c {\mathbf y}(t) \\
&= (c \, I + A_c) {\mathbf x}(t) \\
&= A \, {\mathbf x}(t).
\end{align}
$$

---

### Familiar application: real eigenvalue

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda \in \R$, then ${\mathbf v}$ is also an eigenvector of 
$$A_\lambda = A - \lambda \, \idm n,$$
with eigenvalue 0, i.e. 
$$\vv \in \text{ker}\,A_\lambda.$$
&nbsp;
The constant function ${\mathbf y}(t) = {\mathbf v}$ satisfies 
$$
{\mathbf y}'(t) = A_\lambda {\mathbf y}(t) = A_\lambda {\mathbf v} = 0 \, {\mathbf v} = {\mathbf 0},
$$ 
so 
$$
{\mathbf x}(t) = e^{\lambda \, t} {\mathbf y}(t) = e^{\lambda \, t} {\mathbf v}
$$
satisfies the IVP
$$
{\mathbf x}'(t) = A \, {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf v}.
$$

----

### Meta-example with complex eigenvalues

$$
A = \left [ \begin{matrix} \alpha &  -\beta  \\  \beta & \alpha \end{matrix} \right ] = \alpha \, I + \beta \, S
$$
has characteristic polynomial
$$
\chi_A(\lambda) = {\rm det}\,( A - \lambda \, \idm 2)
= \lambda^2 - 2 \alpha \, \lambda + \alpha^2 + \beta^2,
$$
with roots $\lambda = \alpha \pm \beta \, i$.

Applying the calculations of the last few slides, we see that the solution of the IVP
$$
{\mathbf x}'(t) = A {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf x}_0
$$
is
$$
{\mathbf x}(t) = e^{\alpha \, t} R(\beta \, t) {\mathbf x}_0.
$$
&nbsp;
The initial value ${\mathbf x}_0$ is simultaneously rotated through the angle $\beta \, t$ and rescaled by $e^{\alpha \, t}$.

---

## Order reduction: Second order 1D to first order 2D

We can convert a scalar second order autonomous ODE 
$$
x'' = f(x, x')
$$ 
into a first order system of ODEs by introducing a new variable $v$ and new equation
$$v = x'.$$ 

If $(x, v)$ is a solution of the system
$$
\begin{align}
x' &= v \\
v' &= f(x, v)
\end{align}
$$
then
$$
x'' = (x')' = v' = f(x, v) = f(x, x'),\phantom{\int}
$$
so $x$ is a solution of $\, x'' = f(x, x')$.

---

### Linear example of order reduction

The second order linear ODE
$$
x'' + x = 0
$$
can be converted to a first order system by setting $v = x'$, so that
$$
\begin{align}
x' &= v \\
v' &= - x.
\end{align}
$$
&nbsp;
This is just our first 2D example, if we replace $x$ with $x_1$ and $v$ with $x_2$.
&nbsp;

The general solution
$$x(t) = c_1 \cos t + c_2 \sin t$$ 
of $\ x'' + x = 0$ 

---

determines a family
$$
\begin{aligned}
 \matx{x(t) \\ v(t)}
 &=  \matx{x(t) \\ x'(t)}_\phantom{\int_\int}\\
 &=\matx{c_1 \cos t + c_2 \sin t \\c_1 (- \sin t) + c_2 \cos t}_\phantom{\int_\int}\\
 &= \underbrace{\matx{ \cos t & \sin t \\- \sin t & \cos t}}_{U(t)} \matx{c_1 \\ c_2}_\phantom{\int_\int}
 \end{aligned}
$$
of solutions of the first order system.

We 'undo' clockwise rotation with a counterclockwise rotation through the same angle.

$\Longrightarrow \quad$ The fundamental matrix $U(t)$ is invertible, with inverse $U(-t)$.

$\Longrightarrow \quad$ The only equilibrium is the origin.

---

## Modeling example (3D) from *Modeling Life*

Kelp (K), sea urchins (U), and sea otters (S) form a food chain off our coastline. 
Use the following assumptions to write a differential equation model of the food chain.
– Kelp grows at a per biomass (like per capita) rate of 0.02.
– Due to shading, kelp dies at a per biomass rate proportional to the amount of kelp
with a proportionality constant of 0.01.
– Sea urchins eat kelp. A single sea urchin consumes kelp at a rate of 0.05 per month.
– The sea urchin birth rate is proportional to the amount of kelp the urchins consume, with a proportionality constant of 0.2.
– Sea urchins die of natural causes at a per capita rate of 0.01.
– The rate at which a single sea otter eats sea urchins is proportional to the sea urchin
population with a proportionality constant of 0.03.
– The sea otter birth rate is proportional to the amount of sea urchins the otters
consume, with a proportionality constant of 0.01.
– Sea otters die at a per capita rate of 0.001.

