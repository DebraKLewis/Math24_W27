### A population model: Per capita growth depending only on time

We often reason in terms of individuals when modeling populations.

A “per capita” (literally “per head”) birth (or death) rate is the rate of birth (or death) for a single animal. 
<br>

For example, the exponential population model assumes that the combined per capita birth and death rates $g$ is constant:
$$
\frac {x'}{x} = g \qquad \Longleftrightarrow \qquad x' = g \, x.
$$ 
<br>

Now consider a combined per capita birth and death rate $g$ that varies seasonally.

---

We've shown that the evolution equation 
$$
x' = g(t) \, x 
$$
is separable, with solutions
$$
x(t) = x_0 e^{G(t)},
$$
where $G$ satisfies $\ G' = g\  {}$ and $\ G(0) = 0$.
<br>

Special case: If we know that 
- $g(t) = s \cos \frac {\pi \,t} 2$, for some positive constant $s$,
- $x(0) = 50\ {}$ and $\ x(1) = 70$,

When is $x(t)$ greater than $x_0$? When is $x(t)$ less than $x_0$? 


---

Can we completely determine $x(t)$ for all $t$?
<br>

$$
\textstyle{G(t) = \frac {2 \, s} \pi  \, \sin \frac {\pi \,t} 2}
$$
is the antiderivative of $g$ satisfying $G(0) = 0$, so
$$
x(t) = x_0 e^{G(t)} = x_0 e^{\frac {2 \, s} \pi  \, \sin \frac {\pi \,t} 2}.
$$
<br>

$50 = x(0) = x_0\ {}$ and $70 = x(1) = x_0 e^{\frac {2 \, s} \pi  \, \sin \frac \pi 2}
= 50 e^{\frac {2 \, s} \pi}.$
<br>

Taking the natural log of both sides, 
$$
\ln 70 = \ln 50 +  \textstyle{\frac {2 \, s} \pi} \qquad \Longrightarrow \qquad
x(t) = x_0 e^{G(t)} = 50 \, e^{(\ln 70 - \ln 50)  \, \sin \frac {\pi \,t} 2}.
$$


---

![bg right:35% fit](/Images/concentric_circles.png)
### Level sets

The *level sets* of $F: \R^2 \to \R$ are the preimages of points in $\R$:
$$
F^{-1}(c) = \{(x, y) \in \R^2 : F(x, y) = c \}.
$$
&nbsp;

***Example:*** ${\displaystyle \ F(x, y) = x^2 + y^2}$

- The level set $\, F^{-1}(c)\,{}$ for $\,c > 0\,{}$ is the 
circle centered at the origin with radius $\,\sqrt{c}$.

- $F^{-1}(0) = \{ (0, 0)\}$

- $F^{-1}(c) = \emptyset, \ {}$ the empty set, if $\,c < 0$.

---

The upper (resp. lower) arc of each circle is the graph of a function $y_r^\pm: (-r, r) \to {\mathbb R}$
$$
y_r^+(x) = \sqrt{r^2 - x^2} \sands y_r^-(x) = -\sqrt{r^2 - x^2}.
$$
<br>

$$
\text{graph}(y_r^+) = \{ (x, y_r^+(x)) : -r < x < r \} = F^{-1}(r) \cap \{(x, y): y > 0 \}
$$
$$
\phantom{\int}\!\!\!\text{graph}(y_r^-) = \{ (x, y_r^-(x)) : -r < x < r \} = F^{-1}(r) \cap \{(x, y): y < 0 \}.
$$

Implicit differentiation of $\ x^2 + y(x)^2 = r^2\ {}$ gives
$$
2 \, x + 2 \, y(x) y'(x) = 0,
$$
which we can regroup as
$$
y'(x) = - \frac x {y(x)} \qquad \qquad  \text{if} \quad y(x) \neq 0.
$$

---

### Integral curves 

![bg right:38% fit](/Images/circles_direction_field2.png)

An *integral curve* $C$ of an ODE is a curve such that any function whose graph is a subset of $C$ is a solution of the ODE. 

Circles are integral curves of 
$$
y' = - \frac x y.
$$
but those circles aren't the graphs of solutions!
&nbsp;
When we find an implicit solution of an ODE, 
we need to remember that an algebraic solution of the equation need not be a trajectory of the ODE.

---

### Exact equations

$$
F(x, y(x)) = \text{constant} \qquad \Longleftrightarrow \qquad \frac {d \ }{dx} F(x, y(x)) = 0.
$$

The multivariable version of the Chain Rule gives
$$
\frac {d \ }{dx} F(x, y(x)) = \frac {\partial F}{\partial x} (x, y(x)) + 
\frac {\partial F}{\partial y} (x, y(x)) \frac {d y}{dx}(x),
$$
<br>

We can "reverse engineer" that $\, F(x, y) = c\, {}$ is an implicit solution of the ODE
$$
\frac {\partial F}{\partial x} (x, y) + 
\frac {\partial F}{\partial y} (x, y) y' = 0.
$$

The first step is to recognize that the ODE has that form!

---

Given a first order ODE in the form
$$
M(x, y) + N(x, y) y' = 0 
$$
or
$$
M(x, y) dx + N(x, y) dy = 0,
$$
we say that the ODE is *exact* if there's a function $F$ such that
$$
\frac {\partial F}{\partial x} = M \sands \frac {\partial F}{\partial y} = N.
$$
<br>

If the ODE is exact and $F$ is twice differentiable, then
$$
\frac {\partial M}{\partial y} = \frac {\partial \ }{\partial y} \lp \frac {\partial F}{\partial x} \rp 
= \frac {\partial^2 F}{\partial y \partial x}
= \frac {\partial^2 F}{\partial x \partial y}
= \frac {\partial \ }{\partial x} \lp \frac {\partial F}{\partial y} \rp 
= \frac {\partial N}{\partial x}. 
$$

---

If $M$ and $N$ are differentiable, but
$$
\frac {\partial M}{\partial y} \neq \frac {\partial N}{\partial x},
$$
the ODE is ***not*** exact.
<br>

### Example

$$
y \, \cos x + 2 \, x \, e^y + \lp \sin x + x^2 e^y - 7 \rp y' = 0.
$$

Differentiation is linear, so we can reason term by term!

We can try to reverse engineer via "educated guesses", pairing terms multiplying $y'$ with corresponding terms not multiplying $y'$.

---

$$
y \, \cos x + 2 \, x \, e^y + \lp \sin x + x^2 e^y - 7 \rp y' = 0.
$$
<br>

$$
\frac {\partial \ }{\partial x} \lp y \, \sin x \rp = y \, \cos x 
\sands \frac {\partial \ }{\partial y} \lp y \, \sin x \rp = \sin x,
$$
$$
\frac {\partial \ }{\partial x} \lp x^2 e^y \rp = 2 \, x \, e^y
\sands \frac {\partial \ }{\partial y} \lp x^2 e^y \rp = x^2 e^y,
$$
$$
\frac {\partial \ }{\partial x} \lp 7\,y \rp = 0
\sands \frac {\partial \ }{\partial y} \lp 7\,y  \rp = 7,
$$
so
$$
F(x, y) = y \, \sin x + x^2 e^y - 7\,y
$$
&nbsp;
gives the implicit solutions $F(x, y) = c$.

---

### Meta-example: separable ODEs

Ignoring complications when $\, h(y) = 0$, we can put
$$
y' = g(x) h(y)
$$
into the form
$$
- g(x) + \frac 1 {h(y)} y' = 0,
$$
i.e. 
$$
M(x, y) = - g(x) \sands N(x, y) = \frac 1 {h(y)}.
$$

Since $M$ doesn't depend on $y$ and $N$ doesn't depend on $x$, we have
$$
\frac {\partial M}{\partial y} = 0 = \frac {\partial N}{\partial x}.
$$

---

We've seen that 
$$
r(y) = G(x) + c
$$
is an implicit solution of the separable ODE for any choices of antiderivatives $G$ of $g$ 
and $r$ of ${\displaystyle \frac 1 h}$, and any constant $c$.
&nbsp;
If we define
$$
F(x, y) = r(y) - G(x),
$$
then
$$
F^{-1}(c) = \{ (x, y) \in \R^2 : r(y) = G(x) + c \},
$$
so the implicit solutions correspond to level sets of $F$.

---

***Protip:*** The solution process for exact ODEs can be applied to separable ODEs, 
but it's usually easier to treat separable ODEs as such!
<br>
Linear homogeneous first order ODEs are separable, and hence exact, but it saves time and effort to recognize them as linear homogenous, and then plug into the appropriate template. 


---

### The solution process for exact ODEs

When working with a functions of a single variable, the Fundamental Theorem of Calculus tells us that 
- the derivative of an antiderivative is the function we started with
- an antiderivative of the derivative differs from the original function by a constant.
&nbsp;

If we "freeze" all but one of our variables, we can apply the Fundamental Theorem of Calculus to partial derivatives, *but* the "constant" is a function of the frozen variables.
&nbsp;
$$
\int^x \frac {\partial F}{\partial x}(u, y) du + c(y)
= F(x, y) = \int^y \frac {\partial F}{\partial y}(x, u) du + \tilde c(x).
$$

---

If we're trying to find $F$ such that
$$
\frac {\partial F}{\partial x} = M \sands \frac {\partial F}{\partial y} = N,
$$
given $M$ and $N$, we don't need to find both antiderivatives and both functions $c$ and $\tilde c$.
<br>

We can either find a function $c$ such that 
$$
F(x, y) = \int^x M(u, y) du + c(y) \qquad \text{satisfies} \qquad 
\frac {\partial F}{\partial y} = N,
$$
since the Fundamental Theorem of Calculus $\ \Longrightarrow\ {}$ $F$ also satisfies $\, {\displaystyle \frac {\partial F}{\partial x} = M}$,
or...

---

find a function $\tilde c$ such that 
$$
F(x, y) = \int^y N(x, u) du + \tilde c(x) \qquad \text{satisfies} \qquad 
\frac {\partial F}{\partial x} = M,
$$
since the Fundamental Theorem of Calculus guarantees that *this* $F$ satisfies $\,{\displaystyle  \frac {\partial F}{\partial y} = N}$.
<br>

Both pathways lead to the same solution.


---

### Example

$$
2 \, x + y + (x - 1) y' = 0 \sands y(0) = 1.
$$
We have 
$$
M(x, y) = 2 \, x + y \sands N(x,y) = x - 1.
$$

$$
\frac {\partial M}{\partial y}(x, y) = 1 = \frac {\partial N}{\partial x}(x, y).
$$
So far, so good.
<br>

First try finding an antiderivative of $N$ with respect to $y$:
$$
\int_0^y (x - 1) du = (x - 1) u |_0^y = (x - 1)y.
$$

---

Now find a function $c$ satisfying
$$
2 \, x + y = M(x, y) = \frac {\partial \ }{\partial x} \lp (x - 1)y + c(x) \rp = y + c'(x),
$$
<br>

$$
c(x) = x^2 \qquad \text{satisfies} \qquad c'(x) = 2 \, x.
$$

Set
$$
F(x, y) = (x - 1)y + c(x) = (x - 1)y + x^2.
$$
&nbsp;
Now for the initial condition $y(0) = 1$.
$$
F(0, 1) = -1,
$$
so the solution $y$ we seek takes values in $F^{-1}(-1)$. 

---

Solving
$$
-1 = (x - 1)y + x^2
$$
for $y$ gives
$$
y(x) = \frac {x^2 + 1}{1 - x}.
$$


---

We could have tackled the example by finding an antiderivative of $M$ with respect to $x$:
$$
\int_0^x 2 \, u + y du = u^2 + y \, u |_0^x = x^2 + y \, x.
$$
&nbsp;
Now find a function $\tilde c$ satisfying
$$
x - 1 = N(x, y) = \frac {\partial \ }{\partial y} \lp x^2 + y \, x + \tilde c(y) \rp 
= x + \tilde c'(y).
$$

$$
\tilde c(y) = - y
\qquad \text{satisfies} \qquad \tilde c'(y) = -1.
$$

This choice of $\tilde c$ gives
$$
F(x, y) = x^2 + y \, x + \tilde c(y) = x^2 + y \, x - y = x^2 + (x - 1) y
$$
as before.