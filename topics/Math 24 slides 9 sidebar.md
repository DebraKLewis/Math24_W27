## Sidebar: They're all exponentials! 

The expressions for distinct roots of the auxillary polynomial can all be expressed in therms of exponentials if we use Euler's formula for complex exponentials.
&nbsp;

If $b \neq 0$ and $b^2 < 4 \, a \, c$, the roots of the quadratic polynomial are complex, with nonzero real and imaginary parts.

Let $\alpha + \beta \, i$ and $\alpha - \beta \, i$ be the complex roots. 

There are multiple ways to approach solving the homogeneous ODE in this case. 

One approach "complexifies" the context, not by making it complicated, but by using complex-valued functions and linear algebra over the complex numbers ${\mathbb C}$. 

Another approach makes use of the Product Rule and the solutions we've already found for situations with purely real and purely imaginary roots.

---

Those two approaches are linked by Euler's formula for the exponential of a complex number $z = x + y \, i$
$$
e^z = e^{x + y \, i} = e^x (\cos y + i \, \sin y).
$$
Recall that the real and imaginary parts of a complex number $z$ can be expressed as linear combinations of $z$ and its complex conjugate $\overline z$.

Euler's Formula states that the real part of $e^z = e^{x + y \, i}$ is
$$
e^x \cos y = \frac {e^{x + y \, i} + e^{x - y \, i}} 2 = \frac {e^z + e^{\overline z}} 2
$$
and the imaginary part is
$$
e^x \sin y = \frac {e^{x + y \, i} - e^{x - y \, i}} {2 \, i} = \frac {e^z - e^{\overline z}} {2\, i}.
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