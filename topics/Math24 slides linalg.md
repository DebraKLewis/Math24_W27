---
marp: true
enumerate: true
---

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

Heads up! A bold face number 0 is typically used to denote the zero vector $z$.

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

The zero vector $z$ is the constant function $z(t) = 0$ for all $t$.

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

## A simple example

Find the solution of the second order linear IVP
$$
x'' = 2 \qquad \qquad x(0) = 5.
$$
If we take $t$ as our independent variable, then one particular solution of $x'' = 2$ is $x_p(t) = t^2$, but that function doesn't satisfy the initial condition $x(0) = 5$.

Let's use the solutions of the corresponding homogenous equation to modify that function.

The homogeneous equation $y'' = 0$ has solutions $y(t) = a \, t + b$ for any constants $a, b$. 

To put this into the framework we're developing, the monomials 
$$
m_0(t) = 1 \qquad {\rm and} \qquad m_1(t) = t
$$
satisfy
$$
D^2(m_0) = m_0'' = z\qquad {\rm and} \qquad D^2 (m_1) = m_1'' = z, 
$$
where $z(t) = 0$ for all $t$ is the zero function.

---

The function
$$
x_p + a \, m_1 + b \, m_0 \qquad \qquad (x_p + a \, m_1 + b \, m_0) (t) = t^2 + a \, t + b
$$
satisfies the differential equation and has initial value
$$
(x_p + a \, m_1 + b \, m_0)(0) = x(0) + a \, m_1(0) + b \, m_0(0) = 0 + 0 + b,
$$
so setting $b = 5$ gives a solution of the IVP for any choice of $a$. 

We could add the extra initial condition $x'(0) = 3$. Since
$$
(x_p + a \, m_1 + b \, m_0)'(0) = x_p'(0) + a \, m_1'(0) + b \, m_0'(0) = 0 + a + 0,
$$
setting $a = 3$ gives a function 
$$
x = x_p + 3 \, m_1 + 5 \, m_0 \qquad \qquad x(t) = t^2 + 3 \, t + 5
$$
satisfying $x'' = 2$, $x(0) = 5$, and $x'(0) = 3$.

---


## Differentiation is linear

Let $V$ be the set of all smooth functions $f: {\mathbb R} \to {\mathbb R}$.  
($f$ is smooth if $f$ can be differentiated arbitrarily many times.)

$V$ is a real vector space with the following operations:
- *Scalar multiplication.*  $(a \, f)(t) = a \, f(t)$.  
Evaluate the rescaled function by evaluating the function and then rescaling the output.
- *Vector addition.* $(f + g)(t) = f(t) + g(t)$.  
Evaluate the sum by evaluating each summand, then summing the outputs.

The zero vector $z$ is the constant function $z(t) = 0$ for all $t$.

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

### *Heads up!*   Antidifferentiation isn't quite linear

The obstacle keeping antidifferentiation from being a linear map isn't so much that it's not linear,  
but that it's not a map.

Antiderivatives aren't unique! A map needs to assign each input one output.  

If $F$ is an antiderivative of $f$ and $G$ is an antiderivative of $g$, then $a\, F + b \, G$ is an antiderivative of $a\, f + b \, g$, since linearity of differentiation implies that
$$
\begin{aligned}
\frac {d \ }{d\xv} (a\, F + b \, G) (\xv) &= \frac {d \ }{d\xv} (a\, F(\xv) + b \, G(\xv)) \\ 
&= a\, \frac {d F}{d\xv}(\xv) + b \, \frac {d G}{d\xv}(\xv) \\
&= a \, f(\xv) + b \, g(\xv) \\
&= (a \, f + b \, g)(\xv).
\end{aligned}
$$

---

***Side observation:***  
The non-uniqueness of antiderivatives is the reason why first integrating, then differentiating gets you back the function you started with (Fundamental Theorem of Calculus), but first differentiating, then integrating only gets you back to where you stated up to a constant.

---

## A simple example

Find the solution of the second order linear IVP
$$
\xv'' = 2 \qquad \qquad \xv(0) = 5.
$$
If we take $t$ as our independent variable, then one particular solution of $\xv'' = 2$ is $\xv_p(t) = t^2$, but that function doesn't satisfy the initial condition $\xv(0) = 5$.

Let's use the solutions of the corresponding homogenous equation to modify that function.

The homogeneous equation $y'' = 0$ has solutions $y(t) = a \, t + b$ for any constants $a, b$. 

To put this into the framework we're developing, the monomials 
$$
m_0(t) = 1 \qquad {\rm and} \qquad m_1(t) = t
$$
satisfy
$$
D^2(m_0) = m_0'' = z\qquad {\rm and} \qquad D^2 (m_1) = m_1'' = z, 
$$
where $z(t) = 0$ for all $t$ is the zero function.

---

The function
$$
\xv_p + a \, m_1 + b \, m_0 \qquad \qquad (\xv_p + a \, m_1 + b \, m_0) (t) = t^2 + a \, t + b
$$
satisfies the differential equation and has initial value
$$
(\xv_p + a \, m_1 + b \, m_0)(0) = \xv(0) + a \, m_1(0) + b \, m_0(0) = 0 + 0 + b,
$$
so setting $b = 5$ gives a solution of the IVP for any choice of $a$. 

We could add the e\xvtra initial condition $\xv'(0) = 3$. Since
$$
(\xv_p + a \, m_1 + b \, m_0)'(0) = \xv_p'(0) + a \, m_1'(0) + b \, m_0'(0) = 0 + a + 0,
$$
setting $a = 3$ gives a function 
$$
\xv = \xv_p + 3 \, m_1 + 5 \, m_0 \qquad \qquad \xv(t) = t^2 + 3 \, t + 5
$$
satisfying $\xv'' = 2$, $\xv(0) = 5$, and $\xv'(0) = 3$.

---

## How do integrating factors fit in with this?

On Wednesday, we worked with linear first order ODEs
$$
\xv'(t) + p(t) \xv(t) = f(t).
$$
That ODE is homogenous if $f = z$, the zero function, and non-homogeneous if $f \neq z$.  
($f$ can equal 0 for some input values without equalling the function $z$ that outputs 0 for all inputs.)

I included a constant of integration into my antiderivatives $m$, so that I was actually using the same symbol $m$ for the entire family of antiderivatives. 

If I/we just chose *one particular* antiderivative $m_p$, we'd only get one particular solution $\xv_p$ of the nonhomogeneous ODE. 

To find the rest of the solutions, we would solve the associated homogeneous problem
$$
\xv' + p \, \xv = \zv \qquad \quad {\rm i.e.} \qquad \quad \xv'(t) + p(t) \xv(t) = f(t).
$$

---


***Foreshadowing***:  
In vector-matrix notation
$$
\matx{x_1 \\ x_2}' =
\matx{0 & - s \\ s & 0}\matx{\xv_1 \\ \xv_2}.
$$