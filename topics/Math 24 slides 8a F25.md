## Shortest linear algebra course *ever*:

A *real vector space* is a set $V$ equipped with two operations and a few properties.  
Elements of a vector space $V$ are called *vectors*.

- *Scalar multiplication.* Any vector $x$ in $V$ can be *rescaled* by any real number $a$. 
The rescaling $a \, x$ of $x$ by $a$ belongs to $V$, and $\ a(b \, x)= (a \, b) x$.
- *Vector addition.* Any two vectors $x$ and $y$ in $V$ can be *added* together.   
The sum $x + y$ belongs to $V$. 
- Vector addition is *commutative*: $x + y = y + x$ 
- Vector addition is *associative*: $(x + y) + w = x + (y + w)$ 
- There is a *zero vector* $z$ of $V$ such that for any $x \in V$, $x + z = x$.
- Scalar multiplication is *distributive*: for any scalars $a, b \in {\mathbb R}$, and any vectors $x$ and $y$ of $V$
$$
(a + b) x = a \, x + b \, x \qquad {\rm and} \qquad a (x + y) = a \, x + a \, y.
$$

---

Heads up! The number 0 is typically used to denote the zero vector $z$.

The distributive property implies that for any scalar $a$ and any vector $x$
$$
a \, z = z \qquad \quad {\rm and} \qquad \quad
0 \, x = z.
$$

A *linear combination* of two vectors $x$ and $y$ of $V$ has the form
$$
a \, x + b \, y 
$$
for some scalars $a, b \in {\mathbb R}$.

A linear combination of $n$ elements $x_1, \ldots, x_n$ of $V$ has the form
$$
a_1 \, x_1 + a_2 \, x_2 + \cdots + a_n \, x_n 
$$
for some scalars $a_1, \ldots,  a_n\in {\mathbb R}$.

A map $L: V \to W$ between vector spaces $V$ and $W$ is called *linear* if 
$$
L(a \, x + b \, y) = a \, L(x) + b \, L(y)
$$
for all $x, y \in V$ and $a, b \in {\mathbb R}$. 

---

## Linear equations

A *linear equation* on a vector space $V$ has the form
$$
L(x) = r
$$
for some linear map $L:  \to V$, vector $r \in V$, and unknown $x \in V$. 

A linear equation is *homogeneous* if the right hand side equals $z$, the zero vector. 

Any linear combination of solutions of the homogeneous equation $L(x) = z$ is also a solution of the homogenous equation.

If $L(x) = z$ and $L(y) = z$, then for any scalars $a, b \in {\mathbb R}$
$$
\begin{aligned}
L(a \, x + b \, y) &= a\, L(x) + b \, L(y) \\
&= a \, z + b \, z \\
&= z + z\\
&= z.
\end{aligned}
$$

---

## Families of solutions

We can use a solution of the corresponding homogenous equation to create a family of solutions of a non-homogenous equation from one particular solution:

If $L(x) = r$ and $L(y) = z$, then for any scalars $a, b \in {\mathbb R}$
$$
\begin{aligned}
L(a \, x + b \, y) &= a\, L(x) + b \, L(y) \\
&= a \, r + b \, z \\
&= r + z\\
&= r.
\end{aligned}
$$

More generally, if $L(x) = r$ and there are vectors $y_1\ldots, y_k$ satisfying $L(y_j) = z$  
for $j = 1, \ldots, k$,  then for any scalars $a_1, \ldots, a_k$,
$$
\begin{aligned}
L(x + a_1 y_1 + a_2 y_2 + \cdots + a_n  y_n) &= L(x) + a_1 L(y_1) + a_2 L(y_2) + \cdots + a_n  L(y_n)\\
&= r + a_1 z + a_2 z + \cdots + a_n z \\
&= r.
\end{aligned}
$$

---

## Differentiation is linear

Let $V$ be the set of all smooth functions $f: {\mathbb R} \to {\mathbb R}$.  
($f$ is smooth if $f$ can be differentiated arbitrarily many times.)

$V$ is a real vector space with the following operations:
- *Scalar multiplication.*  $(a \, f)(t) = a \, f(t)$.  
Evaluate the rescaled function by evaluating the function and then rescaling the output.
- *Vector addition.* $(f + g)(t) = f(t) + g(t)$.  
Evaluate the sum by evaluating each summand, then summing the outputs.

The zero $z$ is the constant function $z(t) = 0$ for all $t$.

By construction, evaluation at a point $t$ is a linear map $E_t: V \to {\mathbb R}$
$$
E_t(f) = f(t).
$$
---

Differentiation determines a linear map from $D: V \to V$.
$$
D(f) = f', \qquad {\rm i.e.} \qquad (D(f))(t) =\frac {df}{dt} (t).
$$

