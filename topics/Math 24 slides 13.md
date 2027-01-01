---
marp: true
paginate: true
---

## Power series methods

The power series method is a template-based strategy that can be applied to nonlinear ODEs, but is easiest to learn when applied to linear ODEs. 

Our template will be a *power series*
$$
x(t) = \sum_{k = 0}^\infty a_k t^k = a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots
$$
Using our notation $m_k(t) = t^k$ for monomials, 
$$
x = \sum_{k = 0}^\infty a_k m_k = a_0 m_0 + a_1 m_1 + a_2 m_2 + a_3 m_3 + \cdots
$$
We'll focus on second order homogeneous ODEs with polynomial coefficients
$$
x''(t) + b(t) x'(t) + c(t) x(t) = 0.
$$

---

### Differentiating power series

We'll set aside technical details about convergence of power series.  
Those details are crucial, but not central to the strategy, and we're just introducing the strategy here.

We will differentiate power series term by term. 
If
$$
x(t) = \sum_{k = 0}^\infty a_k t^k\qquad {\rm i.e.} \qquad x = \sum_{k = 0}^\infty a_k m_k,
$$
then
$$
\begin{align}
x'(t) &= \frac {d \ }{dt} \left (a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots \right) \\
&= a_1 + a_2 2 \, t + a_3 3 \, t^2 + \cdots.
\end{align}
$$

---

Equivalently, using
$$
m_0' = 0 \qquad \qquad {\rm and} \qquad \qquad m_k = k \, m_{k - 1} \qquad {\rm if \ k > 0}.
$$
we can write 
$$
x' = \sum_{k = 0}^\infty a_k m_k' =  \sum_{k = 1}^\infty a_k k\, m_{k - 1}.
$$

