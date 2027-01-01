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
\newcommand{\idm}[1]{{\mathbb 1}_{\!#1}}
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
for an arbitrary vector $\cv \in \R^n$. $U(t)$ is called a *fundamental solution matrix*.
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

## A few tips for efficient calculation of eigenvectors

The standard algorithm for finding the eigenvalues and eigenvectors of a matrix can be exasperatingly time consuming to carry out.

If you can safely reduce the amount of arithmetic needed, you should.  
It's not only efficient, it's good mathematical style.

### Some new, nonstandard notation

Given a scalar $\lambda$ and an $n \times n$ matrix $A$, set
$$
A_\lambda = A - \lambda \, \idm n, 
$$
where $\idm n$ denotes the $n \times n$ identity matrix, and let $\av_j(\lambda)$ denote the $j$-th column of $A_\lambda$.

${\mathbf v} \neq {\mathbf 0}$ is an eigenvector of $A$ with eigenvalue $\lambda \qquad \Longleftrightarrow \qquad A_\lambda {\mathbf v} = {\mathbf 0}$.

---

***Very useful information:*** 

- The ***trace*** of a square matrix (the sum of the diagonal elements) equals the ***sum*** of the eigenvalues, adding repeated eigenvalues multiple times.
- The ***determinant*** of a square matrix equals the ***product*** of the eigenvalues, multiplying by repeated eigenvalues multiple times.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


---

### Example:

$$A =\matx{ 1 &  3  \\ -1 & - 3}.$$

$\av_2 = 3 \, \av_1, \ {}$ so 
$$
\zerov = 3 \, \av_1 - \av_2 = A \matx{3 \\ -1 }.
$$
$\matx{3 \\ - 1}$ is an eigenvector of $A$ with eigenvalue 0. 

In other words, $\matx{3 \\ - 1} \in \text{ker} \, A$. 

Now we need the other eigenvalue.


---

The trace of $\ A = \matx{ 1 &  3  \\ -1 & - 3} \ {}$ is
$$
\text{tr} \, A = 1 + (-3) = -2,
$$
so the sum of the eigenvalues of $A$ equals $-2$. 

Since we know that one of the eigenvalues is 0, the other must be $-2$.
<br>

$$
A_{-2} = A - (-2) \, I =\matx{ 1 - (-2) &  3  \\ -1 & - 3 - (- 2) } = \matx{ 3 &  3  \\ -1 & - 1 }, 
$$
so
$$
\av_1(-2)  = \av_2(-2) = \matx{ 3  \\ -1 }.
$$

---

Since the columns are equal, their difference equals $\zerov$. 

$\matx{1 \\ -1}$ is an eigenvector of $A$ with eigenvalue $-2$.
<br>

Plugging into our template, two (independent) solutions of the ODE $\xv' = A \xv$ are
$$
\uv_1(t) := \matx{3 \\ - 1} \sands \uv_2(t) := e^{-2 \, t} \matx{1 \\ -1}.
$$
<br>

The fundamental solution matrix determined by $\uv_1$ and $\uv_2$ is
$$
U(t) = \matx{3 & e^{-2 \, t} \\ -1 & - e^{-2 \, t}}.
$$

---

##  Using a fundamental matrix to solve IVPs

If $U(t)$ is a fundamental matrix of the homogeneous linear system
$$
\xv' = A \, \xv,
$$
then
$$
\xv(t) = U(t) \cv 
$$
is a solution of the IVP 
$$
\xv' = A \, \xv \sands \xv(0) = \xv_0
$$

$$
\Longleftrightarrow \qquad U(0) \, \cv = \xv_0. \phantom{\int^T_\int}
$$

***Hint/foreshadowing:*** It's convenient when $U(0) = \idm n, \ {}$ the $n \times n$ identity matrix.
&nbsp;

---

Let's continue on with our previous example, and solve the IVP 
$$
\xv' = A \xv \sands \xv(0) = \matx{4 \\ 0}
$$
by finding a vector $\cv$ satisfying
$$
\matx{4 \\ 0} =  U(0) \cv = \matx{3 & 1 \\ -1 & - 1} \cv.
$$

Equivalently, we need
$$
3 \, c_1 + c_2 = 4 \sands c_1 - c_2 = 0,
$$
with solution $c_1 = c_2 = 1$.

The solution of the IVP is $\ \xv = U(t) \matx{1 \\ 1} = \matx{ 3 + e^{-2 \, t} \\  - 1 - e^{-2 \, t}}$.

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

### Easy special case: some eigenvectors on a coordinate axis (arbitrary dimension)
  
Let ${\mathbf e}_j$ denote the $j$-th Euclidean basis vector, i.e. the $j$-th entry of ${\mathbf e}_j$ equals $1$ and all of the other entries are $0$.

Equivalently, ${\mathbf e}_j$ is the $j$-th column of the identity matrix $I$. 

If $A = [{\mathbf a}_1 \ {\mathbf a}_2 \ \cdots \ {\mathbf a}_n]$, then  
$$
A {\mathbf e}_j = 0 \, {\mathbf a}_1 + \cdots + 0 \, {\mathbf a}_{j - 1} + 1 \, {\mathbf a}_j + 0 \, {\mathbf a}_{j + 1} + \cdots + 0 \, {\mathbf a}_{j + 1}  + 0 \, {\mathbf a}_n = {\mathbf a}_j.
$$

If the $j$-th column ${\mathbf p}_j$ of $P$ equals $c \, {\mathbf e}_j$ for some scalar $c$, then ${\mathbf e}_j$ is an eigenvector of $P$ with eigenvalue $c$.  
$$
P {\mathbf e}_j = {\mathbf p}_j =c \, {\mathbf e}_j  .
$$

Equivalently, if ${\mathbf p}_j(\lambda) = {\mathbf 0}$, then ${\mathbf e}_j$ is an eigenvector of $P$ with eigenvalue $\lambda$.  
$$
%\begin{align}
P_\lambda {\mathbf e}_j ={\mathbf p}_j(\lambda) = {\mathbf 0}.
%&= 0 \, {\mathbf p}_1(\lambda) + \cdots + 0 \, {\mathbf p}_{j - 1}(\lambda) + 1 \, {\mathbf p}_j(\lambda) + 0 \, {\mathbf p}_{j + 1}(\lambda) + \cdots + 0 \, {\mathbf p}_{j + 1}(\lambda) \\
%&= {\mathbf z}.
%\end{align}
$$
 
---

### Examples

$$
P = \left [ \begin{matrix} 7  &  0  \\  5 & 4 \end{matrix} \right ]
$$
The second column is $(0, 4) = 4 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $P$ with eigenvalue 4.
<br/>

$$
P = \left [ \begin{matrix} 3  &  0 & 8  \\ -1 & 5 & 4 \\ 6 & 0 & -7 \end{matrix} \right ]
$$
The second column is $(0, 5, 0) = 5 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $P$ with eigenvalue 5.

### Not an example!

$$
P = \left [ \begin{matrix} 3  &  2  \\  -1 & 0 \end{matrix} \right ]
$$
The second column is $(2, 0) = 2 \, {\mathbf e}_1$. 

---

### Special strategies for 2D 

In two dimensions, if $\lambda$ is an eigenvalue of $P$, then exactly one of the following is true:
- $P_\lambda$ is the zero matrix (all four entries equal 0)
- one column of $P_\lambda$ equals zero, and the other is nonzero
- both columns of $P_\lambda$ are nonzero.

A zero column $\Longrightarrow$ no computation required:
| ${\mathbf p}_1(\lambda)$| ${\mathbf p}_2(\lambda)$ | eigenvectors of $P$ with eigenvalue $\lambda$ |
| --- | --- | --- |
| ${\mathbf 0}$ | ${\mathbf 0}$ | all nonzero vectors in ${\mathbb R}^2$ |
| ${\mathbf 0}$ | nonzero | all nonzero multiples of ${\mathbf e}_1$ |
| nonzero | ${\mathbf 0}$ | all nonzero multiples of ${\mathbf e}_2$ |

---

If ${\mathbf p}_1(\lambda) \neq {\mathbf 0} \neq {\mathbf p}_2(\lambda)$, then there are constants $c$ and $\tilde c$ such that
$$ 
{\mathbf p}_1(\lambda) = c \, {\mathbf p}_2(\lambda), \qquad \quad \tilde c \, {\mathbf p}_1(\lambda) = {\mathbf p}_2(\lambda), \qquad \quad {\rm and} \qquad \quad c \, \tilde c = 1.
$$

All nonzero multiples of $(1, -c)$, and of $(-\tilde c, 1)$, are eigenvectors of $P$ with eigenvalue $\lambda$.  

You only need multiples of $(1, -c)$, or of $(-\tilde c, 1)$, not both!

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

### Example 1 (real roots)

$$
P = \left [ \begin{matrix} 1  &  2  \\  3 & 2 \end{matrix} \right ]
$$
has characteristic polynomial
$$
\lambda^2 - {\rm trace}\, P \, \lambda + {\rm det}\, P
= \lambda^2 - (1 + 2) \, \lambda + (1 \times 2 - 2 \times 3)
= \lambda^2 - 3 \, \lambda - 4,
$$
with roots
$$
\lambda = \frac {3 \pm \sqrt{3^2 - 4 \times (-4)}} 2 = \frac {3 \pm 5} 2,
\qquad {\rm i.e.} \qquad \lambda = -1, 4.
$$
<br/>

$$
P_{-1} = \left [ \begin{matrix} 1 - (-1)  &  2  \\  3 & 2 - (-1) \end{matrix} \right ]
= \left [ \begin{matrix} 2  &  2  \\  3 & 3 \end{matrix} \right ].
$$

${\mathbf p}_1(-1)$ and ${\mathbf p}_2(-1)$ are nonzero and equal, so $c = \tilde c = 1$.

Nonzero multiples of $(1, -1)$ are the eigenvectors of $P$ with eigenvalue $-1$.

---

$$
P_{4} = \left [ \begin{matrix} 1 - 4  &  2  \\  3 & 2 - 4 \end{matrix} \right ]
= \left [ \begin{matrix} -3 &  2  \\  3 & -2 \end{matrix} \right ].
$$
<br/>

${\mathbf p}_1(4)$ and ${\mathbf p}_2(4)$ are nonzero.  $\ {\mathbf p}_1(4) = - \frac 3 2 {\mathbf p}_2(4),\ {}$ so $\ c = - \frac 3 2$.

Nonzero multiples of $\left (1, \frac 3 2 \right )$ are the eigenvectors of $P$ with eigenvalue $4$.

We could just as well work with the nonzero multiples of $\left (2, 3 \right )$, since $2 \left (1, \frac 3 2 \right ) = (2, 3)$.
<br/>

The general solution of ${\mathbf x}' = P \, {\mathbf x}$ is
$$
{\mathbf x}(t) = c_1 e^{-t} (1, -1) + c_2 e^{4 t} (2, 3),
$$
and the fundamental matrix for this system is
$$
X(t)
= \left [ \begin{matrix} e^{-t} & 2e^{4 t} \\ - e^{-t} & 3e^{4 t} \end{matrix} \right ].
$$

---