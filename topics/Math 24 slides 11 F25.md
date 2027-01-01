## A quick overview of linear algebra
A *real vector space* is a set $V$ equipped with two operations, vector addition and scalar multiplication, which satisfy a few properties.  

Elements of a vector space $V$ are called *vectors*.

*Vector addition.* Any two vectors $\xv$ and $\yv$ in $V$ can be *added* together.  

- The sum $\xv + \yv$ belongs to $V$. 
- Vector addition is *commutative*: $\xv + \yv = \yv + \xv$ 
- Vector addition is *associative*: $(\xv + \yv) + \wv = \xv + (\yv + \wv)$ 
- There is a *zero vector* $\zv$ of $V$ such that for any $\xv \in V$, $\xv + \zv = \xv$.

Heads up! A bold face number $\mathbf{0}$ is typically used to denote the zero vector $\zv$.
We'll only use $\mathbf{0}$ for the zero vector in $\R^n$.

---

*Scalar multiplication.* Any vector $\xv$ in $V$ can be *rescaled* by any real number $a$.
 
- The rescaling $a \, \xv$ of $\xv$ by $a$ belongs to $V$, and $\ a(b \, \xv)= (a \, b) \xv$.

- Scalar multiplication is *distributive*: for any scalars $a, b \in {\mathbb R}$ and vectors $\xv$ and $y \in V$
$$
(a + b) \xv = a \, \xv + b \, \xv \qquad {\rm and} \qquad a (\xv + \yv) = a \, \xv + a \, \yv.
$$
<br>

The distributive property implies that for any scalar $a$ and any vector $\xv$
$$
a \, \zv = \zv \sands
0 \, \xv = \zv.
$$

***Linear combinations*** 

A linear combination of $n$ elements $\xv_1, \ldots, \xv_n$ of $V$ has the form
$$
a_1 \, \xv_1 + a_2 \, \xv_2 + \cdots + a_n \, \xv_n \qquad \text{for} \qquad a_1, \ldots,  a_n \in \R.
$$


---

### A very familiar vector space: $\R^n$ 

The set of vectors with $n$ real components
$$
\xv = \matx{x_1 \\ x_2 \\ \vdots \\ x_n}, \qquad \qquad x_j \in \R, j = 1, \ldots, n,
$$
with componentwise addition, scalar multiplication, and zero vector
$$
\xv + \yv = \matx{x_1 + y_1 \\ x_2 + y_2 \\ \vdots \\ x_n + y_n}, \qquad

a \, \xv = \matx{a \, x_1 \\ a \, x_2 \\ \vdots \\ a \, x_n}, \sands
\zv = \mathbf{0} = \matx{0 \\ 0 \\ \vdots \\ 0}.
$$

---

### Another very familiar example: functions with domain $\R$ and codomain $\R^n$ 

Let $\cinf$ denote the set of all smooth functions $\fv: \R \to \R^n$  
($\fv$ is smooth if $\fv$ can be differentiated arbitrarily many times),
equipped with the following operations:

- *Scalar multiplication.*  $(a \, \fv)(t) = a \, \fv(t)$.  
Evaluate the rescaled function by evaluating the original function and then rescaling the output.
- *Vector addition.* $(\fv + \gv)(t) = \fv(t) + \gv(t)$.  
Evaluate the sum by evaluating each summand, then summing the outputs.

The zero vector is the constant function $\zv(t) = \mathbf{0}$ for all $t.\phantom{\int}$

$\cinf$ is a vector space.

---

### Linear maps

A map $L: V \to W$ between vector spaces $V$ and $W$ is called *linear* if 
$$
L(a \, \xv + b \, \yv) = a \, L(\xv) + b \, L(\yv)
$$
for any  $\xv$ and $\yv$ in $V$, and any $a, b \in \R$.

$L^k$ is the linear map obtained by composing $L$ with itself $k$ times:
$$
L^2(\xv) = L(L(\xv)),  \qquad L^3(\xv) = L(L(L(\xv))), \qquad {\rm etc.}
$$
<br>

***Example: Matrix-vector multiplication***

Given a $\ k \times n$ matrix $A$, with columns $\av_1, \cdots, \av_n$, the map $L_A: \R^n \to \R^k$ given by
$$
L_A(\xv) := A \xv = x_1 \av_1 + \cdots + x_n \av_n
$$
is linear.

---

***Verify:***
$$
\begin{aligned}
A (\xv + \yv) &= (x_1 + y_1) \av_1 + \cdots + (x_n + y_n) \av_n \\
&= x_1 \av_1 + \cdots + x_n \av_n + y_1 \av_1 + \cdots + y_n \av_n \\
&= A \xv + A \yv
\end{aligned}
$$
and
$$
\begin{aligned}
A (s \, \xv) &= (s \, x_1) \av_1 + \cdots + (s \, x_n) \av_n \\
&= s (x_1 \av_1 + \cdots + x_n \av_n)  \\
&= s \, A \xv.
\end{aligned}
$$

***Example: evaluation of a function***

By construction, evaluation at a point $t$ is a linear map $E_t: \cinf \to \R^n$
$$
E_t(\fv) := \fv(t).
$$

