### Recap: Separable, exact, and linear first order 1D ODEs

A first order 1D ODE is *separable* if it can be put in the form
$$
x' = f(t, x) = g(t) h(x)
$$
for some functions $g, h: \R \to \R$.

To "separate" the ODE, we bring all of the terms depending on the independent variable to one side, and all of the terms depending on the dependent variable to the other side. 
$$
\frac {x'}{h(x)} = g(t).
$$

We then find *implicit solutions* by finding anti-derivatives for each side and equating them. 

$$
\int \frac {dx}{h(x)} = \int g(t) dt + c.
$$

---

An ODE in the form
$$
M(x, y) + N(x, y) y' = 0 \qquad \text{or} \qquad M(x, y) dx + N(x, y) dy = 0,
$$
is *exact* if there's a function $F$ such that
$$
\frac {\partial F}{\partial x} = M \sands \frac {\partial F}{\partial y} = N.
$$
<br>

To find implicit solutions $F(x, y) = k$ of an exact ODE, we can either find $c$ such that 
$$
F(x, y) = \int^x M(u, y) du + c(y) \qquad \text{satisfies} \qquad 
\frac {\partial F}{\partial y} = N,
$$
or $\tilde c$ such that 
$$
F(x, y) = \int^y N(x, u) du + \tilde c(x) \qquad \text{satisfies} \qquad 
\frac {\partial F}{\partial x} = M.
$$

---

A first order 1D  ODE is *linear* if it can be put in the form
$$
a_1(t) x' + a_0(t) x = b(t) 
$$
for some (possibly constant) functions $a_0$, $a_1$, and $b$. 
<br>

A linear ODE is *homogeneous* if the right hand side $b$ is identically zero, 

A linear ODE is *nonhomogeneous* if it's not homogeneous.
<br>

A first order linear ODE is separable if it is homogeneous. 
<br>

When is a linear ODE exact? 

---

We can regroup the terms to obtain
$$
\underbrace{a_0 x - b}_{M(t, x)} + \underset{\!\!N = a_1}{\phantom{\sum}x'} = 0.
$$
If the ODE is exact, we must have
$$
a_0 = \frac {\partial M}{\partial x} = \frac {\partial N}{\partial t} = a_1'.
$$

We need $\tilde c$ such that 
$$
F(t, x) = \int^x N(t, u) du + \tilde c(t) = a_1'(t) x + \tilde c(t) 
$$
$$
\text{satisfies} \qquad \qquad\frac {\partial F}{\partial t} = M = a_0(t) x - b(t).
$$

---

*Special case:* $a_1 = 1$. 

In this case, $a_0 = 0$, so $\ x' = b$.

This is a very special kind of separable equation, in which $h(x) = 1$. 

The solutions are just the antiderivatives of $b$.
$$
x(t) = \int_{t_0}^t b(u) du + x_0.
$$

<br>
<br>

Are we stuck if $a_1$, $a_0$, and $b$ don't cooperate?
<br>

No!

---

## Integrating factors

If both $a_0$ and $b$ are nonzero, we can construct a new nonhomogeneous linear ODE 
that has the same solutions as $\ x' + a_0 x = b, \ {}$ and is exact.
<br>

Our strategy will be to modify the original ODE by multiplying both sides by 
$$
r(t) = e^{A_0(t)} \qquad \text{for}\qquad \ A_0(t) = \int^t a_0(u) du.
$$
The Chain Rule ${\displaystyle \quad \Longrightarrow \qquad r' = e^{A_0} A_0' = r \, a_0}$
<br>

$$
 \Longrightarrow \qquad \qquad
 (r \, x)' = r \, x' + r' \, x = r \, x' + r \, a_0 x = r (x' + a_0 x). \qquad \qquad\phantom{\int}
$$

---

Hence $x$ is a solution of the original ODE $\qquad \Longleftrightarrow \ {}$ 
$$
(r \, x)' = r \, b\qquad \Longleftrightarrow \qquad r(t) \, x(t) = \int^t r(u) b(u) du .
$$

$r$ is called an *integrating factor* for the ODE.
&nbsp;

Since $r(t) = e^{A_0(t)}$ is strictly positive, we can solve for $x$ by dividing by $r$:

$$
x(t) = \frac {{\displaystyle \int^t r(u) b(u) du} + \text{constant}}{r(t)}.
$$

<br>

***Caution!*** &nbsp;Add the constant, and *then* divide by $r(t)$, not the other way around.

---

That indefinite integral really means "some antiderivative". 

Given initial data $x(t_0) = x_0$, we can  lock in a specific antiderivative and constant 

$$
x(t) = \frac 1 {r(t)} \lp \int_{t_0}^t r(u) b(u) du + r(t_0) x_0 \rp 
$$
satisfies $\ x(t_0) = x_0$.
<br>

The strategy of replacing a system of equations with ***another, nicer system that has the same solutions*** is informally known as "massaging" the system. 

Gaussian elimination is a very efficient massage technique: first massage the system of linear equations into upper triangular form, then solve the triangular system using backsubstitution.

---

### So, where did exactness come in?


We've already derived an implicit solution, but let's rederive the solution using exactness just for practice.
<br>

The rescaled ODE is
$$
\underbrace{r( a_0 x - b)}_{M(t, x)} + \underset{\!\!N(t, x)}{r} x' = 0,
$$
with
$$
\frac {\partial M}{\partial x} = r \, a_0 = r' = \frac {\partial N}{\partial t}.
$$

---

Let's find an antiderivative of $N$ with respect to $x$, since $N$ is simpler than $M$.
$$
\int_0^x N(t, u)du = \int_0^x r(t) du = r(t) x.
$$

We now have
$$
F(t, x) = r(t) x  + \tilde c(t)
$$
for some as yet to be determined function $\tilde c$.
&nbsp;

$$
r( a_0 x - b) = M(t, x) = 
\frac {\partial F}{\partial t} = r'(t) x + \tilde c'(t)
= a_0 r \, x + \tilde c'(t)
$$
simplifies to
$$
\tilde c'(t) = - r \, b.
$$
&nbsp;

---

Given initial data $x(t_0) = x_0$, we can set 
$$
 \tilde c(t) = - \int_{t_0}^t r(u) b(u) du, \qquad \text{so} \qquad \tilde c(t_0) = 0.
$$
<br>

Since $F(t, x(t))$ is constant if $x$ is a solution, we have
$$
r(t_0) x_0 = F(t_0, x_0) = F(t, x(t)) = r(t) x(t) - \int_{t_0}^t r(u) b(u) du.
$$
<br>

Solving for $x$ gives the same IVP that we derived a few slides earlier.


---

### A simple family of examples

$$
x' = a_0(t)(s - x), \qquad \text{i.e.} \qquad
x' + a_0 \, x = s \, a_0
$$
for some constant $s$, so that $\ b = s \, a_0$.
&nbsp;
$r = e^{A_0}$ for some antiderivative $A_0$ of $a_0$, and 
$$
r\, b = e^{A_0} (s \, a_0) = s \Bigl (e^{A_0} \Bigr)' = s \, r'.
$$
Hence the antiderivatives of $\ r \, b\ {}$ all have the form $\ s \, r + c, \ {}$ for $c \in \R$.

Solving for $x$ gives 
$$
x = \frac {s \, r + c} r = s + \frac c r = s + c \, e^{-A_0}, 
$$
i.e. $\ x(t) = s +  c \, e^{-A_0(t)}$.

---

***Subexample***

$$
x' + 2 \, t \, x = t
$$
is a member of that family, with 
$$
a_0(t) = 2 \, t \qquad {\rm and} \qquad  s = {\textstyle \frac 1 2}.
$$  
<br>

If we use $A_0(t) = t^2$ as our antiderivative of $a_0$, we obtain the solutions
$$
x(t) = s + c \, e^{-A_0(t)} = \frac 1 2 + c\,e^{-t^2}.
$$


---

## Application of integrating factors: A "mixing problem"

We'll first solve the linear ODE
$$
x' + \frac {2 \, x}{200 + t} = 9 \, t (1 - t)
$$
and then briefly explain the derivation of this ODE as a model of contamination of a water system. 

We will only consider $0 \leq t \leq 1$.

$$
a_0(t) = \frac 2 {200 + t} \qquad {\rm and} \qquad b(t) = 9 \, t (1 - t).
$$
We can take 
$$A_0(t) = 2 \, \ln(200 + t).$$

---

This choice gives 
$$
r(t) = e^{A_0(t)} =e^{2 \, \ln(200 + t)} = (200 + t)^2.
$$
The product
$$
(r \, b)(t) = (200 + t)^2 (9 \, t (1 - t)) =  -9 \Bigl (t^4 + 399 t^3 + 39600 t^2 - 40000 t \Bigr)
$$
has antiderivatives
$$
p(t) =  c - 9 \Bigl (\frac {t^5} 5 + \frac {399} 4 t^4 + 13200 \, t^3 - 20000 t^2 \Bigr) 
$$
and the solutions of the ODE are the rational functions (ratios of polynomials)
$$
x(t) = \frac {p(t)}{r(t)}.
$$

---

$c = 200^2 x_0\ {}$ satisfies the IVP $\ x(0) = x_0$.
<br>

This example is a modification of [a modeling example from Paul's Online Notes](https://tutorial.math.lamar.edu/classes/de/modeling.aspx).  

$x(t)$ models the amount of some chemical in a overflowing waste pond at time $t$. 

Rate of change of $x$ = rate at which $x$ enters the pond
&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $-$  rate at which $x$ exits the pond
<br>

Rate at which $x$ enters the field: the *product* of 
&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;flow rate of liquid entering the pond *and*
&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; the concentration of the substance in the incoming liquid.  

Analogous for exiting.

---

### Modeling simplifications and choices of constants

We assume that both inflow and pond contents are "well mixed", so that the concentrations are just the ratios of the amounts of the chemical to the volumes of liquid.
<br>

We assume that the inflow rate is 9 gallons/day and the outflow rate is 6 gallons/day.
<br>

The original example uses a trig function to model oscillating inflow concentrations.
<br>

Here we use a polynomial, and restrict the duration of our model to the interval [0, 1]. 
(Using a polynomial for $f$ made finding the antiderivative $m$ easier.)

Downside of using a polynomial&mdash;it's horribly unrealistic for large $t$. 

---

### Resetting the clock

If we want to model several cycles, each lasting one day, we can 'reset the clock' and track the solutions with successive initial conditions:
<br>

Let $x(t; x_0)$ denote the solution at time $t$ with initial value $x(0; x_0) = x_0$. 
<br>

Given a starting value of $x_0$, the amount of the chemical in the pond after one day will be  
$x_1 = x(1; x_0)$.

After two days, the amount will be $x_2 = x(1; x_1)$. 

After $k$ days, the accumulated amount will be $x_k = x(1; x_{k - 1})$.
<br>