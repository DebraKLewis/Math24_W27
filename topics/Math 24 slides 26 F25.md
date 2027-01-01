## Power series methods

The power series method is a template-based strategy that can be applied to nonlinear ODEs, but is easiest to learn when applied to linear ODEs. 
<br>

Our template will be a *power series*
$$
x(t) = \sum_{k = 0}^\infty a_k t^k = a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots
$$
<br>

Using the notation $\ m_k(t) = t^k\ {}$ for monomials, 
$$
x = \sum_{k = 0}^\infty a_k m_k = a_0 m_0 + a_1 m_1 + a_2 m_2 + a_3 m_3 + \cdots
$$

---

## Blast from the past: Taylor's series

The Taylor series of a function $x$ at a point $t_0$ is given by
$$
\sum_{k = 0}^\infty x^{(k)}(t_0) \frac {t^k}{k!}.
$$
We can think of our power series method as reverse engineering the Taylor series at $t = 0$ of the solution of our IVP.

When computing a Taylor series, you start with a known function $x$ and construct a power series by computing the derivatives of $x$.

When applying the power series method, you start with a power series with unknown coefficients and construct a function, using the IVP to determine relationships among the coefficients in the power series.

---

### Taylor series example 

Compute the Taylor series of 
$$x(t) = \cos t$$ 
at $t = 0$.

We need to compute the derivatives of $x$ at $t = 0$. 
$$
\begin{align}
x(t) = \cos t \qquad \Longrightarrow \qquad & x(0) = 1 \\[3pt]
x'(t) = - \sin t \qquad \Longrightarrow \qquad & x'(0) = 0 \\[3pt]
x''(t) = - \cos t \qquad \Longrightarrow \qquad & x''(0) = -1 \\[3pt]
x^{(3)}(t) = \sin t \qquad \Longrightarrow \qquad & x^{(3)}(0) = 0 
\end{align}
$$
and so on.  

---

The pattern repeats every four derivatives:
$$
\begin{align}
x^{(4k)}(t) = \cos t \qquad \Longrightarrow \qquad & x^{(4k)}(0) = 1 \\[3pt]
x^{(4k+1)}(t) = - \sin t \qquad \Longrightarrow \qquad & x^{(4k+1)}(0) = 0 \\[3pt]
x^{(4k+2)}(t) = - \cos t \qquad \Longrightarrow \qquad & x^{(4k+2)}(0) = -1 \\[3pt]
x^{(4k + 3)}(t) = \sin t \qquad \Longrightarrow \qquad & x^{(4k+3)}(0) = 0
\end{align}
$$
for $k = 0, 1, 2, \ldots.$
<br>

SERIES EXPANSION FOR COSINE

---

### Differentiating power series

We will differentiate power series term by term. 
$$
x(t) = \sum_{k = 0}^\infty a_k t^k,\qquad {\rm i.e.} \qquad x = \sum_{k = 0}^\infty a_k m_k,
$$
$\Longrightarrow$
$$
\begin{align}
x'(t) &= \frac {d \ }{dt} \left (a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots \right) \\
&= a_1 + a_2 2 \, t + a_3 3 \, t^2 + \cdots.
\end{align}
$$
<br>

We're just introducing the strategy here, so we'll set aside technical details about convergence of power series.  

---

Using $\ m_0' = 0\ {}$ and $\ m_k = k \, m_{k - 1}\ {}$ if $\ k > 0, \ {}$ we can write 
$$
x' = \sum_{k = 0}^\infty a_k m_k' =  \sum_{k = 1}^\infty a_k k\, m_{k - 1}.
$$

If we set $j = k - 1$, then 
$$
a_k k \, m_{k - 1} = a_{j + 1} (j + 1) m_j.
$$
$j = 0$ when $k = 1$, so
$$
x' =  \sum_{k = 1}^\infty a_k k \, m_{k - 1} = \sum_{j = 0}^\infty a_{j + 1} (j + 1) m_j.
$$
<br>

It doesn't matter what index letter we use in a sum, as long as we use it consistently!

---

