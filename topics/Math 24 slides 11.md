## Recap from way back: Nonhomogeneous second order constant coefficient ODEs

When solving ODEs of the form
$$
a \, x'' + b \, x' + c \, x = f,
$$
for some constants $a, b, c \in {\mathbb R}$ and function $f: {\mathbb R} \to {\mathbb R}$, our strategy will be to 
- find **one** solution $x_p$, that we'll call the *particular solution*, then
- find **all** solutions of the associated homogeneous ODE, which we'll call collectively "the" *complementary solution* $x_c$, and finally
- sum $x_c$ and $x_p$ to obtain "the" *general solution*.

If the function $f$ cooperates, we can sometimes find a particular solution that's a linear combination of $f$ and the derivatives of $f$.

"Cooperates" can be described in terms of subspaces and bases.

---

### The method of undetermined coefficients

If the function $f$ on the right hand side of the ODE
$$
L(x) = a \, x'' + b \, x' + c \, x = f,
$$
has the property that all of the derivatives of $f$ belong to a space with a finite basis $\{g_1, g_2, \ldots, g_k \}$, then we try a linear combination of the $g_j$'s as a template for a solution. 

This approach is called the *method of undetermined coefficients*.  
Our nonhomogeneous examples from Week 4 fit this pattern.
&nbsp;
What happens if the derivatives $f', f'', f''', \ldots$ can't all be expressed as linear combinations of a finite basis?

We won't be able to find a particular solutions using only a template and linear algebra. 

We'll need to compute some antiderivatives.

---

## Variation of parameters

The *method of variation of parameters* is a souped up version of the mystery multiplier strategy we used to find all the solutions of a homogeneous ODE with repeated roots. 
&nbsp;
First find the complentary solution $x_c = C_1 x_1 + C_2 x_2.\ {}$  
$\{x_1, x_2 \}$ is basis for the space of solutions of the homogeneous ODE. 

Next, construct what resembles a linear combination, but now with functions $u_1$ and $u_2$ (not constants) multiplying $x_1$ and $x_2$,
$$
x = u_1 x_1 + u_2 x_2,
$$
and try to find choices of $u_1$ and $u_2$ such that $x$ satisfies the nonhomogeneous ODE.
&nbsp;
The sneaky/clever part: in the tradition of "solve two equations for two unknowns", toss another ODE into the recipe.

---

We swap one second order ODE involving $u_1$ and $u_2$ for a pair of first order ODEs that we can solve with linear algebra and integration.

We seek $u_1$ and $u_2$ satisfying
$$
\begin{aligned}
u_1' x_1 + u_2' x_2 &= 0\\
L(x) = L(u_1 x_1 + u_2 x_2) &= f.
\end{aligned}
$$

The crucial trick is to assume $u_1' x_1 + u_2' x_2 = 0$ when evaluating the $x''$ term in $L(x)$.

This is an ODE analog of Gaussian elimination!

If $u_1' x_1 + u_2' x_2 = 0$, then 
$$
(u_1 x_1 + u_2 x_2)' = u_1' x_1 + u_1 x_1' + u_2' x_2 + u_2 x_2' = u_1 x_1' + u_2 x_2',
$$
so
$$
(u_1 x_1 + u_2 x_2)'' = (u_1 x_1' + u_2 x_2')' = u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' .
$$
No second derivatives of $u_1$ or $u_2$!

---

The combination of $L(x_1) = L(x_2) = 0\ {}$ and $\ u_1' x_1 + u_2' x_2 = 0\ {}$  yields convenient cancellations in $L(u_1 x_1 + u_2 x_2)$.

$x =u_1 x_1 + u_2 x_2$ satisfies
$$
\begin{aligned}
L(x) &= a \, x'' + b \, x' + c \, x \\
&= a \left (u_1' x_1' + u_1 x_1'' + u_2' x_2' + u_2 x_2'' \right) + b \left (u_1 x_1' + u_2 x_2'  \right) + c \left (u_1 x_1 + u_2 x_2  \right) \\
&=a \left (u_1' x_1'  + u_2' x_2' \right) + u_1 L(x_1) + u_2 L(x_2) \\
&=a \left (u_1' x_1'  + u_2' x_2' \right) .
\end{aligned}
$$

The pair of ODEs for $u_1$ and $u_2$ is simply
$$
\begin{matrix} u_1' x_1 + u_2' x_2 = 0 \\u_1' x_1'  + u_2' x_2' = \frac 1 a f \end{matrix}
\qquad \Longleftrightarrow \qquad 
\left [ \begin{matrix} x_1 & x_2 \\x_1' & x_2' \end{matrix} \right ]\left [ \begin{matrix} u_1' \\ u_2' \end{matrix} \right ]
= \left [ \begin{matrix} 0 \\ \frac 1 a f\end{matrix} \right ].
$$

