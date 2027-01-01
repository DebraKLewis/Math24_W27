## Return to one dimension

We return to 1D ODEs this week. Our solutions will be scalar functions.

The method of variation of parameters generalizes the technique we developed for solving nonhomogeneous second order constant coefficient ODEs. 

It requires patience, but can find solutions in situations where our earlier methods fail.
<br/>

Power series methods are, in theory, applicable to a wide variety of 1D ODEs: we plug a "template" power series into the given ODE and extract relationships between the coefficients of the terms in the power series. 

In practice, we are most likely to get tidy relationships between the coefficients if the ODE has some nice structure.
<br/>

We'll only work briefly with these methods. You won't be tested on them!

---

### Recap from way back: Nonhomogeneous second order constant coefficient ODEs

When solving ODEs of the form
$$
a \, x'' + b \, x' + c \, x = f,
$$
for some constants $a, b, c \in {\mathbb R}$ and function $f: {\mathbb R} \to {\mathbb R}$, we
- find **one** solution $x_p$, called a *particular solution*, then $\phantom{\int_\int}$
- find **all** solutions of the associated homogeneous ODE, which we'll call collectively the *complementary solution* $x_c$, and finally$\phantom{\int_\int}$
- sum $x_c$ and $x_p$ to obtain the *general solution*.

---

### The method of undetermined coefficients

If the function $f$ on the right hand side of the ODE
$$
L(x) = a \, x'' + b \, x' + c \, x = f,
$$
has the property that all of the derivatives of $f$ belong to a space with a finite basis 
$$\{g_1, g_2, \ldots, g_k \},$$
then we try a linear combination of the $g_j$'s as a template for a solution. 
<br>

This approach is called the *method of undetermined coefficients*.  

---

What happens if the derivatives $f', f'', f''', \ldots$ can't all be expressed as linear combinations of a finite basis?
<br>

We won't be able to find a particular solutions using only a template and linear algebra. 
<br>

We'll need to combine linear algebra and calculus.

In particular, we'll need to compute some antiderivatives.

---

## Variation of parameters

The *method of variation of parameters* is a souped up version of the mystery multiplier strategy we used to find all the solutions of a homogeneous ODE with repeated roots. 
&nbsp;
First find the complentary solution $x_c = C_1 x_1 + C_2 x_2.\ {}$ 

$\{x_1, x_2 \}$ is basis for the space of solutions of the homogeneous ODE. 
<br>

Next, construct what resembles a linear combination, but now with functions $u_1$ and $u_2$ (not constants) multiplying $x_1$ and $x_2$:
$$
x = u_1 x_1 + u_2 x_2.
$$

and try to find choices of $u_1$ and $u_2$ such that $x$ satisfies the nonhomogeneous ODE.

---

The sneaky/clever part: in the tradition of "solve two equations for two unknowns", toss another ODE into the recipe.
<br>

We swap one second order ODE involving $u_1$ and $u_2$ for a pair of first order ODEs that we can solve with linear algebra and integration.

We seek $u_1$ and $u_2$ satisfying
$$
\eqa{
L(x) := L(u_1 x_1 + u_2 x_2) &= f \\
u_1' x_1 + u_2' x_2 &= 0.
}
$$

The second equation eliminates second derivatives of $u_1$ and $u_2$ from the first equation!

---

If $u_1' x_1 + u_2' x_2 = 0$, then 
$$
\eqa{
(u_1 x_1 + u_2 x_2)' &= u_1' x_1 + u_1 x_1' + u_2' x_2 + u_2 x_2' \\
&= u_1 x_1' + u_2 x_2',
}
$$
so
$$
\eqa{
(u_1 x_1 + u_2 x_2)'' &= (u_1 x_1' + u_2 x_2')' \\
&= u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' .
}
$$

No second derivatives of $u_1$ or $u_2$!

$$L(x_1) = L(x_2) = u_1' x_1 + u_2' x_2 = 0\phantom{\int_\int}$$
yields convenient cancellations in $L(u_1 x_1 + u_2 x_2)$.

---

