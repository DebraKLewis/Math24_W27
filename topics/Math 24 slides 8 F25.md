## Homogeneous constant coefficient second order linear ODEs

We will systematically construct the solutions of ODEs of the form

$$
a_2 x'' + a_1 x' + a_0 x = 0, \qquad \qquad a_0, a_1, a_2 \in \R.
$$ 

We'll 

1. choose a "template", i.e. a family of functions determined by a few symbolic constants, 
2. plug that template into the ODE, 
3. extract some algebraic equations with the symbolic constants as the unknowns, 
4. solve those algebraic equations, and then
5. substitute the solutions of the algebraic equations in the template to construct *some* solutions of the ODE.

---

Existence and uniqueness theory $\quad \Longrightarrow \quad{}$ a second order IVP
$$
x'' = f(t, x, x'), \qquad x(t_0) = x_0, \sands x'(t_0) = v_0
$$
has a unique solution for any "reasonably well behaved" $f$ and any choices of $t_0, x_0, v_0$.
<br>

Linearity of differentiation $\quad \Longrightarrow \quad{}$ any linear combination of solutions of a homogeneous linear ODE is also a solution of that ODE. 

$$
a_2 x'' + a_1 x' + a_0 x = 0
$$ 
<br>

Once we've found enough solutions that for *any* initial conditions, we can find a linear combination $x$ of those solutions satisfying those initial conditions, we're done.


---

### Warm up example

$$x'' - s \, x = 0.$$ 

***First case:*** $s = 0$.

We can solve this case without a template! 

$$
u_1(t) = 1 \sands u_2(t) = t 
$$ 
both satisfy $x'' = 0$. 

For any constants $x_0$ and $v_0$,
$$
x(t) = x_0 u_1(t) + v_0 u_2(t) = x_0 + v_0 t 
$$
satisfies
$$
x'' = 0, \qquad x(0) = x_0, \sands x'(0) = v_0.
$$
<br>


---

***Second case:*** $s > 0$

Use the template 
$$
q(t) = e^{r \, t}.
$$

$$
q''(t) = \sfrac {d \ }{dt} \lp \sfrac {d \ }{dt} e^{r \, t}\rp
=  \sfrac {d \ }{dt} \lp r \, e^{r \, t} \rp = 
r^2 e^{r \, t}.% = s \, u_1(t),
$$
so
$$q'' - s \,q  = 0 \qquad \Longleftrightarrow \qquad r^2 = s.$$
<br>

If we set $r = \sqrt{s}\ {}$, then both
$$
u_1(t) = e^{r \, t} \sands u_2(t) = e^{-r \, t}
$$
are solutions of the ODE. 

---

Given $x_0$ and $v_0$, can we find a linear combination $x = c_1 u_1 + c_2 u_2$ satisfying
$x(0) = x_0$ and $x'(0) = v_0$?
<br>


$$
u_1(0) = 1 = u_2(0) \sands u_1'(0) = r = - u_2'(0)
$$
$\Longrightarrow\quad{}$ 
$$
x(0) = c_1 u_1(0) + c_2 u_2(0) = c_1 + c_2
$$
and
$$
x'(0) = c_1 u_1'(0) + c_2 u_2'(0) = c_1 r + c_2 (-r) = r (c_1 - c_2).
$$
<br>

The pair of linear equations
$$
c_1 + c_2 = x_0 \sands c_1 - c_2 = \frac {v_0} r
$$

---

has the unique solution
$$
c_1 = \sfrac {x_0} 2 + \sfrac {v_0}{2 \, r} \sands c_2 = \sfrac {x_0} 2 - \sfrac {v_0}{2 \, r},
$$
so 
$$
\begin{aligned}
x(t) &= \lp \sfrac {x_0} 2 + \sfrac {v_0}{2 \, r} \rp u_1(t) + \lp \sfrac {x_0} 2 - \sfrac {v_0}{2 \, r} \rp u_2(t) \phantom{\int_y}\\
&= \sfrac {x_0} 2 \lp e^{r \, t} + e^{-r \, t} \rp + \sfrac {v_0}{2 \, r} \lp e^{r \, t} - e^{-r \, t} \rp
\end{aligned}
$$
is the unique solution of the IVP.
<br>
<br>
<br>
<br>
<br>

---

***Third case:*** $s < 0$

In this case, we'll use two templates:
$$
q_1(t) = \cos( r \, t) \sands q_2(t) = \sin( w \, t),
$$

The Chain Rule $\quad \Longrightarrow$
$$
\begin{aligned}
q_1''(t) &= \sfrac {d \ }{dt} \lp \sfrac {d \ }{dt} \cos( r \, t)\rp\\
& =  \sfrac {d \ }{dt} \lp - r \, \sin( r \, t) \rp \\
& = - r \lp r \cos( r \, t) \rp \\
&= - r^2 \, q_1(t),
\end{aligned}
$$
so 
$$q_1'' - s \,q_1  = 0 \qquad \Longleftrightarrow \qquad r^2 = - s.$$


---

Entirely analogous calculations hold for $q_2$.

$$
u_1(t) = \cos (r \, t) \sands u_2(t) = \sin (r \, t)
$$
are solutions of the ODE if $r = \sqrt{s}.$

Trig reminder: 
$$\cos (-\theta) = \cos \theta \sands \sin(-\theta) = -\sin \theta, 
$$
i.e. cosine is an even function, and sine is an odd function.

Why is this relevant here?!?


There's no point in considering linear combinations of all four functions
$$
\cos (r \, t), \qquad \sin (r\, t), \qquad \cos (-r \, t), \sands  \sin (-r\, t),
$$
since any such combination can be expressed as a combination of $\cos (r \, t)$ and $\sin (r\, t)$.

---

Now let's consider initial conditions:
$$
\begin{aligned}
u_1(0) &= \cos 0 = 1 \\
u_1'(0) &= - r \sin 0 = 0\\
u_2(0) &= \sin 0 = 0 \\
u_2'(0) &= r \, \cos 0 = r,
\end{aligned}
$$
so 
$$ 
x(t) := x_0 u_1(t) + \sfrac{v_0} r u_2(t)  
$$
satisfies $x(0) = x_0$ and $x'(0) = v_0$.
<br>
<br>
<br>

---

## Foreshadowing: Euler's formula

Euler's formula for the exponential of a complex number $z = x + y \, i$
$$
e^z = e^{x + y \, i} = e^x (\cos y + i \, \sin y).
$$
<br>

We won't go into specifics right now, but our templates for negative $s$ can be expressed as
$$
q_1(t) = \cos (r \, t) = \text{re} \lp e^{\sqrt{s} \, t} \rp
$$
and
$$
q_2(t) = \sin (r \, t) = \text{im} \lp e^{\sqrt{s} \, t}\rp,
$$
where re and im denote the real and imaginary parts of a complex number.
<br> 
<br> 
<br> 
<br> 


---

### General constant coefficient homogenous linear second order ODEs

Consider the homogeneous ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
for some constants $a, b, c \in {\mathbb R}$.
<br>

Inspired by our warm up example, let's take $q(t) = e^{r \, t}$ as our template.

Plugging $q$ into the left hand side of the ODE gives
$$
a \, q'' + b \, q' + c \, q = a \, r( r \, q) + b\, r \, q + c \, q = \lp a \, r^2 + b \, r + c\rp q,
$$
so $q(t) = e^{r \, t}$ satisfies the ODE  $\quad \Longleftrightarrow \quad {}r$ satisfies the *characteristic (auxiliary) equation* 
$$
a \, r^2 + b \, r + c = 0.\phantom{u_\int}
$$

---

If the characteristic equation has distinct real roots $r_1$ and $r_2$, then homogeneity of the ODE $\quad \Longrightarrow$
$$
x(t) = C_1 e^{r_1 \, t} + C_2 e^{r_2 \, t} \phantom{u_\int}
$$ 
is a solution of the ODE for any constants $C_1, C_2 \in \R$.
<br>

To solve initial conditions $x(0) = x_0$ and $x'(0) = v_0$, we solve the pair of algebraic equations
$$
\begin{aligned}
x_0 &= x(0) = C_1 e^{r_1 \, 0} + C_2 e^{r_2 \, 0} = C_1 + C_2 \\
v_0 &= x'(0) = C_1 r_1 e^{r_1 \, 0} + C_2 r_2 e^{r_2 \, 0} = r_1 C_1 + r_2 C_2
\end{aligned}
$$
for $C_1$ and $C_2$.

---

### Example

$$
x'' - 5 \, x' + 6 \, x = 0, \qquad x(0) = 0 \sands x'(0) = 1
$$
The characteristic equation
$$
0 = r^2 - 5 \, r + 6  = (r - 2)(r - 3)
$$
has roots $r = 2, 3$. Hence the solutions of the ODE are

$$
x(t) = C_1 e^{2 \, t} + C_2 e^{3 \, t}. 
$$ 

Now find the correct values for $C_1$ and $C_2$:
$$
\begin{aligned}
0 &= x(0) = C_1 + C_2 \qquad \Longrightarrow \qquad C_1 = - C_2 \\
1 &= x'(0) = 2 \, C_1 + 3 \, C_2 = C_2 \phantom{\int}
\end{aligned}
$$
$\Longrightarrow \qquad x(t) = e^{3 \, t} - e^{2 \, t}$.

---

### When the characteristic equation has purely imaginary roots

The roots of the characteristic equation $a \, r^2 + b \, r + c = 0$  are
$$
\frac {-b \pm \sqrt{b^2 - 4 \, a \, c}}{2 \, a}.
$$
The roots are purely imaginary when $b = 0$ and $a \, c > 0$. 
&nbsp;
In this case, if we set $\ r = \sqrt{\frac c a}$, then 
$$
a \, x'' + c \, x = a \lp x'' + \textstyle{\frac c a}  x \rp = a (x'' + r^2 x),
$$
and we already know the solutions of $x'' -s \, x = 0$ for $s = - r^2$, namely
$$
x(t) = C_1 \cos( r \, t) + C_2 \sin( r \, t)
$$
for arbitrary constants $C_1$ and $C_2$.

---

### When the characteristic equation has complex roots

If $b \neq 0$ and $b^2 < 4 \, a \, c$, the roots of the equation are complex, with nonzero real and imaginary parts.

Let $\alpha + \beta \, i$ and $\alpha - \beta \, i$ denote the complex roots. 
<br>

Use the products of our solutions for real roots and solutions for purely imaginary roots as informed guesses. (See the sidebar for the rationale for this "guess".) 

Set
$$
u_1(t) = e^{\alpha \, t} \cos (\beta \, t) \qquad \quad {\rm and} \qquad \quad
u_2(t) = e^{\alpha \, t} \sin (\beta \, t). \phantom{\int_y}
$$

We need to verify that $u_2$ and $u_2$ are solutions of the ODE.

---

Application of the Product Rule gives
$$
u_1'(t) = \alpha \, e^{\alpha \, t} \cos (\beta \, t) + e^{\alpha \, t} (- \beta \sin(\beta \, t) ) 
= \alpha u_1(t) - \beta u_2(t)
$$
and 
$$
u_2'(t) = \alpha \, e^{\alpha \, t} \sin (\beta \, t) + e^{\alpha \, t} (\beta \cos(\beta \, t) ) 
= \beta u_1(t) + \alpha u_2(t).
$$

Differentiating again gives
$$
\begin{aligned}
u_1'' &= \alpha u_1' - \beta u_2'\\
&= \alpha (\alpha \, u_1 - \beta \, u_2) - \beta (\beta u_1 + \alpha u_2) \\
&= \Bigl (\alpha^2 - \beta^2 \Bigr ) u_1 - 2 \, \alpha \beta \, u_2.
\end{aligned}
$$
Analogously,
$$
\begin{aligned}
u_2'' % &= \beta u_1' + \alpha u_2'\\
%&= \beta (\alpha \, u_1 - \beta \, u_2) + \alpha (\beta u_1 + \alpha u_2) \\
&= 2 \, \alpha \beta \, u_1 + \Bigl (\alpha^2 - \beta^2 \Bigr ) u_2.
\end{aligned}
$$

---

Two relevant algebraic facts:
$$ \text{mess}_1 = a \left (\alpha^2-\beta^2 \right )+\alpha \,  b+c
\qquad {\rm and} \qquad
\text{mess}_2 =\beta  (2 \, a\,  \alpha +b)
$$ 
both equal zero.
Verify this on your own!
<br>

Plugging $\ u_1(t) = e^{\alpha \, t} \cos (\beta \, t)\ {}$ into the ODE gives
$$
a \, u_1''(t) + b \, u_1'(t) + c \, u_1(t) = \text{mess}_1 \,  u_1 - \text{mess}_2\,  u_2 = 0.
$$
<br>

Plugging $\ u_2(t) = e^{\alpha \, t} \sin (\beta \, t)\ {}$ into the ODE gives
$$
a \, u_2''(t) + b \, u_2'(t) + c \, u_2(t) = \text{mess}_2 \,  u_1 +  \text{mess}_1 \,  u_2 = 0.
$$

$\Longrightarrow \quad u_1$ and $u_2$ both satisfy the ODE.

---

*Heads up!*

We can choose positive or negative $\beta$, because cos is an even function and sin is odd:
$$
\cos(- \beta \, t) = \cos(\beta \, t)
\qquad {\rm and} \qquad
\sin(- \beta \, t) = - \sin(\beta \, t).
$$
<br>

The solution
$$
x(t) = e^{\alpha \, t} (C_1 \cos(\beta \, t) + C_2 \sin(\beta \, t) 
$$
of a given IVP could also be expressed in the form
$$
x(t) = e^{\alpha \, t} (C_1 \cos(-\beta \, t) - C_2 \sin(-\beta \, t).
$$
<br>

This just another way of writing the same solution.

---

### Example with complex roots

Find the solutions of the homogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.
$$

<br/>

Plugging $x(t) = e^{r \, t}$ into the ODE and then factoring gives 
$$
\left ( r^2 - 2 \, r + 5 \right ) x = 0.
$$

The characteristic equation 
$$r^2 - 2 \, r + 5  = 0$$ 
has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i.
$$

---

Plugging the values 
$$\alpha = 1 \sands \beta = 2$$  
into our template gives the family of solutions
$$
x(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 
<br>

Now for the initial conditions:
$$
x_0 = x(0) = C_1 \qquad{\rm and} \qquad v_0 =  x'(0) = x(0) + 2 \, C_2,
$$
so $\ C_1 = x_0\ {}$ and $C_2 = \sfrac 1 2 (v_0 - x_0)$. 

<br/>

Our solution to the IVP is
$$
x(t) = e^t \lp x_0 \cos (2 \, t) + \sfrac {v_0 - x_0} 2 \sin(2 \, t) \rp.
$$
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

---

### What is the qualitative behavior of solutions of homogeneous constant coefficient second order IVPs?

![width:500px](Images/trajs_2nd_order_hom_D.png) &nbsp; ![width:500px](Images/trajs_2nd_order_hom_A.png)
![width:500px](Images/trajs_2nd_order_hom_C.png) &nbsp; ![width:500px](Images/trajs_2nd_order_hom_B.png)

---

***First  case: Distinct real roots*** $\ r_1 > r_2$

If $C_1 \neq 0 \neq C_2$, factor $e^{r_1 t}$ out of the solution
$$
x(t) = C_1 e^{r_1 t} + C_2 e^{r_2 t} = e^{r_1 t} \lp C_1 + C_2 e^{(r_2 - r_1) t} \rp. \phantom{\int_g}
$$
$$
r_2 - r_1 < 0 \qquad \Longrightarrow \qquad \lim_{t \to \infty} e^{(r_2 - r_1) t} = 0.
$$
As $t$ increases, $x(t)$ approaches $C_1 e^{r_1 t}$.
&nbsp;
Analogously, to see what happens as $t \to - \infty$, we can factor out $e^{r_2 t}$:
$$
x(t)= e^{r_2 t} \lp C_1 e^{(r_1 - r_2) t} + C_2 \rp \phantom{\int_g}
$$
approaches $C_2 e^{r_2 t}$ as $t$ decreases.

---

***Second case: Complex roots*** $\ \alpha \pm \beta \, i$, $\ \alpha \neq 0 \neq \beta$

Relevant trig identity: If $(C_1, C_2)$ has polar coordinates $(R, \varphi)$, i.e. 
$$
C_1 = R \, \cos \varphi \sands C_2 = R \, \sin \varphi, \phantom{\int}
$$
$$
\begin{aligned}
\Longrightarrow \qquad C_1 \cos \theta + C_2 \sin \theta &= (R \cos \varphi) \cos \theta + (R \sin \varphi) \sin \theta \phantom{\sum}\\
&= R \cos (\theta - \varphi).\phantom{\sum}
\end{aligned}
$$

Since cosine oscillates between $-1$ and $1$,
$$
\begin{aligned}
x(t) &= e^{\alpha \, t} (C_1 \cos(\beta \, t) + C_2 \sin(\beta \, t))  \phantom{\sum}\\
&= R \, e^{\alpha \, t} \cos (\beta \, t - \varphi)\phantom{\sum}
\end{aligned}
$$
oscillates between the graphs of $\, R \, e^{\alpha \, t}\,{}$ and $\, -R \, e^{\alpha \, t}.$

---

***Return to our earlier example*** 

We derived the solution 
$$
x(t) = e^t \lp x_0 \cos (2 \, t) + \sfrac {v_0 - x_0} 2 \sin(2 \, t) \rp.
$$
of the homogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.\phantom{\int}
$$

Let's plot the trajectory with initial data
$$
x_0 = 1 \sands v_0 = 1 + 2 \sqrt 3, 
$$
so
$$C_1 = 1 \sands C_2 = \sqrt 3. 
$$
<br>
<br>
<br>


---

$\lp 1, \sqrt 3 \rp\, {}$ has polar coordinates $\lp 2, \sfrac \pi 3 \rp, \ {}$ so 
$$
x(t) =  2\, e^t \cos (2 \, t - \sfrac \pi 3).
$$
<br>

The trajectory oscillates between the graphs of $- 2 \, e^t$ and $2 \, e^t$.
<br>
<br>
<br>
<br>
<br>

---


## Shortest linear algebra course *ever*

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



---

## Linear transformations

A transformation (map) $L: V \to W$ between vector spaces $V$ and $W$ is called *linear* if 
$$
L(a \, x + b \, y) = a \, L(x) + b \, L(y)
$$
for all $x, y \in V$ and $a, b \in {\mathbb R}$. 



---


## Evaluation and differentiation are linear transformations
You may not know what linear transformations are, but you know how to use them!
&nbsp;
If $x$ and $y$ are two functions with the same domain $D$, and $s$ is a constant, then 
the *sum $x + y$ of $x$ and $y$* and the *rescaling $s\, x$ of $x$ by $s$* are given by
$$
\phantom{int}(x + y)(t) = x(t) + y(t)
\sands
(s\, x)(t) = s \, x(t)
$$
for any $t \in D$.
&nbsp; 
If $x$ and $y$ are differentiable, then $x + y$ and $s \, x$ are too.
$$
\phantom{int}(x + y)' = x' + y'
\sands
(s\, x)' = s x'.
$$
&nbsp;
We use these properties to construct new solutions of linear IVPs from known solutions.

---
