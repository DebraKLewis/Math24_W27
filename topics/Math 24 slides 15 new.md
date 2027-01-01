---
marp: true
paginate: true
---

## Order reduction: Second order 1D to first order 2D

$\newcommand{\R}{\mathbb{R}}
\newcommand{\av}{\mathbf{a}}
\newcommand{\bv}{\mathbf{b}}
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
\newcommand{\idm}[1]{{\mathbb 1}_{\!#1}}
\newcommand{\sands}{\qquad \text{and}\qquad}
\newcommand{\smallfrac}[2]{{\textstyle {#1 \over #2}}}
\newcommand{\ddt}[1]{\smallfrac {d #1 }{d t}}
\newcommand{\lp}{\left (}
\newcommand{\rp}{\right )}
\newcommand{\lsb}{\left [}
\newcommand{\rsb}{\right ]}
\newcommand{\matx}[1]{\lsb \begin{matrix} #1 \end{matrix} \rsb}
$We can convert a scalar second order autonomous ODE 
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

$\Longrightarrow \quad$ The fundamental matrix $U(t)$ is invertible, with inverse $U(-t)$.

$\Longrightarrow \quad$ The only equilibrium is the origin.


---

## Converting nonautonomous systems to autonomous systems

Given a nonautonomous IVP
$$
\xv' = \fv(t, x_1, \ldots, x_n) \sands \xv(t_0) = {\mathbf c},
$$
where $\ \fv: \R^n \to \R^n \,{}$ and $\ \xv = (x_1, \ldots, x_n)$, we can define an autonomous IVP
$$
\yv' = {\mathbf g}(\yv) \sands \yv(t_0) = \matx{t_0 \\ c_1 \\ \vdots \\c_n}, \qquad \text{where} \qquad 
{\mathbf g}(\yv) = \matx{1 \\ f_1(\yv) \\ \vdots \\f_n(\yv)}.
$$
The new component $y_0$ satisfies the very simple IVP
$$
y_0'(t) = 1 \sands y_0(t_0) = t_0,
$$
with solution $y_0(t) = t$, so we can convert solutions of the autonomous ODE into solutions of the nonautonomous one just by dropping the 0-th component.

---

## More linear algebra: Bases and invertible matrices

A set of vectors  $\{\vv_1, \ldots, \vv_n \}$ is a basis of a vector space $V$ if
- any vector in $V$ can be expressed as a linear combination of $\{\vv_1, \ldots, \vv_n \}$, and
- $\{\vv_1, \ldots, \vv_n \}$ is *linearly independent*, i.e.
$$
c_1 \vv_1 + \cdots c_n \vv_n = 0 \qquad \quad \Longrightarrow \qquad \quad c_1 = \cdots c_n = 0.\phantom{\int}
$$

$\{\vv_1, \ldots, \vv_n \}$ is a basis of $V$ if there is ***exactly one*** way to a vector in $V$ as a linear combination of $\{\vv_1, \ldots, \vv_n \}$.
&nbsp;
$A \in \R^{n \times n}$ is *invertible* $\quad \Longleftrightarrow\quad$ $A \, \xv = {\mathbf b}$ has exactly one solution for each ${\mathbf b} \in \R^n$.  

$$ 
A = \left [ {\mathbf a}_1 \ {\mathbf a}_2 \ \cdots {\mathbf a}_n \right] \qquad \quad \Longrightarrow \qquad \quad A \, \xv = x_1 {\mathbf a}_1 + x_2 {\mathbf a}_2 \cdots + x_n {\mathbf a}_n, \phantom{\int}
$$
so $A$ is invertible $\quad \Longleftrightarrow\quad$ the columns of $A$ form a basis of $\R^n$.

---

$A$ is invertible $\quad \Longleftrightarrow\quad$ there is a matrix $A^{-1}$ satisfying 
$$
A A^{-1} = \idm n = A^{-1} A,
$$
where $\idm n$ is the $n \times n$ *identity matrix*
$$\idm 2 = \matx{1 & 0 \\ 0 & 1}, \quad \idm 3 = \matx{1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 }, \quad \cdots \quad
\idm n = \matx{1 & 0 & 0 & \cdots & 0 \\ 0 & 1 & 0 & \cdots & 0 \\ 0 & 0 & 1 & \cdots & 0 \\
& & & \ddots &  \\ 0 & 0 & 0 & \cdots & 1}_{\phantom{\int}}.
$$

$A$ is invertible $\quad \!\Longleftrightarrow \quad \text{ker} A = \{ \zerov \}$

$\phantom{A invertible} \quad \Longleftrightarrow \quad 0$ is not an eigenvalue of $A$

$\phantom{A invertible} \quad \Longleftrightarrow \quad 0$ the determinant of $A$ is nonzero.

---

## Using a fundamental matrix to solve IVPs

If we know a fundamental matrix $U(t)$ of a homogeneous linear system
$$
\xv' = A(t) \, \xv,
$$
the solution satisfying $\xv(0) = \xv_0$ is
$$
\xv(t) = U(t) U(0)^{-1}\xv_0 .\phantom{\int_\int}
$$
***Hint/foreshadowing:*** It's nice and convenient when $U(0) = \idm n$.
&nbsp;
***Heads up:*** If you just need to solve one IVP, it's often more efficient to just solve the linear algebraic equation
$$
U(0) {\mathbf c} = \xv_0 \qquad \text{and set} \qquad
\xv(t) = U(t){\mathbf c},
$$
rather than computing the full inverse of $U(t)$, and then multiplying out $U(0)^{-1} \xv_0$.

---

## Determinants

The *determinant* $\text{det} \, A$ of a square matrix $A$ is given by a scalar function uniquely determined by the following three properties:
- ***Multilinearity***: It is linear in each row and column individually.
- ***Antisymmetry***: Swapping two rows or columns reverses its sign.
- ***Normalization***: $\text{det} \, \idm n = 1$.
&nbsp;

*Multilinearity?!?* &nbsp; If we fix all rows (or columns) except one, the determinant "behaves linearly" as we change that row (column).

If $A$ has rows $r_1, r_2, \dots, r_n$, and $r_i$ is expressed as a linear combination, then
$$
\begin{align}
\text{det} \, A &= \text{det}(r_1, \dots, c_1 r_i^{(1)} + c_2 r_i^{(2)}, \dots, r_n) \\
&= c_1 \, \text{det}(r_1, \dots, r_i^{(1)}, \dots, r_n) + c_2 \, \text{det}(r_1, \dots, r_i^{(2)}, \dots, r_n).
\end{align}
$$

---

### Consequences of those properties

If any rows (column) is a scalar multiple of another row (column), the determinant is zero.
&nbsp;
***Effect of row operations (the steps of Gaussian elimination)***:

   - *Row Multiplication*: Multiplying a row by a scalar $s$ scales the determinant by $s$.
   - *Row Addition*: Adding a multiple of one row to another row does not change the determinant.
   - *Row Switching*: Swapping two rows (or columns) of a matrix changes the sign of the determinant.
&nbsp;

   $$
   \text{det}(AB) = (\text{det} \, A)(\text{det} \, B).
   $$
&nbsp;

The determinant of a triangular matrix is the product of the diagonal entries.

---

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

&nbsp;


The absolute value of $\text{det} \, A$ gives the proportional change volume (or area in 2D) when a region is transformed by $M_A$.
&nbsp;
$\text{det} \, A$ equals the product of the eigenvalues of $A$, including multiple copies of any repeated eigenvalues.
&nbsp;
If $\text{det} \, A = 0$, $A$ is *singular*. $\,M_A$ destroys information; $\text{ker} M_A \neq \{ \zerov \}$.

---

### Formulas for determinants of $2 \times 2$ and $3 \times 3$ matrices

$$
A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}
$$
has determinant
$$
\text{det} \, A = ad - bc.
$$
&nbsp;
$$
A = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}
$$
has determinant
$$
\text{det}\, A = a(ei - fh) - b(di - fg) + c(dh - eg).
$$

Cofactor expansions (typically inefficient) or row reduction can be used to compute determinants, particularly for larger matrices.

---

## The characteristic polynomial

The *characteristic polynomial* of a square matrix $A \in \R^{n \times n}$ is
$$
\chi_A(\lambda) = \text{det}\, (A - \lambda \, \idm n).\phantom{\int^x_\int}
$$
The roots of $\chi_A$ are the eigenvalues of $A$.

*Why?!?* 

If $\lambda$ is a root of $\chi_A$, then 
$$\text{det}\, (A - \lambda \, \idm n) = 0, \qquad \text{so} \qquad \text{ker} \, M_{ (A - \lambda \, \idm n)} \neq \{ \zerov \}.
$$
&nbsp;
$$\xv \in {\ker} \,  M_{ (A - \lambda \, \idm n)} \qquad \Longleftrightarrow \qquad
A \xv =  \lambda \, \xv,
$$
so if  $\xv \neq \zerov$, $\xv$ is an eigenvector of $A$ with eigenvalue $\lambda$.

---

***Example:***

$$
A = \matx{1 & 2 \\ 5 & 4}
$$
$$
\begin{align}
\chi_A(\lambda) &= \text{det}\, (A - \lambda \, \idm n)\\
&= \text{det}\, \matx{1 - \lambda & 2 \\ 5 & 4 - \lambda }\\
&= (1 - \lambda)(4 - \lambda) - 3 \times 5 \\
&= \lambda^2 - 5 \, \lambda - 6,
\end{align}
$$
with roots 
$$
\frac {5 \pm \sqrt{5^2 - 4 \times (-6)}} 2 = \frac {5 \pm \sqrt{49}} 2
= \frac {5 \pm 7} 2,\phantom{\int_\int}
$$
so $A$ has eigenvalues $-1$ and $6$.

---

Find eigenvectors of $A$:
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---


## Sidebar: Nonlinear example of order reduction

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