$$
x =u_1 x_1 + u_2 x_2
$$ 
satisfies
$$
\eqa{
L(x) &= a \, x'' + b \, x' + c \, x \\[3pt]
&= a \left (u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' \right) + b \left (u_1 x_1' + u_2 x_2'  \right) + c \left (u_1 x_1 + u_2 x_2  \right) \\[3pt]
&=a \left (u_1' x_1'  + u_2' x_2' \right) + u_1 L(x_1) + u_2 L(x_2) \\[3pt]
&=a \left (u_1' x_1'  + u_2' x_2' \right) .
}
$$

$u_1$ and $u_2$ are determined by the linear system of ODEs 
$$
\begin{matrix} u_1' x_1 + u_2' x_2 = 0 \\u_1' x_1'  + u_2' x_2' = \frac 1 a f \end{matrix}
\qquad \Longleftrightarrow \qquad 
\left [ \begin{matrix} x_1 & x_2 \\x_1' & x_2' \end{matrix} \right ]\left [ \begin{matrix} u_1' \\ u_2' \end{matrix} \right ]
= \left [ \begin{matrix} 0 \\ \frac 1 a f\end{matrix} \right ].
$$

---

*Note:* We've spent a lot of time working with linear systems with constant coefficients. Here the coefficients are functions of the independent variable $t$.
<br> 

Linear independence of $\{x_1, x_2 \}$ guarantees that we can solve for $u_1'$ and $u_2'$.

Finally, find antiderivatives of $u_1'$ and $u_2'$, and construct $x$.
<br>

*Note:* Using variation of parameters when it isn't necessary won't give an incorrect answer.

It just might involve a lot of unnecessary calculation.

---

### Example #1

$$
x'' + x = \sec t.
$$

The first few derivatives of $f(t) = \sec t \ {}$ are
$$
\eqa{
f'(t) &= \sec t \, \tan t\\[3pt]
f''(t) &= \sec t \lp \tan^2 t + \sec^2 t \rp\\[3pt]
f'''(t) &= \sec t \, \tan t \lp 4 \, \sec^2 t + 5 \, \tan^2 t \rp.
}
$$

These derivatives don't seem likely to settle down into a low dimensional subspace.

This looks like a job for variation of parameters!

---


The associated homogeneous ODE is
$$
x'' + x = 0,
$$
so the complementary solution is
$$
x_c = c_1 \cos t + c_2 \sin t.
$$

Substituting 
$$
x = u_1(t) \cos t + u_2(t) \sin t
$$
into the original ODE and the side equation gives 
$$
\eqa{
%u_1' t_1 + u_2' t_2
u_1'(t) (-\sin t) + u_2'(t) \cos t &= \sec t\phantom{\int}\\
u_1'(t) \cos t + u_2'(t) \sin t &= 0 .
%u_1' t_1'  + u_2' t_2'
}
$$

---

Solving the second equation for $u_1'(t)$ gives
$$
u_1'(t) = - u_2'(t) {\frac{\sin t}{\cos t}} = - u_2'(t) \, \tan t.
$$

<Spacer/>

Substituting this expression into the first equation gives
$$
\eqa{
\sec t &= u_2'(t) \left( - \tan t \, (- \sin t) + \cos t \right) \\[3pt]
&= u_2'(t) \lp \frac {\sin^2 t} {\cos t} + \cos t  \rp \\[3pt]
&= u_2'(t) \lp  \frac {\sin^2 t + \cos^2 t} {\cos t} \rp \\[3pt]
&= u_2'(t) \sec t.
}
$$

---

Hence
$$
u_2'(t) = 1 \qquad \text{and}\qquad 
u_1'(t) = - \tan t. \phantom{\int}
$$
<br>

If we choose the 'obvious' antiderivatives
$$
u_1(t) = \ln|\cos t|
\qquad \text{and}\qquad
u_2(t) = t,
$$
then
$$
\eqa{
x_p &= u_1(t) \cos t + u_2(t) \sin t\\[3pt]
&= \ln|\cos t| \, \cos t + t \, \sin t
}
$$
and hence the general solution is
$$
x = x_p + x_c 
= (\ln|\cos t| + c_1) \cos t + (t + c_2)  \sin t.
$$

---

## Example #2

$$
x'' + 3 \, x' + 2 \, x = \frac 1 {1 + e^t}.
$$
The first few derivatives of $f(t) = \frac 1 {1 + e^t}\ {}$ are
$$
\eqa{
f'(t) &= \tfrac{1}{e^t+1} \\[3pt]
f''(t) &= -\tfrac{e^t}{\left(e^t+1\right)^2}  \\[3pt]
f'''(t) &= \tfrac{e^t
   \left(e^t-1\right)}{\left(e^t+1\right)^3} \\[3 pt]
f^{(4)} &= -\tfrac{e^t \left(-4 e^t+e^{2
   t}+1\right)}{\left(e^t+1\right)^4}.
}
$$

These derivatives don't seem likely to settle down into a low dimensional subspace, either.

---

The characteristic equation for the associated homogeneous ODE is 
$$
0 = r^2 + 3 \, r + 2 = (r + 1)(r + 2), \qquad {\rm with\ roots} \qquad 
$$
with roots $r = -1, -2$, so the functions 
$$
x_1(t) = e^{-t} \qquad {\rm and} \qquad x_2(t) = e^{-2t} 
$$
form a basis of the solution space of the homogeneous ODE.
<br>

Following the variation of parameters recipe gives
$$
\eqa{
- e^{-t} u_1'(t) - 2 \, e^{-2 t} u_2'(t) &=\frac 1 {1 + e^t} \\[3pt]
e^{-t} u_1'(t)+e^{-2 t} u_2'(t) &=0.
}
$$

---

Adding the second equation to the first gives
$$
 -e^{-2t} u_2'(t) =\frac 1 {1 + e^t}  \qquad \Longleftrightarrow \qquad u_2'(t) = - \frac {e^{2 t}} {1 + e^t}.
$$
Substituting this expression into the second equation gives
$$
0 = e^{-t}u_1'(t) + e^{-2 t} \left ( - \frac {e^{2t}} {1 + e^t} \right )  \qquad \Longleftrightarrow \qquad u_1'(t) = \frac {e^t} {1 + e^t}.
$$
<br/>

Now we need antiderivatives of $u_1'$ and $u_2'$.

Let's take
$$
u_1(t) = \ln \left (1 + e^t \right) \qquad {\rm and} \qquad u_2(t) = u_1(t) - e^t .
$$

---

These choices give the  particular solution 
$$
\eqa{
x_p(t) &= (u_1 x_1 + u_2 x_2)(t) \\[3pt]
&= e^{-t} u_1(t) + e^{-2 t} \lp u_1(t) - e^t \rp \\[3pt]
&= \lp e^{-t} + e^{-2 t} \rp u_1(t) - e^{-t} \\[3pt]
&= \lp e^{-t} + e^{-2 t} \rp \ln \left (1 + e^t \right) - e^{-t}.
} 
$$
<br/>

The general solution is
$$
x(t) = \lp e^{-t} + e^{-2 t} \rp \ln \left (1 + e^t \right) + c_1  e^{-t} + c_2 e^{-2 \, t}.
$$