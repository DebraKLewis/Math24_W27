###  Qualitative behavior of trajectories: complex roots

***Second (probably) unfamiliar case: Complex roots*** $\ \alpha \pm \beta \, i$, $\ \alpha \neq 0 \neq \beta$

Relevant trig identity: If $(C_1, C_2)$ has polar coordinates $(R, \varphi)$, i.e. 
$$
C_1 = R \, \cos \varphi \sands C_2 = R \, \sin \varphi, \phantom{\sum}
$$
then
$$
\begin{aligned}
C_1 \cos \theta + C_2 \sin \theta &= (R \cos \varphi) \cos \theta + (R \sin \varphi) \sin \theta \phantom{\sum}\\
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
x_0 = 1 \sands v_0 = 1 + 2 \sqrt 3, \qquad \text{so}  \qquad C_1 = 1 \sands C_2 = \sqrt 3. \phantom{\int}
$$

$\lp 1, \sqrt 3 \rp\, {}$ has polar coordinates $\lp 2, \sfrac \pi 3 \rp, \ {}$ so 
$$
x(t) =  2\, e^t \cos (2 \, t - \sfrac \pi 3).
$$

The trajectory oscillates between the graphs of $- 2 \, e^t$ and $2 \, e^t$.

---

***Third (probably) unfamiliar case: Repeated roots***

![width:520px](Images/trajs_2nd_order_hom_F.png) &nbsp;&nbsp;&nbsp; ![width:520px](Images/trajs_2nd_order_hom_E.png)

The functions in the right hand plot, now with ranges $[0, 1]$ and $[0, 3]$

![width:500px](Images/trajs_2nd_order_hom_G.png) &nbsp;&nbsp;&nbsp; ![width:520px](Images/trajs_2nd_order_hom_I.png)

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

Some families of functions, particularly exponentials, cosine, and sine, have conveniently docile behavior under repeated differentiation.

### An example from the first lecture

$$x'' = 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) - 4 \, x(t) =  - \sin t,\phantom{\int}$$
so $f(t) =- \sin t. \ {}$
&nbsp;
Let's first find a particular solution.  

$$
\sfrac {d^2 \sin }{dt^2}  t = - \sin t \qquad \Longrightarrow \qquad
\sfrac {d^2 \sin }{dt^2}  t - 4 \, \sin t = - 5 \, \sin t
%\, u_1(t) = \cos t\sands u_2(t) = \sin t \phantom{\int}
$$ 
 
${\displaystyle \Longrightarrow \qquad x_p(t) =\frac {\sin t} 5}\ {}$ satisfies
$$
x_p''(t) - 4 \, x_p(t) = - \sin t.
$$

---

Next we solve the associated homogeneous problem to find the complementary solution.
$$
x'' - 4 x = 0\phantom{\int}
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

### Another example

$$x'' + 9 \, x = 7 \, e^{2\, t}.\phantom{\int}$$

$f(t) = 7 \, e^{2\, t}$ has derivatives 
$$
f'(t) = 7 \,(2 \,  e^{2\, t}) = 2 \, f(t)
\sands
f''(t) = 2 \, f'(t) = 4 \, f(t).
$$
&nbsp;
$$u(t) = e^{2\, t}
$$ 
satisfies
$$
u''(t) + 9 \, u(t) = 13 \, u(t).
$$

Hence ${\displaystyle x_p(t) = \frac 7 {13} e^{2\, t}\ {}}$ satisfies
$$
x_p''(t) + 9 \, x_p(t) = 7 \, e^{2\, t}.
$$

---

We find the complementary solution by solving the associated homogeneous problem
$$
x'' + 9 \, x = 0\phantom{\int}
$$ 
has characteristic equation 
$$
r^2 + 9 = 0, \qquad \qquad \text{with roots} \qquad -3 \, i, 3 \, i,
$$
so the complementary solution is
$$
x_c(t) = C_1 \cos(3 \, t) + C_2 \sin(3 \, t).
$$

<br/>

Finally, the general solution is
$$x(t) = x_c(t) + x_p(t) = C_1 \cos(3 \, t) + C_2 \sin(3 \, t) + \frac 7 {13} e^{2\, t}
$$
for arbitrary constants $C_1, C_2$.

---

### One more example

