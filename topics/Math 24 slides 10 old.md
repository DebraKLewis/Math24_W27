## A little more jargon 

When we plug the function $x(t) = e^{r \, t}$ into the second order constant coefficient homogeneous ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
and then factor, we obtain a rescaling of $x$ by $a \, r^2 + b \, r + c$. 

The *characteristic equation* is the algebraic equation
$$
a \, r^2 + b \, r + c = 0.
$$
If $r$ is a root of the characteristic equation, then $x(t) = e^{r \, t}$ is a solution of the ODE.

If $r = \alpha \pm \beta \, i$, then $e^{r \, t}$ is complex-valued, but the real and imaginary parts of $e^{r \, t}$, 
$$e^{\alpha \, t} \cos(\beta \, t) \qquad {\rm and} \qquad e^{\alpha \, t} \sin(\beta \, t),
$$
are real-valued solutions of the homogeneous ODE. 

---

### Repeated roots

If we apply our method to the second order homogeneous ODE
$$
x'' - 4 \, x' + 4 \, x = 0,
$$
we obtain the characteristic equation
$$
0 = r^2 - 4 \, r + 4 = (r - 2)^2.
$$ 

Scalar multiples of $e^{2 \, t}$ satisfy the ODE, but if
$$
x(t) =  C \, e^{2 \, t} \qquad {\rm then} \qquad x(0) = C\qquad {\rm and} \qquad x'(0) = 2 \, C,
$$
so we can't arbitrarily choose the values of both $x(0)$ and $x'(0)$. 

More generally, the ODE
$$
x'' - 2 \, s \, x' + s^2 \, x = 0
$$
has characteristic equation 
$$
r^2 - 2 \, s \, r + s^2 = (r - s)^2.
$$ 

---

The functions $x(t) = x_0 e^{s \, t}$ satisfy the IVP
$$
x'' - 2 \, s \, x' + s^2 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = s \, x_0,
$$
but if we want $x'(0) = v_0 \neq s \, x_0$, we need more solutions. 

Product Rule to the rescue! 

Multiply $e^{s \, t}$ by a mystery multiplier $m(t)$, plug that product into the ODE, and see if we can solve the resulting ODE for $m$.

 
If $x(t) = m(t)e^{s \, t}$, then 
$$
x''(t) - 2 \, s \, x'(t) + s^2 \, x(t) = m''(t) e^{s \, t},
$$
so $x$ satisfies our ODE if and only if $m''$ is identically zero.

The choice $m(t) = x_0 + (v_0 - s \, x_0) t\ {}$ determines a solution $x$ of the IVP
$$
x'' - s \, x' + s^2 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.
$$

---

## Nonhomogeneous second order constant coefficient ODEs

When solving ODEs of the form
$$
a \, x'' + b \, x' + c \, x = f,
$$
for some constants $a, b, c \in {\mathbb R}$ and function $f: {\mathbb R} \to {\mathbb R}$, our strategy will be to 
- find **one** solution $x_p$, that we'll call the *particular solution*, then
- find **all** solutions of the associated homogeneous ODE, which we'll call collectively "the" *complementary solution* $x_c$, and finally
- sum $x_c$ and $x_p$ to obtain "the" *general solution*.

If the function $f$ cooperates, we can sometimes find a particular solution that's a linear combination of $f$ and the derivatives of $f$.

How many derivatives? That's where the cooperativeness comes in.

---

## An example from the first lecture

$$x'' = 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) - 4 \, x(t) =  - \sin t.$$

