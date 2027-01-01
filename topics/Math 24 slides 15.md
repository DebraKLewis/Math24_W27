---
marp: true
---

## Linear systems of ODEs

The concepts and constructions for linear mappings and equations that we've already developed are valid for vector spaces of vector-valued smooth functions.

***Tip***: Review the January 27 slides.

A matrix-valued function $P:{\mathbb R} \to {\mathbb R}^{n \times n}$ and vector-valued function ${\mathbf b}:{\mathbb R} \to {\mathbb R}^n$ determine a linear system of ODEs
$$
{\mathbf x}'(t) =P(t) {\mathbf x}(t) + {\mathbf b}(t).
$$
The corresponding *homogeneous* linear system of ODEs is
$$
{\mathbf x}'(t) = P(t) {\mathbf x}(t).
$$

As in the 1D case, we'll find the general solution of a nonhomogeneous linear system of ODEs by combining a particular solution of the nonhomogeneous problem with the complementary solution. 

---

***Recap***: "The" complementary solution, which is the general solution of the associated homogeneous system, is really an arbitrary linear combination of basis vectors for the space of solutions of the corresponding homogeneous problem.

In other words, the complementary solution is a linear combination, with symbolic coefficients, of a set of solutions of the homogeneous problem, such that *any* solution of the homogeneous problem can be obtained by an appropriate choice of numerical values for those symbolic coefficients.

We'll adapt our strategies for constructing solutions of homogeneous 1D ODEs to higher dimensions, but first let's pretend we have a basis worth of solutions and introduce some new notation for working with the general solution.

---

### Example

Our previous homogeneous 2D example
$$
{\mathbf x}'= \left [ \begin{matrix} 0 & 1 \\ -1 & 0  \end{matrix} \right ] {\mathbf x}
$$
has general solution $c_1{\mathbf x} + c_2\widetilde {\mathbf x}$ for
$$
{\mathbf x}(t) =\left [ \begin{matrix} \cos t \\ - \sin t \end{matrix} \right ]
\qquad \qquad {\rm and} \qquad \qquad
\widetilde {\mathbf x}(t) = \left [ \begin{matrix} \sin t \\ \cos t \end{matrix} \right ].
$$

The set $\{{\mathbf x}, \widetilde {\mathbf x} \}$ is linearly independent, since 
$$
\left [ \begin{matrix} 0 \\ 0 \end{matrix} \right ] = c_1{\mathbf x} + c_2\widetilde {\mathbf x} 
= c_1\left [ \begin{matrix} \cos t \\ - \sin t  \end{matrix} \right ] + c_2 \left [ \begin{matrix} \sin t \\ \cos t  \end{matrix} \right ]
$$
for all $t$ implies 

---

$$
\begin{align}
\left [ \begin{matrix} 0 \\ 0 \end{matrix} \right ] &= c_1{\mathbf x}(0) + c_2\widetilde {\mathbf x}(0) \\
&= c_1\left [ \begin{matrix} \cos 0 \\ - \sin 0  \end{matrix} \right ] + c_2 \left [ \begin{matrix} \sin 0 \\ \cos 0 \end{matrix} \right ]\\
&= c_1\left [ \begin{matrix} 1 \\ 0  \end{matrix} \right ] + c_2 \left [ \begin{matrix} 0 \\ 1  \end{matrix} \right ] \\
&= \left [ \begin{matrix} c_1 \\ c_2  \end{matrix} \right ],
\end{align}
$$
and hence $c_1 = c_2 = 0$.

<br/>
<br/>

---


## Matrix vector multiplication