Linear independence of $\{x_1, x_2 \}$ guarantees that we can solve for $u_1'$ and $u_2'$.

Finally, find antiderivatives of $u_1'$ and $u_2'$, and construct $x$.

---

### Example

$$
x'' + 3 \, x' + 2 \, x = \frac 1 {1 + e^t}.
$$
The first few derivatives of $f(t) = \frac 1 {1 + e^t}\ {}$ are
$$
f'(t) = \frac{1}{e^t+1}, \quad f''(t) = -\frac{e^t}{\left(e^t+1\right)^2}, \quad f'''(t) = \frac{e^t
   \left(e^t-1\right)}{\left(e^t+1\right)^3}, \quad f^{(4)} = -\frac{e^t \left(-4 e^t+e^{2
   t}+1\right)}{\left(e^t+1\right)^4}.
$$
The derivatives don't cycle around or drop dead, so undetermined coefficients won't work.

The characteristic equation for the associated homogeneous ODE is 
$$
r^2 + 3 \, r + 2 = 0, \qquad {\rm with\ roots} \qquad r = -1, -2,
$$
so the functions 
$$
x_1(t) = e^{-t} \qquad {\rm and} \qquad x_2(t) = e^{-2t} 
$$
form a basis of the solution space of the homogeneous ODE.

---

Following the variation of parameters recipe gives
$$
\begin{aligned}
e^{-t} u_1'(t)+e^{-2 t} u_2'(t) &=0 \\
- e^{-t} u_1'(t) - 2 \, e^{-2 t} u_2'(t) &=\frac 1 {1 + e^t}.
\end{aligned}
$$
Adding the first equation to the second gives
$$
 -e^{-2t} u_2'(t) =\frac 1 {1 + e^t}  \qquad \Longleftrightarrow \qquad u_2'(t) = - \frac {e^{2 t}} {1 + e^t}.
$$
Substituting this expression into the first of our pair of equations gives
$$
0 = e^{-t}u_1'(t) + e^{-2 t} \left ( - \frac {e^{2t}} {1 + e^t} \right )  \qquad \Longleftrightarrow \qquad u_1'(t) = \frac {e^t} {1 + e^t}.
$$
<br/>

Now we need antiderivatives of $u_1'$ and $u_2'$.

---

If we take 
$$
u_1(t) = \ln \left (1 + e^t \right) \qquad {\rm and} \qquad u_2(t) = \ln \left (1 + e^t \right) - e^t .
$$
then our particular solution is
$$
x_p(t) = (u_1 x_1 + u_2 x_2)(t) = e^{-t} \ln \left (1 + e^t \right) + e^{-2 t} \left (\ln \left (1 + e^t \right) - e^t \right) .
$$
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

---

### Another example

$$
y'' + y = \sec x.
$$
&nbsp;
The associated homogeneous ODE is
$$
y'' + y = 0,
$$
so the complementary solution is
$$
y_c = C_1 \cos x + C_2 \sin x.
$$
Substituting 
$$
y_p = u_1(x) \cos x + u_2(x) \sin x.
$$
into the side equation and the original ODE gives 
$$
\begin{align}
u_1'(x) \cos x + u_2'(x) \sin x &= 0 \phantom{\int}\\
%u_1' x_1 + u_2' x_2
u_1'(x) (-\sin x) + u_2'(x) \cos x &= \sec x.
%u_1' x_1'  + u_2' x_2'
\end{align}
$$

---

Solving the first equation for $u_1'(x)$ gives
$$
u_1'(x) = - u_2'(x) {\frac{\sin x}{\cos x}}_\phantom{\int} = - u_2'(x) \, \tan x.
$$

Substituting this expression into the second equation gives
$$
\sec(x) = u_2'(x) \left( - \tan x \, (- \sin x) + \cos x \right) = u_2'(x) \sec x,
$$
using the trigonometric identity $\cos^2(x) + \sin^2(x) = 1$, so 
$$
u_2'(x) = 1 \qquad \text{and}\qquad 
u_1'(x) = - \tan x. \phantom{\int}
$$

If we choose the 'obvious' antiderivatives
$$
u_1(x) = \ln|\cos x|
\qquad \text{and}\qquad
u_2(x) = x,
$$
then
$$
y_p = u_1(x) \cos x + u_2(x) \sin x = \ln|\cos(x)| \, \cos x + x \, \sin x.
$$