Find the solution of the nonhomogeneous IVP
$$
x'' - 2 \, x' + 5 \, x = 10 \, t^2 + 3 \, t + 2, \qquad x(0) = 1, \qquad {\rm and} \qquad x'(0) = 4.\phantom{\sum}
$$

Since $f(t) = 10 \, t^2 + 3 \, t + 2\ {}$ is a quadratic polynomial, see if a quadratic polynomial works as a particular solution: 
$$
x(t) = c_2 t^2 + c_1 t + c_0 \qquad \qquad \Longrightarrow
$$
$$
x'' - 2 \, x' + 5 \, x = 5 \, c_2 t^2 + (5 \, c_1 - 4 c_2) t + (2 \, c_2 - 2 \, c_1 + 5 \, c_0).
$$
Matching coefficients with $f(t)$ gives a system of three equations
$$
\begin{aligned}
5 \, c_2 &= 10 \quad \ \, \Longrightarrow \qquad c_2 = 2\\
5 \, c_1 - 4 c_2 &= 3 \qquad \Longrightarrow \qquad c_1 = \frac 1 5 (3 + 4 \times 2) = \frac {11} 5 \\
5 \, c_0 - 2 \, c_1 + 2 \, c_2 &= 2 \qquad \Longrightarrow \qquad c_0 = \frac 1 5 (2 - 2 \times 2 + 2 \times \frac {11} 5) = \frac {12} {25}.
\end{aligned}
$$

---

Our particular solution is
$$
x_p(t) = 2 t^2 + \frac {11} 5 t + \frac {12} {25}.\phantom{\int} 
$$

Now we find the complementary solution $x_c$:

Plugging $x(t) = e^{r \, t}$ into the left hand side of the ODE, factoring out the scaling factor, and setting the result equal to 0 gives the characteristic equation
$$
r^2 - 2 \, r + 5 = 0.\phantom{\int}
$$
This equation has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  
(We could choose $\beta = - 2$, instead.)

---

Plugging these values into our formula from Monday gives the complementary solution
$$
x_c(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 

The general solution is
$$
\begin{align}
x(t) &= x_c(t) + x_p(t) \\
&= e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)) + 2 t^2 + \frac {11} 5 t + \frac {12} {25}.
\end{align}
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

## The method of undetermined coefficients

The general strategy used above is called *the method of undetermined coefficients*. 

We look for a particular solution of a linear ODE with nonzero right hand side $f$ 
in a family of functions with the property that the functions *and* their first and second derivatives can be constructed using the same "building blocks" used to construct $f$. 
&nbsp;
***Heads up!*** &nbsp; If the left hand side of the ODE involves both first and second derivatives, and the right hand side involves cosine or sine, consider linear combinations of cosine *and* sine. 
&nbsp;
***Example:*** Find a particular solution of 
$$
x'' - x' + 3 \, x = 5 \sin 2\, t.\phantom{\int}
$$
Plug the "template" $\, x(t) = c_1 \cos 2 \, t + c_2 \sin 2 \, t\, {}$ into the left hand side of the ODE: 

---

$$
\begin{aligned}
x'' - x' + 3 \, x &= (c_1 (- 4 \, \cos 2 \,t) + c_2 (- 4 \, \sin 2 \, t)) \\
&\qquad - (c_1 (- 2 \, \sin 2 \,t) + c_2 (2 \, \cos 2 \,t))\\
& \qquad  + 3 (c_1 \cos 2 \, t + c_2 \sin 2 \, t)\\
&= (- 4 \, c_1 + 2 \, c_2 + 3 c_1) \cos 2 \, t + (- 4 c_2 + 2 \, c_1 + 3 c_2)  \sin 2 \, t \\
&= (- c_1 - 2 \, c_2) \cos 2 \, t + (2 \, c_1 - c_2)  \sin 2 \, t,\phantom{x_\int}
\end{aligned}
$$
which equals $5 \sin 2\, t \qquad \Longleftrightarrow$
$$
- c_1 - 2 \, c_2 = 0 \sands 2 \, c_1 - c_2 = 5\phantom{\int}
$$
$$
\quad \Longleftrightarrow \qquad c_1 = 2 \sands c_2 = -1.\phantom{\int}
$$

Our particular solution is 
$$
x(t) = 2 \cos 2 \, t - \sin 2 \, t.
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