Given a matrix 
$$
A = \left [ {\mathbf a}_1 \ \ {\mathbf a}_2 \ \ \cdots \ \  {\mathbf a}_n \right] = \left [ \begin{matrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ 
\vdots \\ a_{n1} & a_{n2} & \cdots & a_{nn}   \end{matrix} \right ] 
$$ 
with columns ${\mathbf a}_1, {\mathbf a}_2, \ldots, {\mathbf a}_n$, and a vector
$$
{\mathbf x} = \left [ \begin{matrix} x_1 \\ x_2 \\ \vdots \\ x_n  \end{matrix} \right ],
$$

---

the product $A \, {\mathbf x}$ is the linear combination of the columns of $A$ with coefficients $x_1, \ldots x_n$.

$$
A {\mathbf x} = x_1 {\mathbf a}_1 + x_2 {\mathbf a}_2 + \cdots x_n {\mathbf a}_n.
$$

<br/>

***Typographic compromise***: 
The mathematically consistent and sensible thing to do when working with matrix-vector products is to write (and think of) vectors as matrices with a single column. 

However, that takes up a lot of space on the page (or slide). In contexts where it hopefully won't cause confusion, I'll use the "lazy" notation 
$$
{\mathbf x} = (x_1, x_2, \ldots, x_n) 
\qquad \qquad {\rm for} \qquad \qquad
{\mathbf x} = \left [ \begin{matrix} x_1 \\ x_2 \\ \vdots \\ x_n  \end{matrix} \right ] .
$$

---

### Square brackets $\neq$ parentheses:  

$[ x_1 \ x_2 \ \cdots x_n ]$ is a matrix with one row and $n$ columns.

$(x_1, x_2, \cdots, x_n)$ is our lazy notation for a matrix with $n$ rows and one column,  
AKA an $n$-vector. 

If you're comfortable with the matrix transpose (exchange rows and columns), you can use the mathematically correct and concise notation $[ x_1 \ x_2 \ \cdots x_n ]^T$,  since the transpose of a matrix with one row and $n$ columns is a matrix with  $n$ rows and one column.

### Lazy symbols 

In [American livestock brands](https://www.smithsonianmag.com/arts-culture/decoding-the-range-the-secret-language-of-cattle-branding-45246620/), a symbol lying horizontally on its face or back, is called *lazy*.

![{\mathbf a}riants on the letter A h:120](ABrands.png)

---

## The fundamental matrix 

If we know the general solution
$$
c_1 {\mathbf x}_1 + c_2 {\mathbf x}_2 + \cdots c_n {\mathbf x}_n
$$
of a homogeneous system of ODEs, we can define a matrix-valued function
$$
X = \left [ {\mathbf x}_1 \ {\mathbf x}_2 \ \cdots {\mathbf x}_n \right] 
$$
with columns given by the vector-valued solutions ${\mathbf x}_1, \ldots, {\mathbf x}_n$.

The matrix-valued function $X$ is called the *fundamental matrix* of the homogeneous system. 

The general solution can be seen as the product of the fundamental matrix with a constant vector ${\mathbf c} = (c_1, c_2, \ldots, c_n)$

$$
X {\mathbf c} = c_1 {\mathbf x}_1 + c_2 {\mathbf x}_2 \cdots + c_n {\mathbf x}_n.
$$

---

### Example 1

Our previous example, with constant matrix
$$
P = \left [ \begin{matrix} 0 & 1 \\ -1 & 0  \end{matrix} \right ]
$$
has fundamental matrix
$$
X(t) = \left [ {\mathbf x}(t) \ \ \widetilde {\mathbf x}(t) \right ] =
\left [ \begin{matrix} \cos t  &  \sin t  \\  -\sin t & \cos t  \end{matrix} \right ].
$$
<br/> 
<br/> 
<br/> 

---

### Example  2

$$
P(t) =\left [ \begin{matrix} 7  &  t^{-3}  \\  0 & \frac 3 t  \end{matrix} \right ].
$$

$$
{\mathbf x}'(t) = P(t) {\mathbf x}(t) \qquad \quad \Longleftrightarrow \qquad \quad 
\left .\begin{align}
x_1'(t) &= 7 \, x_1(t) + t^{-3} x_2(t) \\
x_2'(t) &= \frac 3 t x_2(t) 
\end{align} \ \right \}.
$$

The second equation doesn't involve $x_1$, so we can regard it as a 1D linear ODE.
$$
x_2'(t) = \frac 3 t x_2(t)
$$
is separable, with solution
$$
x_2(t) = c_2 t^3
$$
for an arbitrary constant $c_2$. 

---

We now plug $x_2$ into the equation for $x_1$.
$$
x_1'(t) = 7 \, x_1(t) + t^{-3} x_2(t) = 7 \, x_1(t) + c_2.
$$
This is a first order linear constant coefficient ODE, with solution
$$
x_1(t) = c_1 e^{7 t}-\frac{c_2}{7}.
$$
The general solution of ${\mathbf x}' = P {\mathbf x}$ is
$$
{\mathbf x} = \left [ \begin{matrix}  c_1 e^{7 t}-\frac{c_2}{7} \\ c_2 t^3  \end{matrix} \right ]
= c_1 \left [ \begin{matrix} e^{7 t} \\ 0  \end{matrix} \right ] + c_2\left [ \begin{matrix}  -\frac{1}{7} \\ t^3  \end{matrix} \right ] 
= \left [ \begin{matrix} e^{7 t} & -\frac{1}{7} \\ 0  & t^3  \end{matrix} \right] \left [ \begin{matrix} c_1 \\ c_2 \end{matrix} \right ] .
$$
Hence the fundamental matrix is
$$
X(t) = \left [ \begin{matrix} e^{7 t} & -\frac{1}{7} \\ 0  & t^3  \end{matrix} \right] \left [ \begin{matrix} c_1 \\ c_2 \end{matrix} \right ] .
$$

---

### Bases and invertible matrices

The solutions ${\mathbf x}_1, \ldots, {\mathbf x}_n$ that form the building blocks of the complementary solution must form a basis of the space of solutions of the homogeneous system.

***Reminder***: A set of vectors  $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$ is a basis of a vector space $V$ if
- any vector in $V$ can be expressed as a linear combination of $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$, and
- $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$ is linearly independent, i.e.
$$
c_1 {\mathbf x}_1 + \cdots c_n {\mathbf x}_n = 0 \qquad \quad \Longrightarrow \qquad \quad c_1 = \cdots c_n = 0.
$$
<br/>

In other words, $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$ is a basis of $V$ if there is ***exactly one*** way to a vector in $V$ as a linear combination of $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$.
<br/>

---

An $n \times n$ matrix $X$ is *invertible* if and only if every equation of the form $X \, {\mathbf c} = {\mathbf b}$ has exactly one solution.  

$$ 
X = \left [ {\mathbf x}_1 \ {\mathbf x}_2 \ \cdots {\mathbf x}_n \right] \qquad \quad \Longrightarrow \qquad \quad X \, {\mathbf c} = c_1 {\mathbf x}_1 + c_2 {\mathbf x}_2 \cdots + c_n {\mathbf x}_n,
$$
so if the entries of $X$ are real constants, then  
$X$ is invertible $\Longleftrightarrow$ the columns of $X$ form a basis of ${\mathbb R}^n$.

If $c_1 {\mathbf x}_1 + c_2 {\mathbf x}_2 \cdots + c_n {\mathbf x}_n$ is the complementary solution, then the matrix $X = \left [ {\mathbf x}_1 \ {\mathbf x}_2 \ \cdots {\mathbf x}_n \right]$ is invertible in the sense that every equation $X \, {\mathbf c} = {\mathbf b}$ for some ${\mathbf b}$ satisfying $P \, {\mathbf b} = {\mathbf z}$ has a unique solution. 

In other words, we can express ${\mathbf b}$ as a unique linear combination of $\{{\mathbf x}_1, \ldots, {\mathbf x}_n \}$.
<br/>
<br/>

---

## Using the fundamental matrix to solve IVPs

If we know both the fundamental matrix $X$ and a particular solution ${\mathbf x}_p$ of a linear system
$$
{\mathbf x}' = P \, {\mathbf x} + {\mathbf b},
$$
then we can find the solution satisfying ${\mathbf x}(0) = {\mathbf x}_0$ by solving the linear equation  
(no calculus, just algebra!)
$$
X(0) {\mathbf c} + {\mathbf x}_p(0) = {\mathbf x}_0 \qquad \qquad \Longleftrightarrow \qquad \qquad X(0) {\mathbf c} = {\mathbf x}_0 - {\mathbf x}_p(0) 
$$
for ${\mathbf c}$. 

Key transition: $X$ is a matrix-valued function, while $X(0) \in {\mathbb R}^{n \times n}$ has constant entries.

$$
{\mathbf c} = X(0)^{-1} ( {\mathbf x}_0 - {\mathbf x}_p(0)),
$$
where $X(0)^{-1}$ is the inverse of $X(0)$.
