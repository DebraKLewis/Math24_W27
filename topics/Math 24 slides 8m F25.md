## Recap

The homogeneous constant coefficient second order linear ODE
$$
a \, x'' + b \, x' + c \, x = 0
$$
has *characteristic (auxiliary) equation* 
$$
a \, r^2 + b \, r + c = 0.\phantom{u_\int}
$$
<br>

If the characteristic equation has ***distinct real roots*** $r_1$ and $r_2$, then 
$$
x(t) = C_1 e^{r_1 \, t} + C_2 e^{r_2 \, t} \phantom{u_\int}
$$ 
is a solution of the ODE for any constants $C_1, C_2 \in \R. \phantom{\int}$

---

### Qualitative behavior of solutions: distinct real roots $\ r_1 > r_2$

If $C_1 \neq 0 \neq C_2$, factor $e^{r_1 t}$ out of the solution
$$
x(t) = C_1 e^{r_1 t} + C_2 e^{r_2 t} = e^{r_1 t} \lp C_1 + C_2 e^{(r_2 - r_1) t} \rp. \phantom{\int_g}
$$
Since $r_2 - r_1 < 0$, 
$$
\lim_{t \to \infty} e^{(r_2 - r_1) t} = 0.
$$
As $t$ increases, $x(t)$ approaches $C_1 e^{r_1 t}$.

Analogously, to see what happens as $t \to - \infty$, we can factor out $e^{r_2 t}$:
$$
x(t)= e^{r_2 t} \lp C_1 e^{(r_1 - r_2) t} + C_2 \rp \phantom{\int_g}
$$
approaches $C_2 e^{r_2 t}$ as $t$ decreases.

---

![](/Images/trajs_2nd_order_hom_D.png){.mx-auto width=550px} 

---

![](/Images/trajs_2nd_order_hom_A.png){.mx-auto width=550px} 

---

If the characteristic equation has ***complex conjugate roots*** $\ \alpha \pm \beta \, i$, $\beta \neq 0$, then
$$
x(t) = e^{\alpha \, t} (C_1 \cos(\beta \, t) + C_2 \sin(\beta \, t) )
$$
is a solution.
<br>

Relevant trig identity: If $(C_1, C_2)$ has polar coordinates $(R, \varphi)$, i.e. 
$$
C_1 = R \, \cos \varphi \sands C_2 = R \, \sin \varphi, \phantom{\int}
$$
then
$$
\begin{aligned}
C_1 \cos \theta + C_2 \sin \theta &= (R \cos \varphi) \cos \theta + (R \sin \varphi) \sin \theta \phantom{\sum}\\
&= R \cos (\theta - \varphi).\phantom{\sum}
\end{aligned}
$$

---

Since cosine oscillates between $-1$ and $1$,
$$
\begin{aligned}
x(t) &= e^{\alpha \, t} (C_1 \cos(\beta \, t) + C_2 \sin(\beta \, t))  \phantom{\sum}\\
&= R \, e^{\alpha \, t} \cos (\beta \, t - \varphi)\phantom{\sum}
\end{aligned}
$$
oscillates between the graphs of $\, R \, e^{\alpha \, t}\,{}$ and $\, -R \, e^{\alpha \, t}.$
<br>

![](/Images/trajs_2nd_order_hom_C.png){.mx-auto width=550px}

---

![](/Images/trajs_2nd_order_hom_B.png){.mx-auto width=550px} 

---

### A little jargon for the complex root case

- $\beta$ determines the *frequency* of the oscillations: $\cos (\beta \, t - \varphi)$ returns to its initial value after an interval of duration $\frac {2 \, \pi}\beta$.

- $\varphi$ is called the *phase shift*.

- $R \, e^{\alpha \, t}$ is the instantaneous, time-dependent *amplitude* of the oscillation.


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

<br>

The characteristic equation has complex roots
$$
r = \frac {- (-2) \pm \sqrt{(-2)^2 - 4 \times 1 \times 5}}{2 \times 1} = 1 \pm 2 \, i,
$$
so we set $\alpha = 1$ and $\beta = 2$.  

---

Plugging these values into our formula gives the family of solutions
$$
x(t) = e^t (C_1 \cos (2 \, t) + C_2 \sin(2 \, t)).
$$ 
<br>

Now for the initial conditions:
$$
x_0 = x(0) = C_1 \qquad{\rm and} \qquad v_0 =  x'(0) = x(0) + 2 \, C_2,
$$
so 
$$
C_1 = x_0 \sands C_2 = \sfrac 1 2 (v_0 - x_0).
$$

<br/>

Our solution to the IVP is
$$
x(t) = e^t \lp x_0 \cos (2 \, t) + \sfrac {v_0 - x_0} 2 \sin(2 \, t) \rp.
$$

---

Let's consider the solution with initial conditions
$$
x_0 = 1 \sands v_0 = 1 + 2 \sqrt 3, 
$$
sp
$$
C_1 = 1 \sands C_2 = \sqrt 3. 
$$
i
<br>

$\lp 1, \sqrt 3 \rp\, {}$ has polar coordinates $\lp 2, \sfrac \pi 3 \rp, \ {}$ so 
$$
x(t) =  2\, e^t \cos (2 \, t - \sfrac \pi 3).
$$
<br/>

The trajectory oscillates between the graphs of $- 2 \, e^t$ and $2 \, e^t$.


---

## Repeated roots

