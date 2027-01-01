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

## Putting eigenvectors to work

Consider the homogeneous linear ODE 
$$
x'' - b \, x = 0, \qquad {\rm i.e.} \qquad D^2(x) = b \, x.
$$

If $b > 0$, set $r = \sqrt{b}.\ {}$ Then $x(t) = e^{r \, t}\ {}$ is a solution of the ODE, since
$$
x'' = r^2 \, x = b \, x.
$$
Any scalar multiple of $x$ is also a solution.

If $b < 0$, set $s = \sqrt{-b}.\ {}$ Then $x_1$ and $x_2$ are solutions of the ODE, since
$$
x_j'' = - s^2 \, x_j = - (-b) x_j = b \, x_j.
$$
for $j = 1, 2$. Any linear combination of $x_1$ and $x_2$ is also a solution.

Finally, if $b = 0$, $x(t) = v_0 t + x_0$ is a solution for any values of $x_0$ and $v_0$.

---

## Constant coefficient homogenous linear second order ODEs

Consider the homogeneous ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
for some constants $a, b, c \in {\mathbb R}$.

Can we use eigenvectors of differentiation to solve this ODE? 

Plugging $x(t) = e^{r \, t}$ into the left hand side of the ODE gives
$$
a \, x'' + b \, x' + c \, x = (a \, r^2 + b \, r + c) x,
$$
so $x(t) = e^{r \, t}$ is a solution if and only if
$$
a \, r^2 + b \, r + c = 0.
$$

If this  polynomial has two distinct real roots $r_1$ and $r_2$, then any linear combination
$$
x(t) = u_1 e^{r_1 \, t} + u_2 e^{r_2 \, t} 
$$ 
is a solution.

---

We can solve
$$
x(0) = u_1 + u_2 
\qquad {\rm and} \qquad
x'(0) = r_1 u_1 + r_2 u_2
$$
for $u_1$ and $u_2$, so the uniqueness theorem tells us these are all the solutions.

### Example

$$
x'' - 5 \, x' + 6 \, x = 0.
$$
The associated quadratic polynomial
$$
r^2 - 5 \, r + 6  = (r - 2)(r - 3)
$$
has roots $r = 2, 3$. Hence the solutions of the ODE are
$$
x(t) = u_1 e^{2 \, t} + u_2 e^{3 \, t} 
$$ 
for arbitrary constants $u_1, u_2$.

---

## When the polynomial has purely imaginary roots

The roots of the quadratic polynomial $a \, r^2 + b \, r + c$  are
$$
\frac {-b \pm \sqrt{b^2 - 4 \, a \, c}}{2 \, a}.
$$
The roots are purely imaginary when $b = 0$ and $a \, c > 0$. 
The roots are $\ \pm s \, i \ {}$ for $\ s = \sqrt{\frac c a}$.

In this case we have 
$$
a \, x'' + b \, x' + c \, x = a \Bigl (x'' + \frac c a  x \Bigr) = a (x'' + s^2 x),
$$
and we already know the solutions of $x'' + s^2 x = 0$.

Our solutions are
$$
x(t) = u_1 \cos( s \, t) + u_2 \sin( s \, t)
$$
for $\ s = \sqrt{\frac c a}$ and arbitrary constants $u_1$ and $u_2$.

---

## When the polynomial has complex roots

If $b \neq 0$ and $b^2 < 4 \, a \, c$, the roots of the quadratic polynomial are complex, with nonzero real and imaginary parts.

Let $\alpha + \beta \, i$ and $\alpha - \beta \, i$ be the complex roots. 

There are multiple ways to approach solving the homogeneous ODE in this case. 

One approach "complexifies" the context, not by making it complicated, but by using complex-valued functions and linear algebra over the complex numbers ${\mathbb C}$. 

Another approach makes use of the Product Rule and the solutions we've already found for situations with purely real and purely imaginary roots.
<br/>

---

Those two approaches are linked by Euler's formula for the exponential of a complex number $w = x + y \, i$
$$
e^w = e^{x + y \, i} = e^x (\cos y + i \, \sin y).
$$
Recall that the real and imaginary parts of a complex number $w$ can be expressed as linear combinations of $w$ and its complex conjugate $\overline w$.

Euler's Formula states that the real part of $e^w = e^{x + y \, i}$ is
$$
e^x \cos y = \frac {e^{x + y \, i} + e^{x - y \, i}} 2 = \frac {e^w + e^{\overline w}} 2
$$
and the imaginary part is
$$
e^x \sin y = \frac {e^{x + y \, i} - e^{x - y \, i}} {2 \, i} = \frac {e^w - e^{\overline w}} {2\, i}.
$$
<br/>
<br/>

---

## Approach 1. Use a complex-valued dependent variable

If you're comfortable with complex arithmetic and linear algebra, the conceptually simplest approach is to shift to complex-valued functions $w: {\mathbb R} \to {\mathbb C}$, i.e.
$$
w(t) = u(t) + i \, v(t)
$$
for some $u, v:{\mathbb R} \to {\mathbb R}$, and work on the complex vector space (the scalars are now complex numbers) of smooth functions with real input and complex output. 

Everything works as before, but... our solutions output complex numbers, and the original problem asked for real-valued solutions.

