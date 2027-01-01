## Very important reminder: evaluation and differentiation are linear transformations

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

## Homogeneous constant coefficient second order linear ODEs

We can systematically construct the solutions of ODEs of the form
$$
a_2 x'' + a_1 x' + a_0 x = 0, \qquad \qquad a_0, a_1, a_2 \in \R.
$$ 
&nbsp;
***Warm up example:*** 
$$x'' - s \, x = 0.$$ 

If $s = 0$, then
$$
u_1(t) = 1 \sands u_2(t) = t 
$$ 
are both solutions. For any constants $x_0$ and $v_0$,
$$
x(t) = x_0 u_1(t) + v_0 u_2(t) = x_0 + v_0 t 
$$
is a solution satisfying
$$
x(0) = x_0 \sands x'(0) = v_0.
$$

---

If $s > 0$, set $r = \sqrt{s}.\ {}$ Then 
$$
u_1(t) = e^{r \, t} \sands u_2(t) = e^{-r \, t}
$$
are solutions, since
$$
\phantom{\int}\sfrac {d^2 u_1}{dt^2} (t) = \sfrac {d \ }{dt} \lp \sfrac {d \ }{dt} e^{r \, t}\rp
=  \sfrac {d \ }{dt} \lp r \, e^{r \, t} \rp = 
r^2 e^{r \, t} = s \, u_1(t).
$$
The calculation for $u_2$ is analogous, since $(- r)^2 = r^2 = s$.
&nbsp;
$$
u_1(0) = 1 = u_2(0) \sands u_1'(0) = r = - u_2'(0)
$$
$\Longrightarrow\quad{}$ for any constants $x_0$ and $v_0$, 
$$
x(t) = \lp \sfrac {x_0} 2 + \sfrac {v_0}{2 \, r} \rp u_1(t) + \lp \sfrac {x_0} 2 - \sfrac {v_0}{2 \, r} \rp u_2(t) 
$$
is a solution satisfying
$$
x(0) = x_0 \sands x'(0) = v_0.
$$

---

If $s < 0$, set $w = \sqrt{-s}.\ {}$ Then 
$$
u_1(t) = \cos( w \, t) \sands u_2(t) = \sin( w \, t)
$$
are solutions, since
$$
\sfrac {d^2 u_1 }{dt^2} (t) = \sfrac {d \ }{dt} \lp \sfrac {d \ }{dt} \cos( w \, t)\rp
=  \sfrac {d \ }{dt} \lp - w \, \sin( w \, t) \rp = 
- w \lp w \cos( w \, t) \rp = s \, u_1(t)
$$
and
$$
\sfrac {d^2 u_2}{dt^2} (t) = \sfrac {d \ }{dt} \lp \sfrac {d \ }{dt} \sin( w \, t)\rp
=  \sfrac {d \ }{dt} \lp w \, \cos( w \, t) \rp = 
w \lp -w \, \sin( w \, t) \rp = s \, u_2(t).
$$
$$
\phantom{\int^\int}u_1(0) = 1, \qquad u_2(0) = 0, \qquad  u_1'(0) = 0, \sands u_2'(0) = w
$$
$\Longrightarrow\quad{}$ for any constants $x_0$ and $v_0$, 
$$
x(t) = x_0 u_1(t) + \sfrac{v_0} w u_2(t) 
$$
is a solution satisfying
$$
x(0) = x_0 \sands x'(0) = v_0.
$$

---

### General constant coefficient homogenous linear second order ODEs

Consider the homogeneous ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
for some constants $a, b, c \in {\mathbb R}$.

Inspired by our warm up example, let's plug $x(t) = e^{r \, t}$ into the left hand side of the ODE:
$$
a \, x'' + b \, x' + c \, x = a \, r( r \, x) + b\, r \, x + c \, x = \lp a \, r^2 + b \, r + c\rp x,
$$
so $x(t) = e^{r \, t}$ is a solution  $\quad \Longleftrightarrow \quad {}r$ is a root of the *characteristic (auxiliary) equation* 
$$
a \, r^2 + b \, r + c = 0.\phantom{u_\int}
$$

If the characteristic equation has distinct real roots $r_1$ and $r_2$, then 
$$
x(t) = C_1 e^{r_1 \, t} + C_2 e^{r_2 \, t} \phantom{u_\int}
$$ 
is a solution of the ODE for any constants $C_1, C_2 \in \R$.

---

