## Shortest linear algebra course *ever*:

A *real vector space* is a set $V$ equipped with two operations and a few properties.  
Elements of a vector space $V$ are called *vectors*.

- *Scalar multiplication.* Any vector $\xv$ in $V$ can be *rescaled* by any real number $a$. 
The rescaling $a \, \xv$ of $\xv$ by $a$ belongs to $V$, and $\ a(b \, \xv)= (a \, b) \xv$.
- *Vector addition.* Any two vectors $\xv$ and $y$ in $V$ can be *added* together.   
The sum $\xv + y$ belongs to $V$. 
- Vector addition is *commutative*: $\xv + \yv = \yv + \xv$ 
- Vector addition is *associative*: $(\xv + \yv) + \wv = \xv + (\yv + \wv)$ 
- There is a *zero vector* $\zv$ of $V$ such that for any $\xv \in V$, $\xv + \zv = \xv$.
- Scalar multiplication is *distributive*: for any scalars $a, b \in {\mathbb R}$ and vectors $\xv$ and $y \in V$
$$
(a + b) \xv = a \, \xv + b \, \xv \qquad {\rm and} \qquad a (\xv + \yv) = a \, \xv + a \, \yv.
$$

---

Heads up! A bold face number $\mathbf{0}$ is typically used to denote the zero vector $\zv$.

The distributive property implies that for any scalar $a$ and any vector $\xv$
$$
a \, \zv = \zv \sands
0 \, \xv = \zv.
$$

### Linear combinations and maps

A *linear combination* of two vectors $\xv$ and $\yv$ of $V$ has the form
$$
a \, \xv + b \, \yv \qquad \qquad \text{for} \qquad a, b \in \R.
$$

A linear combination of $n$ elements $\xv_1, \ldots, \xv_n$ of $V$ has the form
$$
a_1 \, \xv_1 + a_2 \, \xv_2 + \cdots + a_n \, \xv_n \qquad \text{for} \qquad a_1, \ldots,  a_n \in \R.
$$
&nbsp;
A map $L: V \to W$ between vector spaces $V$ and $W$ is called *linear* if 
$$
L(a \, \xv + b \, \yv) = a \, L(\xv) + b \, L(\yv)
$$
for all $\xv, \yv \in V$ and $a, b \in \R$. 

---

### A very familiar example: $\R^n$ 

The set of vectors with $n$ real components
$$
\xv = \matx{x_1 \\ x_2 \\ \vdots \\ x_n}, \qquad \qquad x_j \in \R, j = 1, \ldots, n,
$$
with componentwise addition, scalar multiplication, and zero vector
$$
\xv + \yv = \matx{x_1 + y_1 \\ x_2 + y_2 \\ \vdots \\ x_n + y_n}, \qquad

a \, \xv = \matx{a \, x_1 \\ a \, x_2 \\ \vdots \\ a \, x_n}, \sands
\zv = \matx{0 \\ 0 \\ \vdots \\ 0}
$$
is a vector space, denoted $\R^n$.

---

Given a $\ k \times n$ real matrix $A$, with columns $\av_1, \cdots, \av_n$, matrix-vector multiplication 
$$
A \xv = x_1 \av_1 + \cdots + x_n \av_n
$$
is a linear map from $\R^n$ to $\R^k$.
&nbsp;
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
&nbsp;

---

### Another very familiar example: functions with domain $\R$ and codomain $\R^n$ 

Let $V$ be the set of all smooth functions $\fv: \R \to \R^n$.  
($\fv$ is smooth if $\fv$ can be differentiated arbitrarily many times.)

$V$ is a real vector space with the following operations:
- *Scalar multiplication.*  $(a \, \fv)(t) = a \, \fv(t)$.  
To evaluate the rescaled function, evaluate the original function and then rescale the output.
- *Vector addition.* $(\fv + \gv)(t) = \fv(t) + \gv(t)$.  
Evaluate the sum by evaluating each summand, then summing the outputs.

The zero vector is the constant function $\zv(t) = \mathbf{0}$ for all $t._\phantom{\int}$
&nbsp;
By construction, evaluation at a point $t$ is a linear map $E_t: V \to \R^n$
$$
E_t(\fv) = \fv(t).
$$

---

Differentiation is a linear map $D: V \to V$.

$$
D(\fv) = \fv', \qquad {\rm i.e.} \qquad (D(\fv))(t) =\frac {d\fv}{dt} (t).
$$

If $a, b \in \R$ and $\fv, \gv \in V$, then 
$$
\frac {d \ }{dt}(a \, \fv + b \, \gv)(t) = a \, \frac {d\fv}{dt}(t) + b\, \frac {d\gv}{dt}(t).
$$

More concisely, 
$$
D(a \, \fv + b \, \gv) = a \, D(\fv) + b \, D(\gv).
$$

<br/>