If $a, b \in {\mathbb R}$ and $f, g \in V$, then 
$$
\frac {d \ }{dt}(a \, f + b \, g)(t) = a \, \frac {df}{dt}(t) + b\, \frac {dg}{dt}(t).
$$

More concisely, 
$$
D(a \, f + b \, g) = a \, D(f) + b \, D(g).
$$

<br/>

Differentiating twice (or $n$ times) is also a linear map.
$$
D^2 (f) = D(D(f)) = (f')' = f'', \qquad {\rm i.e.} \qquad (D^2(f))(t) = \frac {d^2f}{dt^2} (t).
$$

***Jargon:*** A linear map between vector spaces of functions is often called a *linear operator*.


---

### Example: differentiating polynomials

Let $m_k: {\mathbb R} \to {\mathbb R}$ denote the monomial $\ m_k(t) = t^k$.

We know that
$$
m_k'(t) = k t^{k - 1} = k \, m_{k - 1}{t}, \qquad {\rm i.e.} \qquad D m_k = k \,m_{k - 1}  \qquad {\rm if} \ \ k > 0
$$
and $\ m_0' = 0.\ {}$ Hence if 
$$
p = a_k m_k + a_{k - 1} m_{k - 1} + \cdots + a_1 m_1 + a_0 m_0
$$
i.e.
$$p(t) = a_k t^k + a_{k - 1} t^{k - 1} + \cdots + a_1 t + a_0, 
$$
then 
$$
D(p) = a_k \, k \, m_{k - 1} +  a_{k - 1} (k - 1) m_{k - 1} + \cdots + a_1 m_0.
$$

---

## *Heads up!*   Antidifferentiation isn't quite linear

The obstacle keeping antidifferentiation from being a linear map isn't so much that it's not linear,  
but that it's not a map.

Antiderivatives aren't unique! A map needs to assign each input one output.  

If $F$ is an antiderivative of $f$ and $G$ is an antiderivative of $g$, then $a\, F + b \, G$ is an antiderivative of $a\, f + b \, g$, since linearity of differentiation implies that
$$
\begin{aligned}
\frac {d \ }{dx} (a\, F + b \, G) (x) &= \frac {d \ }{dx} (a\, F(x) + b \, G(x)) \\ 
&= a\, \frac {d F}{dx}(x) + b \, \frac {d G}{dx}(x) \\
&= a \, f(x) + b \, g(x) \\
&= (a \, f + b \, g)(x).
\end{aligned}
$$

---

***Side observation:***  
The non-uniqueness of antiderivatives is the reason why first integrating, then differentiating gets you back the function you started with (Fundamental Theorem of Calculus), but first differentiating, then integrating only gets you back to where you stated up to a constant.

---

## How do integrating factors fit in with this?

On Wednesday, we worked with linear first order ODEs
$$
x'(t) + p(t) x(t) = f(t).
$$
That ODE is homogenous if $f = z$, the zero function, and non-homogeneous if $f \neq z$.  
($f$ can equal 0 for some input values without equalling the function $z$ that outputs 0 for all inputs.)

I included a constant of integration into my antiderivatives $m$, so that I was actually using the same symbol $m$ for the entire family of antiderivatives. 

If I/we just chose *one particular* antiderivative $m_p$, we'd only get one particular solution $x_p$ of the nonhomogeneous ODE. 

To find the rest of the solutions, we would solve the associated homogeneous problem
$$
x' + p \, x = z \qquad \quad {\rm i.e.} \qquad \quad x'(t) + p(t) x(t) = f(t).
$$

---

***Recap from Wednesday:*** 

If $P$ is an antiderivative of $p$, then $r = e^P$ is an integrating factor for the ODE.

If $m$ is an antiderivative of the product $r \, f$, then 
$$
x(t) = \frac {m(t)}{r(t)}
$$
satisfies
$$
r \, f = m' = (r \, x)' = r \, x' + r' \, x = r (x' + p \, x),
$$
and hence $\ x' + p \, x = f$.

If $f$ is the zero function $z$, then any antiderivative $m$ of 
$$
r \, f = r \, z = z
$$ 
is a constant function.  

<br/>

---

Hence the solutions of the homogeneous problem have the form
$$
x(t) = \frac {m(t)}{r(t)} = \frac c {e^{P(t)}} = c \, e^{-P(t)}
$$ 
for some constant $c$.

To use our new jargon and notation, every solution of the first order nonhomogeneous ODE
$$
x'(t) + p(t) x(t) = f(t)
$$
is the vector sum of the particular solution and a scalar multiple of a (nonzero) solution of the associated homogeneous ODE, and hence has the form 
 $$
 x = x_p + c \, m_0,
$$
where $x_p$ is our particular solution and $m_0(t) = 1$ for all $t$ is the zero-th order monomial.

---

### A second order example we've seen before 
(Not covered in class on Friday - we'll revisit it next week.)

$$x'' - 4 \, x = - \sin t.$$

Let's make an educated/inspired guess of a particular solution. 

The second derivative of $\sin t$ is $-\sin t$, so plugging $\sin t$ into the left hand side gives

$$\frac {d^2 \ }{dt^2} \sin t - 4 \, \sin t  = - \sin t - 4 \, \sin t = - 5 \sin t.
$$
Close, but no cigar. 

However, since the left hand side is linear, we know without needing to redo the calculations that $\ x_p(t) = \frac 1 5 \sin t \ {}$ is a solution.

Now we need the solutions of the homogenous equation 
$$
x'' - 4 \, x = z, \qquad \quad {\rm i.e.} \qquad \quad  x'' = 4 \, x.
$$

---

$$
y_1(t) = e^{-2 \, t}\qquad \quad {\rm and} \qquad \quad  y_2(t) = e^{2 \, t}
$$
are two solutions of the homogeneous equation, so 
$$x = x_p + c_1 y_1 + c_2 y_2, \qquad \quad {\rm i.e.} \qquad \qquad
x(t) = \frac {\sin t} 5 + c_1 e^{-2 \, t} + c_2 e^{2 \, t} $$
is a solution for arbitrary constants $c_1, c_2$.

Are there others?

$$
x(0) = c_1 + c_2 \qquad \quad {\rm and} \qquad \quad x'(0) = \frac 1 5 + 2 (c_2 - c_1).
$$
Since we can find $c_1$ and $c_2$ satisfying those equations for any choice of $x(0)$ and $x'(0)$, the uniqueness theorem tells us that we've found all of the solutions. 

---

## Eigenvectors and eigenvalues

An *eigenvector* of a linear map $L: V \to V$ from a real vector space back into the same space is a nonzero vector $x$ satisfying
$$
L(x) = \lambda \, x
$$ 
for some scalar $\lambda$. $\lambda$ is called the *eigenvalue* of $L$ associated to $x$.

Any nonzero multiple of an eigenvector is also an eigenvector, with the same eigenvalue $\lambda$.

If $k \in {\mathbb N} = \{1, 2, 3, \ldots \}$, $L^k$ is the map obtained by composing $L$ with itself $k$ times:
$$
L^2(x) = L(L(x)),  \qquad L^3(x) = L(L(L(x))), \qquad {\rm etc.}
$$

If $x$ is an eigenvector of $L$ with eigenvalue $\lambda$, then $x$ is an eigenvector of $L^k$ with eigenvalue $\lambda^k$, since
$$
L^k(x) = L^{k - 1}(L(x)) = L^{k - 1}(\lambda \, x) = \lambda \, L^{k - 1} (x)
$$
and so on.

---

### Example: Some eigenvectors of differentiation

$x(t) = e^{r \, t}$ is an eigenvector of the differentiation operator $D$, with eigenvalue $r$,
since
$$
(D(x))(t) = x'(t) = r \,e^{r \, t} = r \, x(t).
$$

$x(t) = e^{r \, t}$ is also an eigenvector of $D^2$, now with eigenvalue $r^2$, since
$$
D^2(x) = D(D(x)) = D(r \, x) = r \, D(x) = r (r \, x) = r^2 x.
$$
<br/>

Does $D^2$ have any eigenvectors with negative eigenvalues?

$$
x_1(t) = \cos( s \, t) \qquad {\rm and} \qquad x_2(t) = \sin( s \, t)
$$ 
are eigenvectors of $D^2$, with eigenvalue $-s^2$, for any $s \in {\mathbb R}$.

---

$$
(D(x_1))(t) = x_1'(t) = (- s \,\sin(s \, t) ) = - s \, x_2(t)
$$
and
$$
(D(x_2))(t) = x_2'(t) = (s \,\sin(s \, t) ) = s \, x_1(t).
$$
Differentiating again gives
$$
D^2(x_1) = D(D(x_1)) = D (- s \, x_2) = - s \, D(x_2) = -s (s \, x_1) = - s^2 \, x_1
$$
and
$$
D^2(x_2) = D(D(x_2)) = D (s \, x_1) = s \, D(x_1) = s (-s \, x_2) = - s^2 \, x_2.
$$

***Foreshadowing***:  
In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]' =
\Biggl [\begin{array}{cc} 0 & - s \\ s & 0  \end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$

---