Linearity to the rescue! Since the real and imaginary parts of the solutions are real-valued functions that can be expressed as complex linear combinations of the complex-valued solutions, those real and imaginary parts are also solutions of the ODE.

This is the approach used in *Notes on DiffyQs* and *Boyce & DiPrima*. 

---

## Approach 2. Keep it real

Use the products of our solutions for real roots and solutions for purely imaginary roots as informed guesses. Set
$$
x_1(t) = e^{\alpha \, t} \cos (\beta \, t) \qquad \quad {\rm and} \qquad \quad
x_2(t) = e^{\alpha \, t} \sin (\beta \, t).
$$

Application of the Product Rule gives
$$
x_1'(t) = \alpha \, e^{\alpha \, t} \cos (\beta \, t) + e^{\alpha \, t} (- \beta \sin(\beta \, t) ) 
= \alpha x_1(t) - \beta x_2(t)
$$
and 
$$
x_2'(t) = \alpha \, e^{\alpha \, t} \sin (\beta \, t) + e^{\alpha \, t} (\beta \cos(\beta \, t) ) 
= \beta x_1(t) + \alpha x_2(t).
$$

In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]' =
\Biggl [\begin{array}{cc} \alpha & - \beta \\ \beta & \alpha  \end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$

---

Differentiating again gives
$$
\begin{aligned}
x_1'' &= \alpha x_1' - \beta x_2'\\
&= \alpha (\alpha \, x_1 - \beta \, x_2) - \beta (\beta x_1 + \alpha x_2) \\
&= \Bigl (\alpha^2 - \beta^2 \Bigr ) x_1 - 2 \, \alpha \beta \, x_2
\end{aligned}
$$
and 
$$
\begin{aligned}
x_2'' &= \beta x_1' + \alpha x_2'\\
&= \beta (\alpha \, x_1 - \beta \, x_2) + \alpha (\beta x_1 + \alpha x_2) \\
&= 2 \, \alpha \beta \, x_1 + \Bigl (\alpha^2 - \beta^2 \Bigr ) x_2.
\end{aligned}
$$
In vector-matrix notation
$$
\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ]'' =
\Biggl [\begin{array}{cc} \alpha^2 - \beta^2 & - 2 \, \alpha \, \beta \\ 2 \, \alpha \, \beta & \alpha^2 - \beta^2\end{array} \Biggr ]\Biggl [\begin{array}{c}x_1 \\ x_2 \end{array} \Biggr ].
$$

---

If we plug $\ x_1(t) = e^{\alpha \, t} \cos (\beta \, t)\ {}$ into the second order ODE, we obtain
$$
a \, x_1''(t) + b \, x_1'(t) + c \, x_1(t) = p \,  x_1 - q\,  x_2
$$
for 
$$ p = a \left (\alpha^2-\beta^2 \right )+\alpha \,  b+c
\qquad {\rm and} \qquad
q =\beta  (2 a \alpha +b).
$$ 
<br/>

Plugging $\ x_2(t) = e^{\alpha \, t} \sin (\beta \, t)\ {}$ into the ODE gives
$$
a \, x_2''(t) + b \, x_2'(t) + c \, x_2(t) = q \,  x_1 +  p \,  x_2.
$$
If 
$$
\alpha = - \frac b {2 \, a} \qquad {\rm and} \qquad
\beta^2 = \frac {4 \, a \, c - b^2}{(2 \, a)^2},
$$
then $\ p = 0 = q$, and any linear combination of $x_1$ and $x_2$ satisfies the ODE.

---

Why don't we need to know the sign of $\beta$?

Because cosine is an even function and sine is an odd function.

$$
\cos(- \beta \, t) = \cos(\beta \, t)
\qquad {\rm and} \qquad
\sin(- \beta \, t) = - \sin(\beta \, t).
$$

<br/>

The solution
$$
x = u_1 x_1 + u_2 x_2, 
\qquad {\rm i.e.} \qquad
x(t) = e^{\alpha \, t} (u_1 \cos(\beta \, t) + u_2 \sin(\beta \, t) 
$$
of a given IVP can also be expressed in the form
$$
x(t) = e^{\alpha \, t} (u_1 \cos(-\beta \, t) - u_2 \sin(-\beta \, t).
$$
No violation of uniqueness of solutions, since this is just another way of writing the same solution.
<br/>

---

### Example 

Find the solutions of the homogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.
$$

<br/>

Plugging $x(t) = e^{r \, t}$ into the ODE and then factoring gives 
$$
\left ( r^2 - 2 \, r + 5 \right ) x = 0.
$$
The quadratic polynomial has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  
(We could choose $\beta = - 2$, instead.)
<br/>

---

Plugging these values into our formula gives the family of solutions
$$
x(t) = e^t (u_1 \cos (2 \, t) + u_2 \sin(2 \, t)).
$$ 

<br/>

Now for the initial conditions:
$$
x_0 = x(0) = u_1 \qquad{\rm and} \qquad v_0 =  x'(0) = x(0) + 2 \, u_2,
$$
so $\ u_1 = x_0\ {}$ and $u_2 = \frac 1 2 (v_0 - x_0)$. 

<br/>

Our solution to the IVP is
$$
x(t) = e^t \Bigl ( x_0 \cos (2 \, t) + \frac {v_0 - x_0} 2 \sin(2 \, t) \Bigr ).
$$
<br/>