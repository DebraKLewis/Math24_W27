---
marp: true
paginate: true

---

## Autonomous systems of ODEs

$\newcommand{\R}{\mathbb{R}}
\newcommand{\av}{\mathbf{a}}
\newcommand{\bv}{\mathbf{b}}
\newcommand{\cv}{\mathbf{c}}
\newcommand{\fv}{\mathbf{f}}
\newcommand{\gv}{\mathbf{g}}
\newcommand{\xv}{\mathbf{x}}
\newcommand{\yv}{\mathbf{y}}
\newcommand{\uv}{\mathbf{u}}
\newcommand{\vv}{\mathbf{v}}
\newcommand{\wv}{\mathbf{w}}
\newcommand{\zv}{\mathbf{z}}
\newcommand{\zerov}{\mathbf{0}}
\newcommand{\id}{\text{\rm Id}}
\newcommand{\sands}{\qquad \text{and}\qquad}
\newcommand{\smallfrac}[2]{{\textstyle {#1 \over #2}}}
\newcommand{\ddt}[1]{\smallfrac {d #1 }{d t}}
\newcommand{\lp}{\left (}
\newcommand{\rp}{\right )}
\newcommand{\lsb}{\left [}
\newcommand{\rsb}{\right ]}
\newcommand{\matx}[1]{\lsb \begin{matrix} #1 \end{matrix} \rsb}
$We've been working with 1D ODEs so far, with one scalar dependent variable and one scalar independent variable.
&nbsp;
We're now going to expand our ODE universe to allow multiple dependent variables. 

We'll be searching for vector-valued functions ${\mathbf x}: {\mathbb R} \to{\mathbb R}^n$ that satisfy relationships involving derivatives of those functions.
&nbsp;

We'll still just have one scalar independent variable, since we're studying ordinary differential equations (ODEs), not partial differential equations (PDEs).

In almost all of our examples, $n = 2$, and our ODEs will be autonomous and first order.

---

If we're given a nonautonomous and/or higher order ODE on $\R^n$, we can construct an associated first order autonomous ODE on ${\mathbb R}^k$ for some $k > n$.  

The solutions of the new system determine the solutions of the original one, so it's not really a restriction to focus on autonomous, first order systems of ODEs.

Given functions ${\mathbf f}:{\mathbb R}^n \to{\mathbb R}^n$ and ${\mathbf x}: {\mathbb R} \to{\mathbb R}^n$, with components $\displaystyle\phantom{\int^T}$
$$
{\mathbf x}(t) = \left [ \begin{matrix} x_1(t) \\ x_2(t) \\ \vdots \\ x_n(t)\end{matrix} \right ]
\qquad \qquad {\rm and} \qquad \qquad
{\mathbf f}({\mathbf x}) = \left [ \begin{matrix} f_1({\mathbf x}) \\ f_2({\mathbf x}) \\ \vdots \\ f_n({\mathbf x}) \end{matrix} \right ], 
$$

$$
{\mathbf x}' = {\mathbf f}({\mathbf x}) \qquad \qquad \Longleftrightarrow \qquad \qquad 
x_j' = f_j({\mathbf x}), \quad j = 1, \ldots, n. \phantom{\int^\int}
$$

---

### Trajectories, phase portraits, and equilibria

Given a solution ${\mathbf x}: {\mathbb R} \to{\mathbb R}^n$ of a system of ODES, we'll often be interested in the *trajectory*
$$
\{ {\mathbf x}(t) : t \in {\mathbb R}\} \subset {\mathbb R}^n.
$$
&nbsp;
The higher dimensional analog of the phase line of a 1D autonomous ODE is called a 
*phase portrait*. The term *phase plane* is often used when the codomain  of solutions is $\R^2$.
&nbsp;
$\xv_0 \in \R^n\, {}$ is an *equilibrium* of the system 
$$
\begin{align}
\xv' = \fv(\xv) \qquad  &\Longleftrightarrow \qquad \fv(\xv) = \zv \phantom{\int_\int}\\
&\Longleftrightarrow \qquad 
f_j(\xv_0) = 0 \quad \text{for} \quad j = 1, \ldots, n.
\end{align}
$$

---

## Homogeneous linear systems of ODEs

Given $A \in \R^{n \times n}$, an $n \times n$ matrix with real entries, we can define a linear map $\ M_A: \R^n \to \R^n\ {}$ by
$$
M_A(\xv) = A \xv.
$$

A square matrix $A$ determines a system of ODEs
$$
\xv' = A \xv.
$$
Using our linear algebra constructs,
$$
\xv' = A\xv \quad  \Longleftrightarrow \quad  (D - M_A)(\xv) = \zv 
\quad  \Longleftrightarrow \quad \xv \in \text{ker}(D - M_A).
$$

<br>

Reminder: $\zv$ denotes the zero vector; in this case, the function $\zv: \R \to \R^n$ such that $\zv(t) := \zerov \ {}$ for all $t$.

---

If $\uv_1$ and $\uv_2$ are both elements of $\, \text{ker}(D - M_A), \, {}$ then any linear combination of 
$\uv_1$ and $\uv_2$ also belongs to $\, \text{ker}(D - M_A), \, {}$ since kernels are always subspaces.

The zero vector $\zv$ is always a solution of a homogeneous system, called the *trivial solution*.
&nbsp;

As with 1D ODEs, we'll "guess" some possibly relevant templates, and see if any solutions fit the template. 
<br>

***First template:***
Look for nontrivial solutions of the form
$$
\xv(t) = s(t) \xv_0 
$$
for some $s: \R \to \R$ with $s(0) = 1$, and nonzero $\ \xv_0 \in \R^n$.

---

$$
(D - M_A)(s(t) \xv_0) = s'(t) \xv_0 - s(t) A \xv_0,\phantom{\int^\int}
$$
so this template/guess works if and only if
- $\xv_0$ is an eigenvector of $A$, and 
- $s(t) = e^{\lambda \, t},$
where $\lambda$ is the eigenvalue associated with $\xv_0, \ {}$ i.e.
$$
A \xv_0 = \lambda \xv_0.
$$

*Verify:* 
$$
s'(t) = \smallfrac {d \ }{dt} e^{\lambda \, t} = \lambda \, e^{\lambda \, t} = \lambda \, s(t)
$$
$\Longrightarrow$

$$
D(s \, \xv_0) = s' \, \xv_0 = (\lambda \, s) \xv_0 = s\, \lambda \, \xv_0 
= s \, A \xv_0 = A(s \, \xv_0).
$$
<br>
<br>
<br>

---

### Example

$$
A = \matx{3 & 1 \\ 0 & 2}.
$$
First find some eigenvalue&ndash;eigenvector pairs for $A$.
<br>

$$
A \xv = x_1 \matx{3 \\ 0} + x_2 \matx{1 \\ 2},
$$
so 
$$
A \matx{1 \\ 0} = \matx{3 \\ 0} = 3 \, \matx{1 \\ 0}.
$$
<br>

Any nonzero multiple of $(1, 0)$ is an eigenvector of $A$ with eigenvalue 3.

---

Now look for eigenvectors that *aren't* multiples of $(1, 0)$.

Since the second component of the vector must be nonzero, and any nonzero rescaling of an eigenvector is also an eigenvector, we'll set the second component = 1.
<br>

$$
\lambda \matx{x_1 \\ 1} = A \matx{x_1 \\ 1} = x_1 \matx{3 \\ 0} + \matx{1 \\ 2} = \matx{3 \, x_1 + 1 \\ 2}
$$
$\Longleftrightarrow$
$$
\left .
\begin{aligned}
\lambda \, x_1  &= 3 \, x_1 + 1 \\
\lambda &= 2
\end{aligned}
\right \}
\qquad \Longleftrightarrow \qquad
2 \, x_1 = 3 \, x_1 + 1 
\qquad \Longleftrightarrow \qquad x_1 = -1.
$$

Doublecheck:
$$
A \matx{-1 \\ 1} = - \matx{3 \\ 0} + \matx{1 \\ 2} = \matx{-2 \\ 2} = 2 \matx{-1 \\ 1}.
$$

---

Our results up to this point:

- $(1, 0)$ is an eigenvector of $A$ with eigenvalue 3,
so 
$$
\uv(t) := e^{3 \, t}
\qquad \text{satisfies} \qquad
\uv' = A \uv.
$$
- $(-1, 1)$ is an eigenvector of $A$ with eigenvalue 2,
so 
$$
\vv(t) := e^{2 \, t}
\qquad \text{satisfies} \qquad
\vv' = A \vv.
$$
<br>

Putting it all together, any constants $c_1, c_2$ determine a solution
$$
\xv(t) = c_1 \uv(t) + c_2 \vv(t) = c_1 e^{3 \, t} \matx{1 \\ 0} + c_2 e^{2\, t} \matx{-1 \\ 1}.
$$

---

### Fundamental solution matrix

Matrix&ndash;vector products provide a concise expression for linear combinations.

By constructing a matrix-valued function, we can have the advantages of that tidiness when describing solutions of linear systems of ODEs.
<br>

Reminder: Given a $\ k \times n$ matrix $A$, with columns $\av_1, \cdots, \av_n$, and vector $\xv \in \R^n$,
$$
A \xv = x_1 \av_1 + \cdots + x_n \av_n
$$
<br>

If the general solution of a linear ODE on $\R^n$ is`
$$
\xv(t) = c_1 \uv_1(t) + c_2 \uv_2(t) + \cdots + c_n \uv_n(t),
$$
define the matrix-valued function $U: \R \to \R^{n \times n}$ with columns $\uv_j, \ j = 1, \ldots n$.

---

The general solution can then be expressed as 
$$
\xv(t) = U(t) \cv 
$$
for an arbitrary vector $\cv \in \R^n$.
<br>

The general solution in our previous example is`
$$
\begin{align}
\xv(t) &= c_1 e^{3 \, t} \matx{1 \\ 0} + c_2 e^{2\, t} \matx{-1 \\ 1} \\
&= c_1 \matx{e^{3 \, t} \\ 0} + c_2 \matx{-e^{2\, t} \\ e^{2\, t}} \\ 
&= \matx{e^{3 \, t} & -e^{2\, t} \\ 0 & e^{2\, t}} \matx{c_1 \\ c_2}.
\end{align}
$$

---

### Example where this strategy doesn't work

$$
{\mathbf x}'= {\mathbf f}({\mathbf x}) = \matx{0 & 1 \\ -1 & 0} \xv.
$$
In components,
$$
\matx{x_1 \\ x_2}' = \matx{0 & 1 \\ -1 & 0}\matx{x_1 \\ x_2}
= x_1 \matx{0 \\ -1} + x_2 \matx{1 \\ 0} 
= \matx{x_2 \\ -x_1}\phantom{x_\int}
$$

$\Longleftrightarrow$
$$
\left .
\begin{aligned}
x_1 ' &= x_2 \\
x_2 ' &= - x_1
\end{aligned}
\right \}.
$$

Two solutions are
$$
\uv_1(t) =\left [ \begin{matrix} \cos t \\ - \sin t \end{matrix} \right ]
\qquad \qquad {\rm and} \qquad \qquad
\uv_2(t) = \left [ \begin{matrix} \sin t \\ \cos t \end{matrix} \right ].
$$

---

The fundamental solution is
$$
U(t) = \matx{\uv_1(t) \ \ \uv_2(t)} = \matx{\cos t & \sin t \\ - \sin t & \cos t}.\phantom{x_\int}
$$
Multiplication by $U(t)$ implements clockwise rotation through the angle $t$.
&nbsp;
If we choose $R > 0$ and $\theta \in \R$, then 
$$
\begin{aligned}
\xv(t) &= U(t) \matx{R \cos \theta \\ R \sin \theta} \phantom{\sum}\\\
&= (R \cos \theta) \uv_1(t) + (R \sin \theta) \uv_2(t) \phantom{\sum}\\
&= R \matx{\cos \theta \cos t + \sin \theta \sin t \\ \cos \theta (- \sin t) + \sin \theta \cos t} \phantom{\int_\int}\\
&= R \matx{\cos (\theta - t) \\ \sin(\theta - t)}.\phantom{\int^\int}
\end{aligned}
$$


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

## Linear example of order reduction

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

$\Longrightarrow \quad$ The matrix $U(t)$ is invertible, with inverse $U(-t)$.

$\Longrightarrow \quad$ The only equilibrium is the origin.

---

## Nonlinear example of order reduction

We can convert the second order nonlinear ODE 
$$
x'' + \left ( x^2+ (x')^2-1 \right ) x' + x = 0 
$$
to the first order system
$$
\begin{align}
x' &= v \\
v' &= f(x, v) = -v \left ( x^2+ v^2-1 \right ) - x .
\end{align}
$$

<br/>

The only equilibrium of this system is the origin, since we need 
$$
v = 0 \sands 0 = f(x, 0) = - x.
$$
&nbsp;
There isn't a nice expression for the general solution, but the system has some familiar nonequilibrium solutions. 

---

If $(x(t), v(t))$ is a solution, then the Chain Rule implies that
$$
\begin{align}
\frac {d \, }{dt}\left ( x^2+ v^2-1 \right ) &= 2 x \,  x' + 2 v \, v' \\
&= 2 x \, v
+ 2 v\left (-v \left ( x^2+ v^2-1 \right ) -x \right ) \\
&= - 2 v^2 \left ( x^2+ v^2-1 \right ) .
\end{align}
$$
If $(x_0, v_0)$ lies on the unit circle, so 
$$
x_0^2+ v_0^2=1,
$$
the solution with initial data $(x_0, y_0)$ stays on the circle for all time, and satisfies
$$
\begin{align}
x' &= v \\
v' &= f(x, v) = -x .
\end{align}
$$ 
&nbsp;
Solutions that start on the unit circle behave like the solutions of our linear example!

---

![phase portrait for nonlinear order reduction example](phasePortraitNonlinOrderReduct.png)