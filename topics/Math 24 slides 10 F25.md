## Nonhomogeneous second order constant coefficient ODEs

When solving ODEs of the form
$$
a \, x'' + b \, x' + c \, x = f,
$$
our strategy will be to 
- find **one** solution $x_p$, that we'll call the *particular solution*, then
- find **all** solutions of the associated homogeneous ODE, which we'll call collectively "the" *complementary solution* $x_c$, and finally
- sum $x_c$ and $x_p$ to obtain "the" *general solution*.

If the function $f$ cooperates, we can sometimes find a particular solution that's a linear combination of $f$ and a few derivatives of $f$.

---

## An example

$$x'' = 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) - 4 \, x(t) =  - \sin t.$$
<br>

In this example, $f(t) =- \sin t, \ {}$ with`
$$
f'(t) = - \cos t, \qquad f''(t) = \sin t = - f(t), \qquad f'''(t) =  - f'(t),
$$
and so on. Higher derivatives of $f$ will all equal $\pm \cos t$ or $\pm \sin t$.
<br>

If we set $x(t) = c_1 \cos t + c_2 \sin t$, then
$$
\begin{aligned}
x'' - 4 \, x &= c_1 (-\cos t) + c_2 (- \sin t) - 4 (c_1 \cos t + c_2 \sin t) \\
&= - 5 (c_1 \cos t + c_2 \sin t) \\
&= - 5 \, x.
\end{aligned}
$$

---

If we set $x_p(t) =\frac {\sin t} 5$, then 
$$
x_p''(t) - 4 \, x_p(t) =  - \sin t.
$$
<br>

Next we solve the associated homogeneous problem to find the complementary solution.
<br>

$$
x'' - 4 x = 0
$$ 
has characteristic equation 
$$
0 = r^2 - 4 = (r + 2)(r - 2), 
$$
so, using our results for homogeneous constant coefficient second order linear ODEs, the complementary solution is
$$
x_c(t) = C_1 e^{-2 t} + C_2 e^{2 t}.
$$

---

The general solution is
$$x(t) = x_c(t) + x_p(t) = C_1 e^{2 \, t} + C_2 e^{-2 \, t} + \frac {\sin t} 5
$$
for arbitrary constants $C_1, C_2$.
<br>

To satisfy initial conditions $x(0) = x_0$ and $x'(0) = v_0$, we compute
$$
x_0 = x(0) = C_1 + C_2 \qquad \Longrightarrow \qquad C_2 = x_0 - C_1
$$
and
$$
%\begin{aligned}
v_0 = x'(0) = 2 \, C_1 - 2 \, C_2 + \sfrac 1 5 
= 2 \lp C_1 - (x_0 - C_1) \rp + \sfrac 1 5 
%= 2 \lp 2 \, C_1 - x_0 + \sfrac 1 {10} \rp 
%\end{aligned}
$$

$\Longrightarrow \qquad$
$$
C_1 = \sfrac 1 2 \lp \sfrac {v_0} 2 + x_0 - \sfrac 1 {10} \rp.
$$



---

### Another example

$$x'' + 9 \, x = 7 \, e^{2\, t}.\phantom{\int}$$

$f(t) = 7 \, e^{2\, t}$ has derivatives 
$$
f'(t) = 7 \,(2 \,  e^{2\, t}) = 2 \, f(t)
\sands
f''(t) = 2 \, f'(t) = 4 \, f(t).
$$
<br>

If we set

$$x(t) = e^{2\, t},
$$ 
then $x$ satisfies
$$
x''(t) + 9 \, x(t) = 13 \, x(t).
$$

We're off from the desired RHS by a constant rescaling.

---

${\displaystyle x_p(t) = \frac 7 {13} e^{2\, t}\ {}}$ satisfies
$$
x_p''(t) + 9 \, x_p(t) = 7 \, e^{2\, t}.
$$
<br>

We find the complementary solution by solving the associated homogeneous problem
$$
x'' + 9 \, x = 0, 
$$ 
with characteristic equation 
$$
r^2 + 9 = 0, \qquad \qquad \text{with roots} \qquad -3 \, i, 3 \, i.
$$
<br>

Using our previous results for complex roots, we see that the complementary solution is
$$
x_c(t) = C_1 \cos(3 \, t) + C_2 \sin(3 \, t).
$$

---

The general solution is
$$x(t) = x_c(t) + x_p(t) = C_1 \cos(3 \, t) + C_2 \sin(3 \, t) + \sfrac 7 {13} e^{2\, t}
$$
for arbitrary constants $C_1, C_2$.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

## One more example 

Find the solutions of the nonhomogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 10 \, t^2 + 3 \, t + 2, \qquad x(0) = 1, \qquad {\rm and} \qquad x'(0) = 4.
$$
<br>

Since $f(t) = 10 \, t^2 + 3 \, t + 2\ {}$ is a quadratic polynomial, let's see if a quadratic polynomial could work as a particular solution. 

If we set
$$
x(t) = c_2 t^2 + c_1 t + c_0,
$$
then
$$
x'' - 2 \, x' + 5 \, x = 5 \, c_2 t^2 + (5 \, c_1 - 4 c_2) t + (2 \, c_2 - 2 \, c_1 + 5 \, c_0).
$$
<br>
<br>
<br>

---

Matching coefficients with $f(t)$ gives a system of three equations
$$
\begin{aligned}
5 \, c_2 &= 10 \quad \ \, \Longrightarrow \qquad c_2 = 2\\
5 \, c_1 - 4 c_2 &= 3 \qquad \Longrightarrow \qquad c_1 = \sfrac 1 5 (3 + 4 \times 2) = \sfrac {11} 5 \\
5 \, c_0 - 2 \, c_1 + 2 \, c_2 &= 2 \qquad \Longrightarrow \qquad c_0 = \sfrac 1 5 (2 - 2 \times 2 + 2 \times \sfrac {11} 5) = \sfrac {12} {25}.
\end{aligned}
$$
<br>

Our particular solution is
$$
x_p(t) = 2 t^2 + \sfrac {11} 5 t + \sfrac {12} {25}. 
$$
<br>

Now we find the complementary solution $x_c$.

The homogeneous ODE $\quad x'' - 2 \, x' + 5 \, x = 0 \quad{}$ has characteristic equation
$$
r^2 - 2 \, r + 5 = 0.
$$

---



This equation has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$. 

<br>

Plugging these values into our formula from Wednesday gives the complementary solution
$$
x_c(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 

The general solution is
$$
\begin{aligned}
x(t) &= x_c(t) + x_p(t) \\
&= e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)) + 2 t^2 + \sfrac {11} 5 t + \sfrac {12} {25}.
\end{aligned}
$$

---

Now for the initial conditions:
$$
1 = x(0) = C_1 + \sfrac {12} {25} \qquad{\rm and} \qquad 4 =  x'(0) = C_1 + 2 \, C_2 + \sfrac {11} 5,
$$
so 
$$
C_1 = 1 - \sfrac {12} {25} = \sfrac {13} {25}\qquad {\rm and} \qquad C_2 = \sfrac 1 2 \left (4 - C_1 - \sfrac {11} 5 \right )
=\sfrac {16} {25} . 
$$
<br>

The solution of the IVP is
$$
x(t) 
= e^t \lp \sfrac {13} {25} \cos (2 \, t) + \sfrac {16} {25} \sin(2 \, t) \rp + 2 t^2 + \sfrac {11} 5 t + \sfrac {12} {25}.
$$
<br>
<br>
<br>
<br>
<br>

---

## The method of undetermined coefficients

The general strategy used above is called *the method of undetermined coefficients*. 

We look for a particular solution of a linear ODE with nonzero right hand side $f$ 
in a family of functions with the property that the functions *and* their first and second derivatives can be constructed using the same "building blocks" used to construct $f$. 
<br>

### Why use "complementary plus particular"?

***Why is it useful?***

Because the nice properties of zero typically make it possible to find all solutions of the homogeneous equation using a plug 'n' chug algorithm. 

---

***Why does it work?***

Because $f - f = 0$.
<br>

If $x_1$ and $x_2$ are both solutions of the nonhomogeneous ODE
$$
L(x) = f, \qquad {\rm where} \qquad L(x) := a \, x'' + b \, x' + c \, x, 
$$
then $y = x_1 - x_2$ satisfies
$$
\begin{align}
L(y) &= L(x_1 - x_2) \\
&= L(x_1) -L(x_2) \\
&= f - f \\
&= 0.
\end{align}
$$

Any two solutions of the homogeneous ODE differ by a solution of the homogeneous ODE.

---

***Heads up!*** 

If the left hand side of the ODE involves both first and second derivatives, and the right hand side involves cosine or sine, consider linear combinations of cosine *and* sine. 
&nbsp;
***Example:*** Find a particular solution of 
$$
x'' - x' + 3 \, x = 5 \sin 2\, t.\phantom{\int}
$$
Plug the "template" $\, x(t) = c_1 \cos 2 \, t + c_2 \sin 2 \, t\, {}$ into the left hand side of the ODE: 

$$
\begin{aligned}
x'' - x' + 3 \, x &= (c_1 (- 4 \, \cos 2 \,t) + c_2 (- 4 \, \sin 2 \, t)) \\
&\qquad - (c_1 (- 2 \, \sin 2 \,t) + c_2 (2 \, \cos 2 \,t))\\
& \qquad  + 3 (c_1 \cos 2 \, t + c_2 \sin 2 \, t)\\
%&= (- 4 \, c_1 + 2 \, c_2 + 3 c_1) \cos 2 \, t + (- 4 c_2 + 2 \, c_1 + 3 c_2)  \sin 2 \, t \\
&= (- c_1 - 2 \, c_2) \cos 2 \, t + (2 \, c_1 - c_2)  \sin 2 \, t.\phantom{x_\int}
\end{aligned}
$$

---

$$
(- c_1 - 2 \, c_2) \cos 2 \, t + (2 \, c_1 - c_2)  \sin 2 \, t =5 \sin 2\, t 
$$
$\Longleftrightarrow$
$$
- c_1 - 2 \, c_2 = 0 \sands 2 \, c_1 - c_2 = 5
$$
$\Longleftrightarrow$
$$
c_1 = 2 \sands c_2 = -1.
$$
<br>

Our particular solution is 
$$
x_p(t) = 2 \cos 2 \, t - \sin 2 \, t.
$$
<br>
<br>
<br>