---

***Example: differentiation of a function***

Define the map $D: \cinf \to \cinf$ by
$$
D(\fv) := \fv', \qquad {\rm i.e.} \qquad (D(\fv))(t) :=\sfrac {d\fv}{dt} (t).
$$

If $a, b \in \R$ and $\fv, \gv \in V$, then 
$$
\frac {d \ }{dt}(a \, \fv + b \, \gv)(t) = a \, \sfrac {d\fv}{dt}(t) + b\, \sfrac {d\gv}{dt}(t).
$$

More concisely, 
$$
D(a \, \fv + b \, \gv) = a \, D(\fv) + b \, D(\gv).
$$

<br/>

Differentiating twice (or $n$ times) is also a linear map.
$$
D^2 (\fv) = D(D(\fv)) = (\fv')' = \fv'', \qquad {\rm i.e.} \qquad (D^2(\fv))(t) = \sfrac {d^2\fv}{dt^2} (t).
$$

---

### *Heads up!*   Antidifferentiation isn't linear

Antidifferentiation isn't a map from functions to functions, so it can't be a linear map.

Antiderivatives aren't unique! A map needs to assign each input one output.  
&nbsp;
If you first integrate, then differentiate, you get back the function you started with (Fundamental Theorem of Calculus). 

First differentiating, then integrating only gets you back to where you started up to a constant.

Integration and differentiation are almost, but not quite, inverse of each other.
&nbsp;

***Jargon:*** A linear map between vector spaces of functions is often called a *linear operator*.

---

## Subspaces

A *subspace* of a vector space $V$ is a subset $U$ of $V$ that is itself a vector space under the same operations of addition and scalar multiplication defined on $V$. 

A subset $U$ of $V$ is a subspace of $V$ if

*Zero vector*: The zero vector of $V$ is an element of $U$.
*Closure under vector addition*: For any vectors $\uv, \vv \in U$, the vector $\uv + \vv \in U$.
*Closure under scalar multiplication*: For any vector $\uv \in U$ and scalar $s$, $s \, \uv \in U$.

&nbsp;
***Very important example:*** Given a linear map $L: V \to W$, the *kernel* (nullspace) of $L$,
$$
\text{ker} \, L = \{ \vv \in V : L(\vv) = \zv \}
$$
is a subspace of $V$.

---

***Verify:*** If $L(\xv) = \zv$ and $L(\yv) = \zv$, then 
$$
\begin{aligned}
L(\xv + \yv) &= L(\xv) + L(\yv) \\
&= \zv + \zv\\
&= \zv.
\end{aligned}
$$

For any scalar $a \in \R$
$$
\begin{aligned}
L(a \, \xv) &= a\, L(\xv) \\
&= a \, \zv  \\
&= \zv.
\end{aligned}
$$
&nbsp;

***Sub-example: The kernel of differentiation of smooth functions***

The kernel of $D: \cinf \to \cinf$ is the subspace of constant functions.
&nbsp;

---

## Invariant subspaces

A subspace $U$ of $V$ is *invariant* under a linear map $\, L : V \to V$ if 
$$
\uv \in U \qquad \Longrightarrow \qquad L(\uv) \in U.
$$
<br>

***Example: Polynomials and differentiation***

The set of polynomials forms a subspace of $\cinfs$

The polynomials of degree less than or equal to $n$, for some $n \in \mathbb{N}$, form a subspace of of the space of all polynomials, and of $\cinfs$.
<br>

Why degree less than or equal to $n$?
<br>

---

For one thing, scalar multiplication of any polynomial by 0 gives the zero function $\zv$, which is a zero-th order polynomial.

Less trivially, consider, for example, the sum of the quadratic (degree 2) polynomials
$$
p(x) = 3 \, x^2 - 2 \, x + 5 \sands q(x) = - 3 \, x^2 + 7 \, x.
$$
In this example, $p + q$ has degree 1:
$$
(p + q)(x) = \lp 3 \, x^2 - 2 \, x + 8 \rp + \lp - 3 \, x^2 + 7 \, x \rp 
= 5 \, x + 8.
$$
<br>

We need to include polynomials of lower degree to have closure under scalar multiplication and vector addition.
<br>
<br>
<br>
<br>
<br>

---

A polynomial can be expressed as a linear combination of monomials.

The monomials
$$
m_0(t) := 1 \sands \ m_k(t) := t^k \ \ \text{for} \ k \in \mathbb{N}
$$
have derivatives $\ D(m_0) = 0 \, m_0 = \zv.\ {}$ and
$$
m_k'(t) = k t^{k - 1} = k \, m_{k - 1}{t} \qquad \Longrightarrow\qquad D(m_k) = k \,m_{k - 1}  \qquad {\rm if} \ \ k > 0.
$$
<br>

Linearity of differentiation $\quad \Longrightarrow$
$$
\begin{aligned}
&D(a_k m_k + a_{k - 1} m_{k - 1} + \cdots + a_1 m_1 + a_0 m_0)\phantom{x_\int} \\
&\qquad = a_k D(m_k) + a_{k - 1} D(m_{k - 1}) + \cdots + a_1 D(m_1) + a_0 D(m_0) \phantom{x_\int}\\
&\qquad = a_k \, k \, m_{k - 1} +  a_{k - 1} (k - 1) m_{k - 1} + \cdots + a_1 m_0.
\end{aligned}
$$

---

***Another example:*** Differentiation of linear combinations of sine and cosine

$$
D(\sin) = \cos \sands  D(\cos) = -\sin 
$$
$\Longrightarrow\quad{}$ the subspace of $\cinfs$ consisting of all linear combinations of sine and cosine is invariant under differentiation.

More generally, the subspaces consisting of all linear combinations of $p(t) = \sin (r \, t)$ and $q(t) = \cos(r \, t)$, for som constant $r$ is invariant under differentiation.
<br>

***Yet another example:*** Scalar multiples of $f(t) = e^{r \, t}$, for some constant $r$.

$$
D(f) = r \, f.
$$

Invariant subspaces consisting of all scalar multiples of a single nonzero vector are so useful that they get their own special jargon. 

---

## Eigenvectors and eigenvalues

An *eigenvector* of a linear map $L: V \to V$ from a real vector space back into the same space is a nonzero vector $\xv$ satisfying
$$
L(\xv) = \lambda \, \xv
$$ 
for some scalar $\lambda$. 

$\lambda$ is called the *eigenvalue* of $L$ associated to $\xv$.

Any nonzero multiple of an eigenvector is also an eigenvector, with the same eigenvalue $\lambda$.

If $\xv$ is an eigenvector of $L$ with eigenvalue $\lambda$, then $\xv$ is an eigenvector of $L^k$ with eigenvalue $\lambda^k$, since
$$
L^k(\xv) = L^{k - 1}(L(\xv)) = L^{k - 1}(\lambda \, \xv) = \lambda \, L^{k - 1} (\xv)
$$
and so on.

---

### Example: Some eigenvectors of differentiation

$x(t) = e^{r \, t}$ is an eigenvector of the differentiation operator $D$, with eigenvalue $r$,
since
$$
(D(x))(t) = x'(t) = r \,e^{r \, t} = r \, x(t). \phantom{\int_y}
$$

$x(t) = e^{r \, t}$ is also an eigenvector of $D^2$, now with eigenvalue $r^2$, since
$$
D^2(x) = D(D(\xv)) = D(r \, x) = r \, D(x) = r (r \, x) = r^2 x.
$$
&nbsp;

Does $D^2$ have any eigenvectors with negative eigenvalues?

$$
x_1(t) = \cos( s \, t) \qquad {\rm and} \qquad x_2(t) = \sin( s \, t)
$$ 
are eigenvectors of $D^2$, with eigenvalue $-s^2$, for any $s \in \R$.

---

*Verify:*
$$
(D(x_1))(t) = x_1'(t) = (- s \,\sin(s \, t) ) = - s \, x_2(t)
$$
and
$$
(D(x_2))(t) = x_2'(t) = (s \,\sin(s \, t) ) = s \, x_1(t).
$$
&nbsp;
Differentiating again gives
$$
D^2(x_1) = D(D(x_1)) = D (- s \, x_2) = - s \, D(x_2) = -s (s \, x_1) = - s^2 \, x_1
$$
and
$$
D^2(x_2) = D(D(x_2)) = D (s \, x_1) = s \, D(x_1) = s (-s \, x_2) = - s^2 \, x_2.
$$
&nbsp;
Linear combinations of $x_1$ and $x_2$ form an invariant subspace of $\cinfs$ under $D$.

---

## Putting eigenvectors and invariant subspaces to work

When we solve a constant coefficient homogeneous linear second order ODE, 
we're really using eigenvectors and invariant subspaces of differentiation!

Let $\id: \cinfs \to \cinfs$ denote the identity map
$$
\id(f) := f \qquad \qquad \text{for any} \ f \in \cinfs.
$$
<br>

Using our new constructions and some constants $a, b, c \in \R$, define
$$
L := a \, D^2 + b \, D + c \, \id,
$$ 
i.e.
$$
L(x) = a \, x'' + b \, x' + c \, x  \qquad \text{for any}\ x \in \cinfs.
$$ 

---

${\displaystyle x(t) = e^{r \, t}}$ is an eigenvector of $D$, with eigenvalue $r$, so 
$$
x(t) = e^{r \, t} \qquad \Longrightarrow \qquad L(x) = \lp a \, r^2 + b \, r + c \rp x.
$$
Hence
$$x(t) = e^{r \, t} \in \text{ker} \, L \qquad \Longleftrightarrow \qquad a \, r^2 + b \, r + c = 0,$$
i.e. $\ L(x) = 0 \quad \Longleftrightarrow \quad r$ satisfies the characteristic equation determined by $L$.
<br>

A "cooperative" right hand side $f$ of a nonhomogeneous constant coefficient ODE 
$L(x) = f \ {}$ is one that belongs to a subspace of $\cinfs$ that 

- is invariant under differentiation, and 

- consists of all linear combinations of a small number of functions.