Differentiating twice (or $n$ times) is also a linear map.
$$
D^2 (\fv) = D(D(\fv)) = (\fv')' = \fv'', \qquad {\rm i.e.} \qquad (D^2(\fv))(t) = \frac {d^2\fv}{dt^2} (t).
$$

***Jargon:*** A linear map between vector spaces of functions is often called a *linear operator*.

---

### *Heads up!*   Antidifferentiation isn't linear

Antidifferentiation from being a linear map isn't just that it's not linear, but that it's not even a map from functions to functions.

Antiderivatives aren't unique! A map needs to assign each input one output.  
&nbsp;
If you first integrate, then differentiate, you get back the function you started with (Fundamental Theorem of Calculus), but first differentiating, then integrating only gets you back to where you started up to a constant.
&nbsp;
&nbsp;
&nbsp;
&nbsp;

---

## Subspaces

A *subspace* of a vector space $V$ is a subset $U$ of $V$ that is itself a vector space under the same operations of addition and scalar multiplication defined on $V$. 

A subset $U$ of $V$ is a subspace of $V$ if

1. ***Zero vector***: The zero vector of $V$ is an element of $U$.
2. ***Closure under vector addition***: For any vectors $\uv, \vv \in U$, the vector $\uv + \vv \in U$.
3. ***Closure under scalar multiplication***: For any vector $\uv \in U$ and scalar $s$, $s \, \uv \in U$.

&nbsp;
***Very important example:*** the *kernel* (nullspace) of a linear map

Given a linear map $L: V \to W$, the set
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

***Example: The kernel of differentiation of smooth functions***

The kernel of $D: V \to V$ is the subspace of constant functions.
&nbsp;

---

### Invariant subspaces

A subspace $U$ of $V$ is *invariant* under a linear map $\, L : V \to V$ if 
$$
\uv \in U \qquad \Longrightarrow \qquad L(\uv) \in U.
$$

***Example: Polynomials***

The polynomials of degree less than or equal to $n$, for some $n \in \mathbb{N}$ form an invariant subspace of the space of smooth scalar functions.

If $m_k(t) = t^k$, $k \in \mathbb{N}$, and $m_0(t) = 1$, then
$$
m_k'(t) = k t^{k - 1} = k \, m_{k - 1}{t} \qquad \Longrightarrow\qquad D(m_k) = k \,m_{k - 1}  \qquad {\rm if} \ \ k > 0
$$
and $\ D(m_0) = \zv.\ {}$ 
$$
\begin{aligned}
&D(a_k m_k + a_{k - 1} m_{k - 1} + \cdots + a_1 m_1 + a_0 m_0)\phantom{x_\int} \\
&\qquad = a_k D(m_k) + a_{k - 1} D(m_{k - 1}) + \cdots + a_1 D(m_1) + a_0 D(m_0) \phantom{x_\int}\\
&\qquad = a_k \, k \, m_{k - 1} +  a_{k - 1} (k - 1) m_{k - 1} + \cdots + a_1 m_0.
\end{aligned}
$$

---

## Eigenvectors and eigenvalues

An *eigenvector* of a linear map $L: V \to V$ from a real vector space back into the same space is a nonzero vector $\xv$ satisfying
$$
L(\xv) = \lambda \, \xv
$$ 
for some scalar $\lambda$. $\lambda$ is called the *eigenvalue* of $L$ associated to $\xv$.

Any nonzero multiple of an eigenvector is also an eigenvector, with the same eigenvalue $\lambda$.

If $k \in {\mathbb N} = \{1, 2, 3, \ldots \}$, $L^k$ is the map obtained by composing $L$ with itself $k$ times:
$$
L^2(\xv) = L(L(\xv)),  \qquad L^3(\xv) = L(L(L(\xv))), \qquad {\rm etc.}
$$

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
(D(x))(t) = x'(t) = r \,e^{r \, t} = r \, x(t).
$$
&nbsp;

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
Linear combinations of $x_1$ and $x_2$ form an invariant subspace of $V$ under $D$.

---

## Putting eigenvectors and invariant subspaces to work

When we solve a constant coefficient homogeneous linear second order ODE, 
we're really using eigenvectors and invariant subspaces of differentiation!

Using our new constructions,
$$
a \, x'' + b \, x' + c \, x = L(x) \qquad \text{for}\qquad
L = a \, D^2 + b \, D + c \, \id.
$$ 

Here $\id(x) = x$ is the identity map, which outputs the input without changing it.
&nbsp;
$$
x(t) = e^{r \, t} \qquad \Longrightarrow \qquad L(x) = \lp a \, r^2 + b \, r + c \rp x,
$$
and hence 
$$x(t) = e^{r \, t} \in \text{ker} \, L \qquad \Longleftrightarrow \qquad a \, r^2 + b \, r + c = 0.$$
&nbsp;
&nbsp;