---
marp: true
paginate: true
---

## Determinants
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
\newcommand{\idm}[1]{{\mathbb 1}_{\!#1}}
\newcommand{\sands}{\qquad \text{and}\qquad}
\newcommand{\smallfrac}[2]{{\textstyle {#1 \over #2}}}
\newcommand{\ddt}[1]{\smallfrac {d #1 }{d t}}
\newcommand{\lp}{\left (}
\newcommand{\rp}{\right )}
\newcommand{\lsb}{\left [}
\newcommand{\rsb}{\right ]}
\newcommand{\matx}[1]{\lsb \begin{matrix} #1 \end{matrix} \rsb}
$The *determinant* $\text{det} \, A$ of a square matrix $A$ is the output of a scalar function uniquely determined by the following three properties:
- ***Multilinearity***: It is linear in each row and column individually.
- ***Antisymmetry***: Swapping two rows or columns reverses its sign.
- ***Normalization***: $\text{det} \, \idm n = 1$.
&nbsp;

The determinant can be used to construct the characteristic polynomial, which in turn can be used to find the eigenvalues of $A$, which determine the solutions of the  homogeneous linear ODE
$$
\xv'= A \xv.
$$

---

*Multilinearity:* &nbsp; If we fix all rows (or columns) except one, the determinant "behaves linearly" as we change that row (column).

If $A$ has rows $r_1, r_2, \dots, r_n$, and $r_i$ is expressed as a linear combination, then
$$
\begin{align}
\text{det} \, A &= \text{det}(r_1, \dots, c_1 r_i^{(1)} + c_2 r_i^{(2)}, \dots, r_n) \\
&= c_1 \, \text{det}(r_1, \dots, r_i^{(1)}, \dots, r_n) + c_2 \, \text{det}(r_1, \dots, r_i^{(2)}, \dots, r_n).
\end{align}
$$
<br>

***Bonus property:*** 
$$
\text{det} \, A^T = \text{det} \, A,
$$
where $A^T$ is the *transpose* of $A$, which is obtained from $A$ by turning rows into columns (and vice versa).
<br>

---

### Consequences of multilinearity and antisymmetry

- If any row (column) is a scalar multiple of another row (column), the determinant is zero.

- The determinant of a triangular matrix is the product of the diagonal entries.

- The effects of row operations (the steps of Gaussian elimination) are

   - *Row Multiplication*: Multiplying a row by a scalar $s$ scales the determinant by $s$.

   - *Row Addition*: Adding a multiple of one row to another row does not change the determinant.

   - *Row Switching*: Swapping two rows (or columns) of a matrix changes the sign of the determinant.

---

- The determinant of a product is the product of the determininants:
   $$
   \text{det}(AB) = (\text{det} \, A)(\text{det} \, B).
   $$

- $\text{det} \, A$ equals the product of the eigenvalues of $A$, including multiple copies of any repeated eigenvalues.

- If $\text{det} \, A = 0$, $A$ is *singular*. $\,M_A$ destroys information: $\text{ker} \, M_A \neq \{ \zerov \}$.

- The absolute value of $\text{det} \, A$ gives the proportional change volume (or area in 2D) when a region is transformed by $M_A$.
<br>

Using Gaussian elimination is usually the most efficient method for computing determinants. Cofactor expansions are almost always extremely inefficient for $n > 3$.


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
A = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & j \end{bmatrix}
$$
has determinant
$$
\text{det}\, A = a(ej - fh) - b(dj - fg) + c(dh - eg).
$$

---

## The characteristic polynomial

The *characteristic polynomial* of a square matrix $A \in \R^{n \times n}$ is
$$
\chi_A(\lambda) = \text{det}\, (A - \lambda \, \idm n).\phantom{\int^x_\int}
$$
The roots of $\chi_A$ are the eigenvalues of $A$. $\phantom{\int_y}$

*Why?* If $\lambda$ is a root of $\chi_A$, then 
$$\text{det}\, (A - \lambda \, \idm n) = 0, \qquad \text{so} \qquad \text{ker} \, M_{ (A - \lambda \, \idm n)} \neq \{ \zerov \}. \phantom{\int_y}
$$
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
\chi_A(\lambda) &= \text{det}\, (A - \lambda \, \idm 2)\\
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
$$
A_{-1} = A - (-1) \idm 2 = \matx{2 & 2 \\ 5 & 5}.
$$
Equal columns $\quad \Longrightarrow \quad{}$ 
$$
A_{-1} \matx{1 \\ -1 } = \matx{2 \\ 5} + (-1) \matx{2 \\ 5} = \matx{0 \\ 0},
$$
so $\matx{1 \\ -1}$ is an eigenvector of $A$ with eigenvalue $-1$.

The associated solution of $\ \xv' = A \xv\ {}$ is
$$
\uv_1(t) := e^{-t} \matx{1 \\ -1 }.
$$

---

$$
A_6 = A - 6 \idm 2 = \matx{-5 & 2 \\ 5 & -2}.
$$
$\Longrightarrow \quad{}$ 
$$
A_6 \matx{2 \\ 5 } = 2 \matx{-5 \\ 5} + 5 \matx{2 \\ -2 } = \matx{0 \\ 0},
$$
so $\matx{2 \\ 5}$ is an eigenvector of $A$ with eigenvalue $6$.

The associated solution of $\ \xv' = A \xv\ {}$ is
$$
\uv_2(t) := e^{6 \, t} \matx{2 \\ 5 }.
$$

---

The general solution of $\ \xv' = A \xv\ {}$ is 
$$\xv = c_1 \uv_1 + c_2 \uv_2,
$$ 
i.e.
$$
\xv(t) = c_1  e^{-t} \matx{1 \\ -1 } + e^{6 \, t} \matx{2 \\ 5 }.
$$
<br>

$\uv_1$ and $\uv_2$ can be used as the columns of a fundamental solution matrix
$$
U(t) = \matx{e^{-t} & 2 \,e^{6 \, t} \\ - e^{-t} & 5 \,e^{6 \, t}}
$$
of $\xv' = A \xv$, with
$$
U(0) = \matx{1 & 2 \\ -1 & 5}.
$$

---

### Shortcut to computing the characteristic polynomial of a 2 x 2 matrix

If $A = \matx{a & b \\ c & d}, \ {}$ then
$$
\begin{align}
\chi_A(\lambda) &= \text{det}\, (A - \lambda \, \idm 2)\\
&= \text{det}\, \matx{a - \lambda & b \\ c & d - \lambda }\\
&= (a - \lambda)(d- \lambda) - b \times c \\
&= \lambda^2 - (a + d) \lambda + (a \, d - b \, c) \\
&= \lambda^2 - \text{tr} \, A \,  \lambda + \text{det} \, A. 
\end{align}
$$
If we set
$$
\tau := \text{tr} \, A \sands \Delta := \tau^2 - 4 \, \text{det} \, A,
$$
then the roots of the characteristic polynomial of $A$ are $\ \frac 1 2 \lp \tau \pm \sqrt{\Delta} \rp$.

---

Let's check this on our previous example 
$$
A = \matx{1 & 2 \\ 5 & 4}.
$$

$$
\text{tr} \, A = 1 + 4 = 5 \sands \text{det} \, A = 1 \times 4 - 2 \times 5 = -6,
$$
so 
$$
\tau = 5 \sands \Delta = 5^2 - 4 \times (-26) = 49.
$$
<br>

The roots of the characteristic polynomial of $A$, which are the eigenvalues of $A$, are 
$$
\smallfrac 1 2 \lp 5 \pm \sqrt{49} \rp =\smallfrac 1 2 \lp 5 \pm 7 \rp =  -1, 6. 
$$
<br>

Experiment with various approaches and see which one works best for you. 

---

### Special strategies for finding eigenvectors in 2D 

In two dimensions, if $\lambda$ is an eigenvalue of $A$, then exactly one of the following is true:
- $A_\lambda$ is the zero matrix (all four entries equal 0)
- one column of $A_\lambda$ equals zero, and the other is nonzero
- both columns of $A_\lambda$ are nonzero.

A zero column $\Longrightarrow$ no computation required:
| $\av_1(\lambda)$| $\av_2(\lambda)$ | eigenvectors of $A$ with eigenvalue $\lambda$ |
| --- | --- | --- |
| ${\mathbf 0}$ | ${\mathbf 0}$ | all nonzero vectors in ${\mathbb R}^2$ |
| ${\mathbf 0}$ | nonzero | all nonzero multiples of ${\mathbf e}_1$ |
| nonzero | ${\mathbf 0}$ | all nonzero multiples of ${\mathbf e}_2$ |

---

If $\av_1(\lambda) \neq {\mathbf 0} \neq \av_2(\lambda)$, then there are constants $c$ and $\tilde c$ such that
$$ 
\av_1(\lambda) = c \,\av_2(\lambda), \qquad \quad \tilde c \, \av_1(\lambda) = \av_2(\lambda), \qquad \quad {\rm and} \qquad \quad c \, \tilde c = 1.
$$
<br>

All nonzero multiples of $(1, -c)$, and of $(-\tilde c, 1)$, are eigenvectors of $A$ with eigenvalue $\lambda$.  

You only need multiples of $(1, -c)$, or of $(-\tilde c, 1)$, not both!
<br>

*Why?*

$$
- c (-\tilde c, 1) = (c \, \tilde c, - c) = (1, -c)
$$   
and 
$$
- \tilde c (1, -c) = (- \tilde c, \tilde c \, c) = (- \tilde c, 1),
$$   
so any nonzero multiple of one is also an nonzero multiple of the other.
<br/>

---

### Example in which a coordinate vector is an eigenvector

$$
A = \left [ \begin{matrix} 7  &  0  \\  5 & 4 \end{matrix} \right ]
$$
The second column is $\matx{0 \\ 4} = 4 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $A$ with eigenvalue 4.
$$
A_4 = \matx{3 & 0 \\ 5 & 0}.
$$

$\text{tr} \, A = 7 + 4 =$ sum of eigenvalues of $A$, so the other eigenvalue must be $7$.
$$
A_7 = \matx{0 & 0 \\ 5 & -3}.
$$
$\matx{3 \\ 5}$ is an eigenvector of $A$ with eigenvalue $7$, since $\ 
3 \matx{0 \\ 5} + 5 \matx{0 \\ -3} = \matx{0 \\ 0}.
$

---

### Cautionary example

The second column of
$$
A = \matx{ 3  &  2  \\  -1 & 0 }
$$
is $\matx{2 \\ 0} = 2 \, {\mathbf e}_1$. 

In other words, the ***second*** column of $A$ is a scalar multiple of the ***first*** Euclidean basis vector. 
<br>

Neither the horizontal nor vertical coordinate axes are invariant under multiplication by $A$.

The eigenvectors of $A$ must have nonzero values in both components.

---

## More linear algebra: Bases and invertible matrices

A set of vectors  $\{\vv_1, \ldots, \vv_n \}$ is a basis of a vector space $V$ if
- any vector in $V$ can be expressed as a linear combination of $\{\vv_1, \ldots, \vv_n \}$, and $\phantom{\int_\int}$
- $\{\vv_1, \ldots, \vv_n \}$ is *linearly independent*, i.e. 
$$
c_1 \vv_1 + \cdots c_n \vv_n = 0 \qquad \quad \Longrightarrow \qquad \quad c_1 = \cdots c_n = 0.\phantom{\int}
$$

In other words, $\{\vv_1, \ldots, \vv_n \}$ is a basis of $V$ if there is ***exactly one*** way to a vector in $V$ as a linear combination of $\{\vv_1, \ldots, \vv_n \}$.
<br>

$A \in \R^{n \times n}$ is *invertible* $\quad \Longleftrightarrow\quad$ $A \, \xv = {\mathbf b}$ has exactly one solution for each ${\mathbf b} \in \R^n$.  
<br>
<br>

---

$$ 
A = \left [ {\mathbf a}_1 \ {\mathbf a}_2 \ \cdots {\mathbf a}_n \right] \qquad \quad \Longrightarrow \qquad \quad A \, \xv = x_1 {\mathbf a}_1 + x_2 {\mathbf a}_2 \cdots + x_n {\mathbf a}_n, \phantom{\int}
$$
so $A$ is invertible $\quad \Longleftrightarrow\quad$ the columns of $A$ form a basis of $\R^n \phantom{\int_\int}$

$A$ is invertible $\quad \Longleftrightarrow\quad$ there is a matrix $A^{-1}$ satisfying 
$$
A A^{-1} = \idm n = A^{-1} A,
$$
where $\idm n$ is the $n \times n$ *identity matrix*.$\phantom{\int_\int}$

Other tests for invertibility:

$A$ is invertible $\quad \!\Longleftrightarrow \quad \text{ker} \, A = \{ \zerov \}$

$\phantom{A invertible} \quad \Longleftrightarrow \quad 0$ is not an eigenvalue of $A$

$\phantom{A invertible} \quad \Longleftrightarrow \quad 0$ the determinant of $A$ is nonzero.

---

### Invertibility of fundamental solution matrices when the eigenvalues are real and distinct

Our approach to finding the general solution of $\xv' = A \xv$ only works if our "building block" solutions form a basis of all solutions of the homogeneous problem.

In the 2 x 2 case, we need a pair of linearly independent solutions $\uv_1$ and $\uv_2$. 

If the eigenvalues $\lambda_1$ and $\lambda_2$ of $A \in \R^{2 \times 2}$ are distinct, then any pairs of eigenvectors $\vv_1$ of $\lambda_1$ and $\vv_2$ of $\lambda_2$ are linearly independent.

It follows that 
$$
\uv_1(t) = e^{\lambda_1 t} \vv_1 \sands \uv_2(t) = e^{\lambda_2 t} \vv_2
$$
are linearly independent functions, and hence the fundamental solution matrix with columns $\uv_1$ and $\uv_2$ is invertible.

---

### Special strategies for 2D 

In two dimensions, if $\lambda$ is an eigenvalue of $A$, then exactly one of the following is true:
- $A_\lambda$ is the zero matrix (all four entries equal 0)
- one column of $A_\lambda$ equals zero, and the other is nonzero
- both columns of $A_\lambda$ are nonzero.

A zero column $\Longrightarrow$ no computation required:
| $\av_1(\lambda)$| $\av_2(\lambda)$ | eigenvectors of $A$ with eigenvalue $\lambda$ |
| --- | --- | --- |
| ${\mathbf 0}$ | ${\mathbf 0}$ | all nonzero vectors in ${\mathbb R}^2$ |
| ${\mathbf 0}$ | nonzero | all nonzero multiples of ${\mathbf e}_1$ |
| nonzero | ${\mathbf 0}$ | all nonzero multiples of ${\mathbf e}_2$ |

---

If $\av_1(\lambda) \neq {\mathbf 0} \neq \av_2(\lambda)$, then there are constants $c$ and $\tilde c$ such that
$$ 
\av_1(\lambda) = c \,\av_2(\lambda), \qquad \quad \tilde c \, \av_1(\lambda) = \av_2(\lambda), \qquad \quad {\rm and} \qquad \quad c \, \tilde c = 1.
$$
<br>

All nonzero multiples of $(1, -c)$, and of $(-\tilde c, 1)$, are eigenvectors of $A$ with eigenvalue $\lambda$.  

You only need multiples of $(1, -c)$, or of $(-\tilde c, 1)$, not both!
<br>

*Why?*

$$
- c (-\tilde c, 1) = (c \, \tilde c, - c) = (1, -c)
$$   
and 
$$
- \tilde c (1, -c) = (- \tilde c, \tilde c \, c) = (- \tilde c, 1),
$$   
so any nonzero multiple of one is also an nonzero multiple of the other.
<br/>

---


### Example: a coordinate vector is an eigenvector
$$
A = \left [ \begin{matrix} 7  &  0  \\  5 & 4 \end{matrix} \right ]
$$
The second column is $\matx{0 \\ 4} = 4 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $A$ with eigenvalue 4.
$$
A_4 = \matx{3 & 0 \\ 5 & 0}.
$$

$\text{tr} \, A = 7 + 4 =$ sum of eigenvalues of $A$, so the other eigenvalue must be $7$.
$$
A_7 = \matx{0 & 0 \\ 5 & -3}.
$$
$\matx{3 \\ 5}$ is an eigenvector of $A$ with eigenvalue $7$, since $\ 
3 \matx{0 \\ 5} + 5 \matx{0 \\ -3} = \matx{0 \\ 0}.
$

---

### Cautionary example

The second column of
$$
A = \matx{ 3  &  2  \\  -1 & 0 }
$$
is $\matx{2 \\ 0} = 2 \, {\mathbf e}_1$. 

In other words, the ***second*** column of $A$ is a scalar multiple of the ***first*** Euclidean basis vector. 
<br>

Neither the horizontal nor vertical coordinate axes are invariant under multiplication by $A$.

The eigenvectors of $A$ must have nonzero values in both components.

---

## Graphing solutions in the case of distinct real eigenvalues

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



