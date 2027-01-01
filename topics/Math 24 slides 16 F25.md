---
marp: true
paginate: true
---

## Cont. from Wednesday: Strategies for finding eigenvectors in 2D 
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
$In two dimensions, if $\lambda$ is an eigenvalue of $A$, then exactly one of the following is true:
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
<br>

The second column is $\matx{0 \\ 4} = 4 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $A$ with eigenvalue 4.
$$
A_4 = \matx{3 & 0 \\ 5 & 0}.
$$
<br>

***Visual determination of the other eigenvalue:*** 

$A$ is lower triangular, so the eigenvalues are the diagonal entries 4 and **7**. 

---

***Quick algebraic determination of the other eigenvalue:*** 

$$
\text{tr} \, A = 7 + 4 = \text{sum of eigenvalues of }A,
$$
so the other eigenvalue must be **7**.
<br>

$$
A_7 = \matx{0 & 0 \\ 5 & -3}.
$$

To find a vector in the kernel of $A_7$, "balance" the columns:
$$
3 \matx{0 \\ 5} + 5 \matx{0 \\ -3} = \matx{0 \\ 0}
$$
$\Longrightarrow \quad \matx{3 \\ 5}^\phantom{\int}$ is an eigenvector of $A$ with eigenvalue $7$.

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

$$
\text{tr} \, A = 3 + 0 = 3 \sands \text{det} \, A = 3 \times 0 - (-1) \times 2 = 2,
$$
so
$$
\chi_A(\lambda) = \lambda^2 - 3 \lambda + 2 = (\lambda - 1)(\lambda - 2).
$$
<br>

$$
A_1 = \matx{ 3 - 1  &  2  \\  -1 & 0 - 1 } = \matx{ 2  &  2  \\  -1 & - 1 } 
$$
$\Longrightarrow \quad \matx{1 \\ - 1} \ {}$ is an eigenvector of $A$ with eigenvalue 1.

$$
A_2 = \matx{ 3 - 2  &  2  \\  -1 & 0 - 2 } = \matx{ 1  &  2  \\  -1 & - 2 } 
$$
$\Longrightarrow \quad \matx{-2 \\ 1} \ {}$ is an eigenvector of $A$ with eigenvalue 2.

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

### Linear independence of pairs of eigenvectors with distinct eigenvalues

How do we know that if $\vv_1$ and $\vv_2$ are both eigenvectors of $L: V \to V$, but with distinct eigenvalues, then $\{\vv_1, \vv_2\}$ is linearly independent?
<br>

If $L(\vv_j) = \lambda_j$, $j = 1, 2$, with $\ \lambda_1 \neq \lambda_2, \ {}$ and 
$$
c_1 \vv_1 + c_2 \vv_2 = \zv, 
$$
then $\ c_2 \vv_2 = - c_1 \vv_1\ {}$ *and*
$$
\zv = L(c_1 \vv_1 + c_2 \vv_2) 
= c_1 L(\vv_1) + c_2 L(\vv_2). 
$$

Combining $\ c_2 \vv_2 = - c_1 \vv_1\ {}$ with the assumption that $\vv_2$ is an eigenvector with eigenvalue $\lambda_2$ gives
$$
c_2 L(\vv_2) = c_2 (\lambda_2 \vv_2) = \lambda_2 (c_2 \vv_2) =\lambda_2 (-c_1 \vv_1).
$$

---

Pluggin this into our previous equation gives
$$
\begin{align}
\zv &=c_1 L(\vv_1) + c_2 L(\vv_2) \\ 
&= c_1 \lambda_1 \vv_1 + \lambda_2 (- c_1 \vv_1) \\
&= (\lambda_1 - \lambda_2) c_1 \vv_1.
\end{align}
$$

$\vv_1 \neq \zv, \ {}$ since $\vv_1$ is an eigenvector. 

$\lambda_1 \neq \lambda_2 \quad \Longrightarrow \quad c_1 = 0, \ {}$ and hence 
$$
\zv = c_1 \vv_1 + c_2 \vv_2 = c_2 \vv_2. 
$$
$\vv_2 \neq \zv, \ {}$ since $\vv_2$ is an eigenvector, so $c_2 = 0$.
<br>

Since the only linear combination of $\vv_1$ and $\vv_2$ equalling $\zv$ is the trivial combination, 
with $c_1 = c_2 = 0$, $\ \{ \vv_1, \vv_2 \}\ {}$ is linearly independent.

---

## Phase portraits

Early in the course, you learned how to draw the phase line of a 1D autonomous ODE. We'll now see how to sketch the 2D analog of the phase line, which is called a 2D *phase portrait*. 

For 1D linear constant coefficient ODEs $x' = r \, x$, there are only three qualitatively distinct pigeonholes:
- $r < 0$ 

- $r = 0$

- $r > 0$.

We can regard $r$ as a 1 x 1 real matrix with eigenvalue $r$. 

2 x 2 matrices have two eigenvalues (or, in rare situations, a single repeated eigenvalue). 

----

## Sketching phase portraits for 2D linear systems with distinct real eigenvalues

$$
{\mathbf x}' = \matx{\lambda_1 & 0 \\
0 & \lambda_2 } \, {\mathbf x} 
 \sands {\mathbf x}(0) = \matx{x_0 \\ y_0}
$$
has solution
$${\mathbf x}(t)= \matx{x(t) \\ y(t)} = \matx{ e^{\lambda_1 t} x_0 \\ e^{\lambda_2 t} y_0}.\phantom{\frac \int {\int_\int}}$$