In this example, $f(t) =- \sin t, \ {}$ with`
$$
f'(t) = - \cos t, \qquad f''(t) = \sin t = - f(t), \qquad f'''(t) =  - f'(t),
$$
and so on. 

If we set $x(t) = u_1 \cos t + u_2 \sin t$, then
$$
\begin{aligned}
x'' - 4 \, x &= u_1 (-\cos t) + u_2 (- \sin t) - 4 (u_1 \cos t + u_2 \sin t) \\
&= - 5 (u_1 \cos t + u_2 \sin t) \\
&= - 5 \, x.
\end{aligned}
$$
If we set $x_p(t) =\frac {\sin t} 5$, then 
$$
x_p''(t) - 4 \, x_p(t) =  - \sin t.
$$

---

Next we solve the associated homogeneous problem to find the complementary solution.
$$
x'' - 4 x = 0
$$ 
has characteristic equation 
$$
0 = r^2 - 4 = (r + 2)(r - 2), 
$$
so the complementary solution is
$$
x_c(t) = C_1 e^{-2 t} + C_2 e^{2 t}.
$$

<br/>

Finally, the general solution is
$$x(t) = x_c(t) + x_p(t) = C_1 e^{2 \, t} + C_2 e^{-2 \, t} + \frac {\sin t} 5
$$
for arbitrary constants $C_1, C_2$.

---

## Another example 

Find the solutions of the nonhomogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 10 \, t^2 + 3 \, t + 2, \qquad x(0) = 1, \qquad {\rm and} \qquad x'(0) = 4.
$$

To find a particular solution, try a quadratic polynomial
$$
x(t) = u_2 t^2 + u_1 t + u_0.
$$
since $f(t) = 10 \, t^2 + 3 \, t + 2\ {}$ is a quadratic polynomial. 
$$
x'' - 2 \, x' + 5 \, x = 5 \, u_2 t^2 + (5 \, u_1 - 4 u_2) t + (2 \, u_2 - 2 \, u_1 + 5 \, u_0).
$$
Matching coefficients with $f(t)$ gives a system of three equations
$$
\begin{aligned}
5 \, u_2 &= 10 \quad \ \, \Longrightarrow \qquad u_2 = 2\\
5 \, u_1 - 4 u_2 &= 3 \qquad \Longrightarrow \qquad u_1 = \frac 1 5 (3 + 4 \times 2) = \frac {11} 5 \\
5 \, u_0 - 2 \, u_1 + 2 \, u_2 &= 2 \qquad \Longrightarrow \qquad u_0 = \frac 1 5 (2 - 2 \times 2 + 2 \times \frac {11} 5) = \frac {12} {25}.
\end{aligned}
$$

---

Our particular solution is
$$
x_p(t) = 2 t^2 + \frac {11} 5 t + \frac {12} {25}. 
$$

Now we find the complementary solution $x_c$:

Plugging $x(t) = e^{r \, t}$ into the left hand side of the ODE, factoring out the scaling factor, and setting the result equal to 0 gives the characteristic equation
$$
r^2 - 2 \, r + 5 = 0.
$$
This equation has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  
(We could choose $\beta = - 2$, instead.)
<br/>

---

Plugging these values into our formula from Wednesday gives the complementary solution
$$
x_c(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 

The general solution is
$$
x(t) = x_c(t) + x_p(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)) + 2 t^2 + \frac {11} 5 t + \frac {12} {25}.
$$
<br/>

Now for the initial conditions:
$$
1 = x(0) = C_1 + \frac {12} {25} \qquad{\rm and} \qquad 4 =  x'(0) = C_1 + 2 \, C_2 + \frac {11} 5,
$$
so 
$$
C_1 = 1 - \frac {12} {25} = \frac {13} {25}\qquad {\rm and} \qquad C_2 = \frac 1 2 \left (4 - C_1 - \frac {11} 5 \right )
=\frac {16} {25} . 
$$

---

## Why does "complementary plus particular" work?

***Why is it true?***

Because $f - f = 0$.

If $x_1$ and $x_2$ are both solutions of the nonhomogeneous ODE
$$
L(x) = f, \qquad {\rm where} \qquad L(x) = a \, x'' + b \, x' + c \, x, 
$$
then $y = x_1 - x_2$ satisfies
$$
L(y) = L(x_1 - x_2) = L(x_1) -L(x_2) = f - f = 0.
$$
Any two solutions of the homogeneous ODE differ by a solution of the homogeneous ODE.

***Why is it useful?***

Because the nice properties of zero typically make it possible to find all solutions of the homogeneous equation using a plug 'n' chug algorithm. 