If we apply our method to the second order homogeneous ODE
$$
x'' - 4 \, x' + 4 \, x = 0, \qquad x(0) = 1, \sands x'(0) = 3,
$$
we obtain the characteristic equation
$$
0 = r^2 - 4 \, r + 4 = (r - 2)^2.
$$ 
&nbsp;
Scalar multiples of $u_1(t) = e^{2 \, t}$ satisfy the ODE, but 
$$
x(t) =  C \, e^{2 \, t} \qquad \Longrightarrow \qquad x(0) = C\qquad {\rm and} \qquad x'(0) = 2 \, C.
$$

Rescalings of $u_1$ can only satisfy IVPs for which
$$
v_0 = x'(0) = 2 \, x(0) = x_0.
$$

---

A version of the existence theorem for solutions of ODEs says that a solution exists for 
*any* choices of $x(0)$ and $x'(0)$. 

***Conclusion:*** We haven't yet found all of the solutions of this ODE. 
<br>

More generally, the ODE
$$
x'' - 2 \, s \, x' + s^2 \, x = 0
$$
has characteristic equation 
$$
r^2 - 2 \, s \, r + s^2 = (r - s)^2.
$$ 
&nbsp;
The functions $x(t) = x_0 e^{s \, t}$ satisfy the IVP
$$
x'' - 2 \, s \, x' + s^2 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = s \, x_0.
$$

---

If we want $x'(0) = v_0 \neq s \, x_0$, we need more "building block" solutions. 
&nbsp;

Product Rule to the rescue! 

Multiply $e^{s \, t}$ by a mystery multiplier $m(t)$, plug that product into the ODE, and see if we can solve the resulting ODE for $m$.
 
If $q(t) = m(t)e^{s \, t}$, then
$$
q'(t) = m'(t)  e^{s \, t} + m(t) e^{s \, t} s = m'(t)  e^{s \, t} + s \, q(t)
$$
and
$$
\begin{aligned}
q''(t) &= m''(t)  e^{s \, t} + \underbrace{m'(t)  e^{s \, t}}_{q'(t) - s \, q(t)} s + s \, q'(t)\\
&= m''(t)  e^{s \, t} + 2 \, s \, q'(t) - s^2 q(t).
\end{aligned}
$$

---

Plugging these expressions for $q'$ and $q''$ into our ODE gives
$$
q''(t) - 2 \, s \, q'(t) + s^2 \, q(t) = m''(t) e^{s \, t}.\phantom{\int_g}
$$
Hence $q(t) = m(t)e^{s \, t}$ is a solution $\, \quad \Longleftrightarrow \quad m''$ is identically zero
$$
\qquad \qquad \qquad \quad \Longleftrightarrow \quad m(t) = C_0 + C_1 \, t
$$
for arbitrary constants $C_0, C_1 \in \R$.
<br>

$$
q(0) = m(0)e^{s \, 0} = m(0) = C_0
$$
and
$$
q'(0) = m'(0)e^{s \, 0} + s \, x(0) = m'(0) + s \, x(0) = C_1 + s \, C_0.
$$
<br>

---

Hence
$$
x(t) = (x_0 + (v_0 - s \, x_0) t)e^{s \, t} $$
is a solution of the IVP
$$
x'' - s \, x' + s^2 \, x = 0, \qquad x(0) = x_0, \qquad {\rm and} \qquad x'(0) = v_0.
$$
<br>

Our example
$$
x'' - 4 \, x' + 4 \, x = 0, \qquad x(0) = 1, \sands x'(0) = 3
$$
has the solution
$$
x(t) = (1 + (3 - 2 \times 1) t)e^{2 \, t} = (1 + t)e^{2 \, t}.
$$
<br>

What about the graphs of solutions of IVPs in the repeated roots case?


---

![](/Images/trajs_2nd_order_hom_F.png){.mx-auto width=520px}

---

![](/Images/trajs_2nd_order_hom_E.png){.mx-auto width=520px}

--

The functions in the previous plot, now with ranges $[0, 1]$ and $[0, 3]$

![](/Images/trajs_2nd_order_hom_G.png){.mx-auto width=520px}

![](/Images/trajs_2nd_order_hom_I.png){.mx-auto width=520px}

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

## An example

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
<br>

To find a particular solution, try a quadratic polynomial
$$
x(t) = u_2 t^2 + u_1 t + u_0.
$$
since $f(t) = 10 \, t^2 + 3 \, t + 2\ {}$ is a quadratic polynomial. 
$$
x'' - 2 \, x' + 5 \, x = 5 \, u_2 t^2 + (5 \, u_1 - 4 u_2) t + (2 \, u_2 - 2 \, u_1 + 5 \, u_0).
$$
<br>
<br>
<br>

---

Matching coefficients with $f(t)$ gives a system of three equations
$$
\begin{aligned}
5 \, u_2 &= 10 \quad \ \, \Longrightarrow \qquad u_2 = 2\\
5 \, u_1 - 4 u_2 &= 3 \qquad \Longrightarrow \qquad u_1 = \frac 1 5 (3 + 4 \times 2) = \frac {11} 5 \\
5 \, u_0 - 2 \, u_1 + 2 \, u_2 &= 2 \qquad \Longrightarrow \qquad u_0 = \frac 1 5 (2 - 2 \times 2 + 2 \times \frac {11} 5) = \frac {12} {25}.
\end{aligned}
$$
<br>

Our particular solution is
$$
x_p(t) = 2 t^2 + \frac {11} 5 t + \frac {12} {25}. 
$$
<br>
<br>
<br>

---

Now we find the complementary solution $x_c$:

Plugging $x(t) = e^{r \, t}$ into the left hand side of the ODE, factoring out the scaling factor, and setting the result equal to 0 gives the characteristic equation
$$
r^2 - 2 \, r + 5 = 0.
$$
<br>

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