What does the curve
$$
\{ (x(t), y(t) \in \R^2 : t \in \R \}
$$
look like?

---

### Example

$$A = \left [ \begin{matrix}
1 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{t} & 0 \\ 0 & e^{2t}}  \matx{x_0 \\ y_0}
= \matx{e^{t} x_0 \\ e^{2 t} y_0}. \phantom{\frac \int \int}
$$ 

![](/Images/sourceNoSideData.png){.mx-auto height=400px}

---

### Another example

$$A = \left [ \begin{matrix}
-2 & 0 \\
0 & -1
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{-2t} & 0 \\ 0 &e^{-t}}  \matx{x_0 \\ y_0}
= \matx{e^{-2t} x_0 \\ e^{-t} y_0}. \phantom{\frac \int \int}
$$ 

![](/Images/sinkNoSideData.png){.mx-auto height=400px}


---

### How to figure out the qualitative behavior without graphing tools

$${\mathbf x}(t)= \matx{x(t) \\ y(t)} = \matx{ e^{\lambda_1 t} x_0 \\ e^{\lambda_2 t} y_0}.\phantom{\frac \int {\int_\int}}$$

If $x_0 \neq 0 \neq \lambda_1$, we can solve for $t$ in terms of $x$, obtaining
$$
t = \frac 1 {\lambda_1} \ln \lp \frac {x}{x_0} \rp, \phantom{\frac \int \int}
%\frac {\ln x - \ln x_0}{\lambda_1},\vspace{0.5in}
$$

and then express $y$ as a function of $x$.

$$
y(x) = y_0 e^{\frac {\lambda_2}{\lambda_1} \ln \left (\frac {x}{x_0} \right )} 
=  K\, x^{\frac {\lambda_2}{\lambda_1}}
$$
for
$$
K = y_0 \, x_0^{-\frac {\lambda_2}{\lambda_1}} .
$$

---

### First example again

$$A = \left [ \begin{matrix}
1 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{t} & 0 \\ 0 & e^{2t}}  \matx{x_0 \\ y_0}
= \matx{e^{t} x_0 \\ e^{2 t} y_0}. \phantom{\frac \int \int}
$$ 
Solving for $y$ in terms of $x$ gives
$$
y(x) = K \, x^2 \qquad {\rm if} \qquad x_0 \neq 0.
$$
![](/Images/sourceNoSideData.png){.mx-auto height=400px}

---

### Second example again

$$A = \left [ \begin{matrix}
-2 & 0 \\
0 & -1
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{-2t} & 0 \\ 0 &e^{-t}}  \matx{x_0 \\ y_0}
= \matx{e^{-2t} x_0 \\ e^{-t} y_0}. \phantom{\frac \int \int}
$$ 

$$
y(x) = K \, x^{\frac 1 2} = K \sqrt{x} \qquad {\rm if} \qquad x_0 \neq 0.
$$

![](/Images/sinkNoSideData.png){.mx-auto height=300px}

---

## Matrices typically aren't diagonal

If we change one of the off-diagonal entries in the previous example, say
$$
A = \left [ \begin{matrix}
-2 & 1 \\
0 & -1
\end{matrix} \right ],
$$  
the eigenvalues are still -2 and -1. 

The eigenvectors of $A$ with eigenvalue -2 are still nonzero multiples of $(1, 0)$, since
$$
A \matx{1 \\ 0} = 1 \ \matx{-2 \\ 0} + 0 \matx{1 \\ - 1} = \matx{-2 \\ 0} = - 2 \matx{1 \\ 0},
$$
but now
$$
A \matx{0 \\ 1} = 0 \ \matx{-2 \\ 0} + 1 \matx{1 \\ - 1} = \matx{1 \\ - 1} \neq c \, \matx{0 \\ 1} \qquad \text{for any } c \in \R .
$$

---

We ***do*** have
$$
A \matx{1 \\ 1} = A \matx{1 \\ 0} + A \matx{0 \\ 1} = \matx{-2 \\ 0} + \matx{1 \\ - 1} = - \matx{1 \\ 1},
$$
so nonzero scalar multiples of $(1, 1)$ are eigenvectors of $A$ with eigenvalue $-1$.

![](/Images/tiltedSinkNSD.png){.mx-auto height=350px}

---

### Another example

$$
A = \left [ \begin{matrix}
5 & -4 \\
4 & -5
\end{matrix} \right ] 
\qquad \text{has} \qquad
\chi_A(\lambda) = \lambda^2 - 9 = (\lambda + 3)(\lambda - 3).
$$ 

The eigenvectors of $A$ with eigenvalue -3 are nonzero multiples of (1, 2).
The eigenvectors of $A$ with eigenvalue 3 are nonzero multiples of (2, 1). 

![](/Images/tiltedSaddleBNSD.png){.mx-auto width=275}

---

## Sinks, sources, and saddles

If all eigenvalues of $A$ are negative, $\zerov$ is called a *sink* of the system $\xv' = A \xv$.
<br>

If all eigenvalues of $A$ are positive, $\zerov$ is called a *source* of  $\xv' = A \xv$.
<br>

If some eigenvalues of $A$ are positive and all others are negative, $\zerov$ is called a *saddle* of  $\xv' = A \xv$.
<br>

Sinks are *stable*: all solutions approach $\zerov$ as $t \to \infty$. 

Sources and saddles are *unstable*: there are solutions starting arbitrarily close to $\zerov$ that move away from $\zerov$.