If we set $j = k - 1$, then 
$$
a_k k \, m_{k - 1} = a_{j + 1} (j + 1) m_j,
$$
and $j = 0$ when $k = 1$, so
$$
x' =  \sum_{k = 1}^\infty a_k k \, m_{k - 1} = \sum_{j = 0}^\infty a_{j + 1} (j + 1) m_j.
$$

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
x'' = \left ( x' \right )' = \sum_{j = 0}^\infty a_{j + 1} (j + 1) m_j' =\sum_{j = 1}^\infty a_{j+1} (j + 1) j \, m_{j - 1} .
$$
If we set $\ell = j - 1$, then $j + 1 =(\ell + 1) + 1 = \ell + 2$, so
$$
a_{j + 1} (j + 1) j \, m_{j - 1} = a_{\ell + 2} (\ell + 2)(\ell + 1)m_\ell,
$$
and $\ell = 0$ when $j = 1$, so
$$
x'' =  \sum_{j = 1}^\infty a_{j+1} (j + 1) m_{j - 1} = \sum_{\ell = 0}^\infty a_{\ell + 2} (\ell + 2)(\ell + 1) m_\ell.
$$

---

***Important reminder:***

It doesn't matter what index letter we use in a sum, as long as we use it consistently!
$$
\sum_{k = 0}^\infty a_k t^k = a_0 + a_1 t + a_2 t^2 + a_3 t^3 + \cdots = \sum_{j = 0}^\infty a_j t^j .
$$

If we have a second order constant coefficient IVP
$$
x'' + b \, x' + c \, x = 0, \qquad \quad x(0) = x_0 \qquad \qquad {\rm and} \qquad \quad x'(0) = v_0,
$$
we can plug in our template $x = \sum_{k = 0}^\infty a_k m_k$ and then regroup terms
$$
\begin{align}
x'' + b \, x' + c \, x &=\sum_{k = 0}^\infty a_{k + 2} (k + 2)(k + 1) m_k  + b \,\sum_{k = 0}^\infty a_{k + 1} (k + 1) m_k + c \sum_{k = 0}^\infty a_k m_k \\
&=\sum_{k = 0}^\infty \left ((k + 2)(k + 1) a_{k + 2} + b \, (k + 1)a_{k + 1} + c\,  a_k\right)m_k.
\end{align}
$$

---

Our template lets us swap an ODE for infinitely many algebraic equations
$$
(k + 2)(k + 1) a_{k + 2} + b \, (k + 1)a_{k + 1} + c \, a_k  = 0
$$
for $k = 0, 1, 2, \ldots$.

Why is this potentially useful?

We can solve for higher indexed unknowns in terms of lower indexed ones:  
$$
a_{k + 2} = - \frac {b \, (k + 1)a_{k + 1} + c \, a_k}{(k + 2)(k + 1)}.
$$
The initial conditions
$$
x_0 = x(0) = a_0 \qquad \qquad {\rm and} \qquad \quad v_0 = x'(0) = a_1
$$
give us 
$$
a_2 = - \frac {b \, a_1 + c \, a_0}{2} = - \frac {b \, v_0 + c \, x_0 }{2},
$$

---

Using $a_0, a_1, a_2$, we can compute
$$
a_3 = - \frac {b \, a_2 + c \, a_1}{6}, \qquad a_4 = - \frac {b \, a_3 + c \, a_2}{12}, 
$$
and so on.

### Example (with familiar solutions)

$$
x''(t) + x(t) = 0, \qquad \quad x(0) = x_0 \qquad \qquad {\rm and} \qquad \quad x'(0) = v_0. 
$$

We know that the solution is 
$$
x(t) = x_0 \cos t + v_0 \sin t,
$$
but let's rediscover this solution using our new technique.

We have $b = 0$ and $c = 1$, so
$$
a_{k + 2} = - \frac {a_k}{(k + 2)(k + 1)}.
$$

---

If $x(0) = x_0$ and $x'(0) = v_0$, then
$$
a_0 = x_0, \qquad a_1 = v_0, \qquad a_2 = - \frac {a_0} 2 = - \frac {x_0} 2, \qquad a_3 = - \frac {a_1} {3 \times 2} = - \frac {v_0} 6,  
$$
$$
a_4 = - \frac {a_2} {4 \times 3} = \frac {x_0} {24}, \qquad a_5 = - \frac {a_3} {5 \times 4} = \frac {v_0} {120}, 
$$
and so on.

A pattern emerges: 
$$
a_{2k} = (-1)^k \frac {x_0}{(2k)!}
\qquad \qquad {\rm and} \qquad \qquad 
a_{2k +1} = (-1)^k \frac {v_0}{(2k + 1)!}.
$$
We have different expressions for the even and odd coefficients.

$$
x(t) = \sum_{k = 0}^\infty a_k t^k 
= \sum_{j = 0}^\infty (-1)^j \left ( \frac {x_0}{(2j)!} t^{2j} + \frac {v_0}{(2j + 1)!} t^{2j +1}\right).
$$

---

To emphasize the role of the initial data, we can write this solution as the sum of two power series

$$
x(t) 
= x_0 \sum_{j = 0}^\infty (-1)^j  \frac {t^{2j}}{(2j)!} + v_0 \sum_{j = 0}^\infty(-1)^j \frac {t^{2j +1}}{(2j + 1)!} .
$$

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

---

## An example with nonconstant coefficients

Let's add a nonconstant multiple of $x'$ to our previous example:
$$
x''(t) + t \, x'(t) + x(t) = 0, \quad \quad {\rm i.e.} \quad \quad x'' + m_1 x' + x = 0,
$$
with initial conditions $x(0) = x_0$ and $x'(0) = v_0$. 
<br/>

Using the relationship 
$$
m_1(t) m_k'(t) = t \, k \, t^{k - 1} =  k\, t^k = k \,  m_k(t)
$$
we see that if $x = \sum_{k = 0}^\infty a_k m_k$, then
$$
m_1  x' = m_1 \sum_{k = 0}^\infty a_k m_k' = \sum_{k = 0}^\infty a_k m_1 m_k' =\sum_{k = 0}^\infty a_k k \, m_k.
$$

---

If we plug our template $x = \sum_{k = 0}^\infty a_k m_k$ into the ODE and regroup terms, we now have 
$$
\begin{align}
x'' + m_1  x' + x &=\sum_{k = 0}^\infty a_k m_k + \sum_{k = 0}^\infty a_k k \,m_k + \sum_{k = 0}^\infty a_{k + 2} (k + 2)(k + 1) m_k \\
&=\sum_{k = 0}^\infty \left ( (1 + k) a_k + (k + 2)(k + 1) a_{k + 2}  \right)m_k.
\end{align}
$$
Hence $x'' + m_1  x' + x = 0$ if and only if
$$
(1 + k) a_k + (k + 2)(k + 1) a_{k + 2} = 0
$$
for $k = 0, 1, 2, \ldots$. 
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

We could find the general pattern, but the bookkeeping gets a little messy and the solution isn't a familiar one, so let's stop here.

---

## Blast from the past: Taylor's series

The Taylor series of a function $x$ at a point $t_0$ is given by
$$
\sum_{k = 0}^\infty x^{(k)}(t_0) \frac {t^k}{k!}.
$$
We can think of our power series method as reverse engineering the Taylor series at $t = 0$ of the solution of our IVP.

When computing a Taylor series, you start with a known function $x$ and construct a power series by computing the derivatives of $x$.

When applying the power series method, you start with a power series (with unknown coefficients) and construct a function, by using the IVP to determine relationships among the coefficients in the power series.

---

### Optional extra: Taylor series example 

Compute the Taylor series of $x(t) = \cos t$ at $t = 0$.

We need to compute the derivatives of $x$ at $t = 0$. 
$$
\begin{align}
x(t) = \cos t \qquad \Longrightarrow \qquad & x(0) = 1 \\
x'(t) = - \sin t \qquad \Longrightarrow \qquad & x'(0) = 0 \\
x''(t) = - \cos t \qquad \Longrightarrow \qquad & x''(0) = -1 \\
x^{(3)}(t) = \sin t \qquad \Longrightarrow \qquad & x^{(3)}(0) = 0 
\end{align}
$$
and so on.  


The pattern repeats every four derivatives:
$$
\begin{align}
x^{(4k)}(t) = \cos t \qquad \Longrightarrow \qquad & x^{(4k)}(0) = 1 \\
x^{(4k+1)}(t) = - \sin t \qquad \Longrightarrow \qquad & x^{(4k+1)}(0) = 0 \\
x^{(4k+2)}(t) = - \cos t \qquad \Longrightarrow \qquad & x^{(4k+2)}(0) = -1 \\
x^{(4k + 3)}(t) = \sin t \qquad \Longrightarrow \qquad & x^{(4k+3)}(0) = 0.
\end{align}
$$