We can solve
$$
x(0) = C_1 + C_2 
\qquad {\rm and} \qquad
x'(0) = r_1 C_1 + r_2 C_2
$$
for $C_1$ and $C_2$, so we can find solutions of all IVPs in this case (two distinct real roots).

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
$$
\phantom{\int}0 = x(0) = C_1 + C_2 \qquad \Longrightarrow \qquad C_1 = - C_2
$$
$$
\phantom{\Gamma}1 = x'(0) = 2 \, C_1 + 3 \, C_2 = C_2\qquad \Longrightarrow \qquad x(t) = e^{3 \, t} - e^{2 \, t}.
$$

---

### When the characteristic equation has purely imaginary roots

The roots of the characteristic equation $a \, r^2 + b \, r + c = 0$  are
$$
\frac {-b \pm \sqrt{b^2 - 4 \, a \, c}}{2 \, a}.
$$
The roots are purely imaginary when $b = 0$ and $a \, c > 0$. 
&nbsp;
In this case, if we set $\displaystyle {\ w = \sqrt{\frac c a}}$, then 
$$
a \, x'' + c \, x = a \Bigl (x'' + \frac c a  x \Bigr) = a (x'' + w^2 x),
$$
and we already know the solutions of $x'' + w^2 x = 0$, namely
$$
x(t) = C_1 \cos( w \, t) + C_2 \sin( w \, t)
$$
for arbitrary constants $C_1$ and $C_2$.

---

### When the characteristic equation has complex roots

If $b \neq 0$ and $b^2 < 4 \, a \, c$, the roots of the equation are complex, with nonzero real and imaginary parts.

Let $\alpha + \beta \, i$ and $\alpha - \beta \, i$ denote the complex roots. 

Use the products of our solutions for real roots and solutions for purely imaginary roots as informed guesses. (See the sidebar for the rationale for this "guess".) 

Set
$$
u_1(t) = e^{\alpha \, t} \cos (\beta \, t) \qquad \quad {\rm and} \qquad \quad
u_2(t) = e^{\alpha \, t} \sin (\beta \, t).
$$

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

---

Differentiating again gives
$$
\begin{aligned}
u_1'' &= \alpha u_1' - \beta u_2'\\
&= \alpha (\alpha \, u_1 - \beta \, u_2) - \beta (\beta u_1 + \alpha u_2) \\
&= \Bigl (\alpha^2 - \beta^2 \Bigr ) u_1 - 2 \, \alpha \beta \, u_2
\end{aligned}
$$
and 
$$
\begin{aligned}
u_2'' &= \beta u_1' + \alpha u_2'\\
&= \beta (\alpha \, u_1 - \beta \, u_2) + \alpha (\beta u_1 + \alpha u_2) \\
&= 2 \, \alpha \beta \, u_1 + \Bigl (\alpha^2 - \beta^2 \Bigr ) u_2.
\end{aligned}
$$

Two relevant algebraic facts:
$$ p = a \left (\alpha^2-\beta^2 \right )+\alpha \,  b+c
\qquad {\rm and} \qquad
q =\beta  (2 \, a\,  \alpha +b)
$$ 
both equal zero. (Verify this on your own!)

---

Plugging $\ u_1(t) = e^{\alpha \, t} \cos (\beta \, t)\ {}$ into the ODE gives
$$
a \, u_1''(t) + b \, u_1'(t) + c \, u_1(t) = p \,  u_1 - q\,  u_2 = 0.
$$

Plugging $\ u_2(t) = e^{\alpha \, t} \sin (\beta \, t)\ {}$ into the ODE gives
$$
a \, u_2''(t) + b \, u_2'(t) + c \, u_2(t) = q \,  u_1 +  p \,  u_2 = 0.
$$
&nbsp;
We can choose positive or negative $\beta$, because cos is an even function and sin is odd:
$$
\cos(- \beta \, t) = \cos(\beta \, t)
\qquad {\rm and} \qquad
\sin(- \beta \, t) = - \sin(\beta \, t).
$$

The solution
$$
x = C_1 u_1 + C_2 u_2, 
\qquad {\rm i.e.} \qquad
x(t) = e^{\alpha \, t} (C_1 \cos(\beta \, t) + C_2 \sin(\beta \, t) 
$$
of a given IVP could also be expressed in the form
$$
x(t) = e^{\alpha \, t} (C_1 \cos(-\beta \, t) - C_2 \sin(-\beta \, t).
$$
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
The characteristic equation has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  

Plugging these values into our formula gives the family of solutions
$$
x(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 

---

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