Differentiating again gives
$$
\begin{align}
\frac {d^2 \ }{dt^2} \left (a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots \right)
&= \frac {d \ }{dt} \left (a_1 + a_2  2 \, t + a_3 3 \, t^2 + \cdots \right)\\
&= 2 a_2  + a_3 3 \, (2 t) + \cdots 
\end{align}
$$
More precisely,
$$
\begin{align}
x'' &= \left ( x' \right )'\\[3pt] 
&= \sum_{j = 0}^\infty a_{j + 1} (j + 1) m_j' \\[3pt]
&=\sum_{j = 1}^\infty a_{j+1} (j + 1) j \, m_{j - 1} .
\end{align}
$$

---

If we set $\ell = j - 1$, for $j > 0$, then 
$$j + 1 =(\ell + 1) + 1 = \ell + 2$$ 
$\Longrightarrow$
$$
a_{j + 1} (j + 1) j \, m_{j - 1} = a_{\ell + 2} (\ell + 2)(\ell + 1)m_\ell.
$$

$\ell = 0\ {}$ when $\ j = 1, \ {}$ so
$$
\begin{align}
x'' &=  \sum_{j = 1}^\infty a_{j+1} (j + 1) m_{j - 1} \\[3pt] 
&= \sum_{\ell = 0}^\infty a_{\ell + 2} (\ell + 2)(\ell + 1) m_\ell.
\end{align}
$$

We now need to compute the appropriate linear combination of $x'', x'$, and $x$.

---

### The plan: start simple, build up from there

Power series methods can be used in a wide variety of situations. 
<br>

We'll start with familiar territory&mdash;constant coefficient second order linear ODEs&mdash; and then consider nonconstant coefficients.
<br>

If we have a nonhomogeneous second order linear ODE $\ L(t)(x) = f(t)\ {}$ and know the Taylor series expansion for $f$, that situation is a *relatively* straightforward generalization of the homogeneous case: we will still match coefficients term by term. 
<br>

Nonlinear ODEs can get significantly messier.

---

## The constant coefficient homogeneous case

If we have a second order constant coefficient homogeneous IVP
$$
x'' + b \, x' + c \, x = 0, \qquad \quad x(0) = x_0 \qquad {\rm and} \qquad  x'(0) = v_0,
$$
we can plug in our power series template and then regroup terms:
$$
\begin{align}
x'' + b \, x' + c \, x &=\sum_{k = 0}^\infty a_{k + 2} (k + 2)(k + 1) m_k  \\[3pt]
&\qquad {} + b \,\sum_{k = 0}^\infty a_{k + 1} (k + 1) m_k + c \sum_{k = 0}^\infty a_k m_k \\[3pt]
&=\sum_{k = 0}^\infty \left ((k + 2)(k + 1) a_{k + 2} + b \, (k + 1)a_{k + 1} + c\,  a_k\right)m_k.
\end{align}
$$

---

The power series
$$
x(t) = \sum_{k = 0}^\infty a_k t^k = a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots
$$
equals the zero function $\quad \Longleftrightarrow\quad a_j = 0, j = 0, 1, 2, \ldots.$
<br>

Our template lets us swap a homogeneous linear ODE for infinitely many algebraic equations
$$
(k + 2)(k + 1) a_{k + 2} + b \, (k + 1)a_{k + 1} + c \, a_k  = 0
$$
for $k = 0, 1, 2, \ldots$.
<br>

Why is this supposedly useful? Do we really want to solve an infinite number of equations?

---

We can solve for higher indexed unknowns in terms of lower indexed ones:  
$$
a_{k + 2} = - \frac {b \, (k + 1)a_{k + 1} + c \, a_k}{(k + 2)(k + 1)}.
$$
<br>

These kinds of equations are called *recurrence relations*.
<br>

The initial conditions
$$
x_0 = x(0) = a_0 \qquad \qquad {\rm and} \qquad \quad v_0 = x'(0) = a_1
$$
give us 
$$
a_2 = - \frac {b \, a_1 + c \, a_0}{2} = - \frac {b \, v_0 + c \, x_0 }{2}.
$$

---

Using $a_0, a_1, a_2$, we can compute
$$
a_3 = - \frac {b \, a_2 + c \, a_1}{6}, \qquad a_4 = - \frac {b \, a_3 + c \, a_2}{12}, 
$$
and so on.
<br>

Each coefficient (after the first two) depends on the two previous coefficients, and the constants $b$ and $c$.

---

### Example (with familiar solutions)

$$
x''(t) + x(t) = 0, \qquad \quad x(0) = x_0 \qquad {\rm and} \qquad x'(0) = v_0. 
$$
<br>

We know that the solution is 
$$
x(t) = x_0 \cos t + v_0 \sin t,
$$
but let's rediscover this solution using our new technique.
<br>

We have $b = 0$ and $c = 1$, so
$$
a_{k + 2} = - \frac {a_k}{(k + 2)(k + 1)}.
$$

---

If $x(0) = x_0$ and $x'(0) = v_0$, then
$$
\begin{align}
a_0 &= x_0 \\[4pt]
a_1 &= v_0 \\[4pt] 
a_2 &= - \frac {a_0} 2 = - \frac {x_0} 2 \\[4pt]
a_3 &= - \frac {a_1} {3 \times 2} = - \frac {v_0} 6 \\[4pt]  
a_4 &= - \frac {a_2} {4 \times 3} = \frac {x_0} {24} \\[4pt]
a_5 &= - \frac {a_3} {5 \times 4} = \frac {v_0} {120}, 
\end{align}
$$
and so on.

---

A pattern emerges: 
$$
a_{2k} = (-1)^k \frac {x_0}{(2k)!}
\qquad \qquad {\rm and} \qquad \qquad 
a_{2k +1} = (-1)^k \frac {v_0}{(2k + 1)!}.
$$
<br>

We have different expressions for the even and odd coefficients.

$$
\begin{align}
x(t) &= \sum_{k = 0}^\infty a_k t^k \\[4pt]
&= \sum_{j = 0}^\infty (-1)^j \left ( \frac {x_0}{(2j)!} t^{2j} + \frac {v_0}{(2j + 1)!} t^{2j +1}\right) \\[4pt]
&= x_0 \sum_{j = 0}^\infty (-1)^j  \frac {t^{2j}}{(2j)!} + v_0 \sum_{j = 0}^\infty(-1)^j \frac {t^{2j +1}}{(2j + 1)!} .
\end{align}
$$

---

If we recall from calculus (or precalc) that
$$
\cos t =\sum_{j = 0}^\infty (-1)^j \frac {t^{2j}}{(2j)!} 
\quad \quad {\rm and} \quad \quad \sin t = \sum_{j = 0}^\infty(-1)^j\frac {t^{2j +1}}{(2j + 1)!},
$$
we can recognize that our solution can be written as
$$
x(t) 
= x_0 \cos t + v_0 \sin t.
$$
<br>

On the other hand, if we didn't already know the series expansions for sine and cosine, we could use this approach to derive them!

---

## An example with nonconstant coefficients

Let's consider an example with one nonconstant coefficient:
$$
x''(t) + t \, x'(t) + x(t) = 0, \quad \quad {\rm i.e.} \quad \quad x'' + m_1 x' + x = 0,
$$
with initial conditions 
$$x(0) = x_0 \qquad \quad \text{and}\qquad \quad x'(0) = v_0.$$ 
<br/>

We'll use the relationship 
$$
\begin{align}
m_1(t) m_k'(t) &= t \, k \, t^{k - 1} \\[3pt]
&=  k\, t^k \\[3pt]
&= k \,  m_k(t).
\end{align}
$$

---

If 
$$x = \sum_{k = 0}^\infty a_k m_k,$$ 
then
$$
\begin{align}
m_1  x' &= m_1 \sum_{k = 0}^\infty a_k m_k' \\[3pt]
&= \sum_{k = 0}^\infty a_k m_1 m_k'\\[3pt]
&=\sum_{k = 0}^\infty a_k k \, m_k.
\end{align}
$$

---

If we plug our template $x = \sum_{k = 0}^\infty a_k m_k$ into the ODE and regroup terms, we now have 
$$
\begin{align}
x'' + m_1  x' + x &=\sum_{k = 0}^\infty a_k m_k + \sum_{k = 0}^\infty a_k k \,m_k + \sum_{k = 0}^\infty a_{k + 2} (k + 2)(k + 1) m_k \\
&=\sum_{k = 0}^\infty \left ( (1 + k) a_k + (k + 2)(k + 1) a_{k + 2}  \right)m_k.
\end{align}
$$
Hence 
$$
x'' + m_1  x' + x = 0 \qquad \Longleftrightarrow \qquad (1 + k) a_k + (k + 2)(k + 1) a_{k + 2} = 0
$$
for $k = 0, 1, 2, \ldots$

We can solve for $a_{k + 2}$ in terms of $a_k$:
$$
a_{k + 2} = - \frac {(1 + k) a_k}{(k + 2)(k + 1)}.
$$

---

We have 
$$
\begin{align}
a_0 &= x_0 \\
a_1 &= v_0 \\
a_2 &=- \frac {(1 + 0) a_0}{(0 + 2)(0 + 1)} = - \frac {x_0}2 \\
a_3 &=- \frac {(1 + 1) a_1}{(1 + 2)(1 + 1)} = - \frac {v_0}6 
\end{align}
$$
and so on. 
<br>

We could find the general pattern, but the bookkeeping gets a little messy and the solution isn't a familiar one, so let's stop here.