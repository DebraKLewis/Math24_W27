## Linear first order ODEs

Linear equations are constructed by first rescaling and then summing the unknowns, 
and then setting that sum equal to something known.

If an ODE is a *linear* equation with respect to the dependent variable and its derivatives (our unknowns), we call it a *linear ODE*.
&nbsp;

A first order linear ODE can be put in the form
$$
a_1(t) x'(t) + a_0(t) x(t) = b(t) 
$$
for some (possibly constant) functions $a_0$, $a_1$, and $b$. 
&nbsp;
Concise form: $\ a_1 x' + a_0 x = b$.
 
---

If the right hand side $b$ is identically zero, the linear ODE is called *homogeneous*. 

If $b(t) \neq 0$ for some $t$ in the domain of $b$, the linear ODE is *nonhomogeneous*. 
<br>

***Example***: We can regroup the terms in the ODE
$$x' = 7 \, x$$
to obtain
$$
x' - 7 \, x  = 0,
$$
so this is linear first order ODE.

Since $a_1 = 1$, $a_0 = - 7$, and $b = 0$  are all constants, the ODE is autonomous.

Since $b = 0$, the ODE is homogeneous.

---

*Why move the terms involving the dependent variable and its derivatives to the left hand side of the equation?*

Because the techniques for solving linear ODEs are modeled on those for solving linear algebraic equations of the form
$$
A \xv = \bv. 
$$

Recall that matrix-vector multiplication is linear:
$$
A (\xv + \yv) = A \xv + A \yv 
\sands
A (s \, \xv ) = s \, A \xv,
$$
where $\xv$ and $\yv$ are vectors and $s$ is a scalar.

Differentiation is linear, too!
$$
\ddt {} (x(t) + y(t)) = \ddt x(t) + \ddt y(t)
\sands
\ddt {} (s\, x(t)) = s \, \ddt x(t),
$$
where $x$ and $y$ are differentiable functions and $s$ is a constant. 

---

### Examples (some linear, some nonlinear)

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

<br>
<br>
<br>
<br>

***Reminder:*** The linearity or nonlinearity of a DE is determined by the dependent variable, ***not*** the independent variable.


---

## Separable ODEs

A 1D ODE is *separable* if it can be put in the form
$$
x' = f(t, x) = g(t) h(x)
$$
for some functions $g, h: \R \to \R$.
&nbsp;

To "separate" the ODE, we bring all of the terms depending on the independent variable to one side, and all of the terms depending on the dependent variable to the other side. 

We then find *implicit solutions* by finding anti-derivatives for each side and equating them. 
&nbsp;
Explicitly solving for the dependent variable often results in a horrible mess. 
It may be more useful to interpret, rather than solve, the resulting algebraic equation.


---

## The "don't ask why it works, just do it!" approach

Without worrying about whether or not it makes sense, multiply both sides of the ODE
$$
\frac {dx}{dt}  = g(t) h(x)
$$
by $dt$, and divide both side by $h(x)$, to obtain
$$
\frac {dx}{h(x)} = g(t) dt. \phantom{\int_\int}
$$

Now integrate both sides, adding a constant of integration of one of the integrals, e.g.
$$
\int \frac {dx}{h(x)} = \int g(t) dt + c.
$$

If we stop here, we have an implicit solution of the ODE.

---

## Meta-example 1: 1D autonomous ODEs

$$x' = f(x)
$$ 
is separable. We can set $g = 1$ and $h = f$, and choose
$$
G(t) = t
$$
as our preferred anti-derivative of $g$.

If $r$ is an anti-derivative of ${\displaystyle \frac 1 f}$, then 
$$
t = G(t) = r(x) + c 
$$
is an impicit solution for any constant $c$.

The independent variable is expressed as a function of the dependent variable!

---

## Meta-example 2: linear homogeneous ODEs (1D)

We can rearrange
$$
a_1(t) x' + a_0(t) x = 0
$$
to obtain
$$
x' = - \frac {a_0(t)}{a_1(t)} x,
$$
so this ODE is separable, with
$$
g(t) = - \frac {a_0}{a_1}(t) \sands h(x) = x.
$$

Before we do any calculations, note that $x(t) = 0$ for all $t$ is a solution!

---

$x(t) = 0$ is called the *trivial solution* of the linear homogeneous ODE.
<br>

Let 
$$
G(t) := \int_0^t g(u) du,
$$
the antiderivative of $g$ satisfying $G(0) = 0$.

$r(x) = \ln |x|\ {}$ is an antiderivative of ${\displaystyle \frac 1 h}$, so
$$
\ln |x| = G(t) + c
$$
is an implicit solution for any constant $c$. 
&nbsp;
Hold up a second... we know that $\,x = 0\,{}$ is a solution of the ODE, but $\, \ln 0\,{}$ is undefined.

---

When we divided both sides of the equation by $h(x) = x$, we did something that is an algebraic no-no when $x = 0$. 

Our separable ODE process doesn't always find *all* of the solutions!
<br>

Back to our calculations... assuming $x \neq 0$ and exponentiating both sides gives 
$$
|x| = e^{G(t) + c} = e^c e^{G(t)}.
$$

We have an absolute value on the left, an arbitrary strictly positive constant $e^c$ on the right, and we've misplaced our trivial solution.
&nbsp;
Now comes the sneaky bit: We can capture all of the possible solutions by replacing $e^c$ with a new arbitrary constant $C$ that can be positive, negative, or zero.

---

$$
G(0) = \int_0^0 g(u) du = 0
$$
implies that
$$
x(t) = x_0 e^{G(t)}
$$
is a solution of the IVP
$$
a_1(t) x' + a_0(t) x = 0 \sands x(0) = x_0.
$$
<br>

*Verify*: Using the Chain Rule, 
$$
x'(t) = x_0 e^{G(t)} G'(t) = x(t) g(t).
$$
<br>

---

### Application: Per capita growth depending only on time

We often reason in terms of individuals when modeling populations.

A “per capita” (literally “per head”) birth (or death) rate is the rate of birth (or death) for a single animal. 
<br>

For example, the exponential population model assumes that the combined per capita birth and death rates $g$ is constant:
$$
\frac {x'}{x} = g \qquad \Longleftrightarrow \qquad x' = g \, x.
$$ 
<br>

Now consider a combined per capita birth and death rate $g$ that varies seasonally.

---

We've just shown that the evolution equation 
$$
x' = g(t) \, x 
$$
has solutions
$$
x(t) = x_0 e^{G(t)},
$$
where $\ G' = g\  {}$ and $\ G(0) = 0$.
<br>

Special case: $g(t) = s \cos (2 \pi \, t)$, for some positive constant $s$.

$$
x(t) = x_0 e^{G(t)}, 
\qquad \text{where} \qquad
G(t) = \frac s { 2 \pi} \, \sin(2 \pi \, t).
$$
<br>

When is $x(t)$ greater than $x_0$? When is $x(t)$ less than $x_0$? 

---

## A nonlinear, nonautonomous example

$$
x' = f(t, x) = x^2 \sin t
$$
is separable, with factorization 
$$
f(t, x) = g(t) h(x) \qquad {\rm for} \qquad 
g(t) = \sin t \qquad {\rm and} \qquad h(x) = x^2.\phantom{\int_x}
$$
<br>

Before we go any further, note that the zero function, $x(t) = 0$, is a solution of this ODE.
<br>

$G(t) = -\cos t\ {}$ is an anti-derivative of $\ g$.

$r(x) = - x^{-1}\ {}$ is an anti-derivative of $\ \frac 1 {h(x)} = x^{-2}\phantom{\int^\int}$.

---

The implicit solution is
$$
- x^{-1} = r(x) = G(t) + c = c - \cos t.
$$

When $t = 0$, 
$$
- \textstyle{\frac 1 {x(0)}}  = c - \cos 0 = c - 1,
$$
so 
$$
c = 1 - \textstyle{\frac 1 {x(0)}}.
$$

The explicit solution is
$$
x(t) = \frac 1 {\cos t - c} \qquad {\rm if} \qquad  \cos t \neq c.
$$


---

Are any solutions $x(t)$ defined for all $t$? 

That depends on $x_0 = x(0)\phantom{\int_\int}$.

- If $x_0 = 0$, the solution is $x(t) = 0$ for all $t$.

- If $x_0 < 0$, then 
$$
c = 1 - \textstyle{\frac 1 {x(0)}} > 1,
$$
$\qquad {}$ so $\cos t \neq c$ for all $t$, and  $x(t)$ is defined for all $t$.

- If $x_0 > \frac 1 2$, then $c < -1$, so $x(t)$ is defined for all $t$.

- If $0 < x_0 \leq \frac 1 2$, then $1 > c > -1$, so $\arccos c$ is defined, and $x$ is undefined when $t = \arccos c$.

---

### Some ODEs that are NOT separable 

**Not separable ODE #1**: Friday's exponential growth with seasonal harvesting model

$$
x' = r \, x -  h (1 + \cos (2 \, \pi \, t))
$$
We ***added*** seasonal harvesting/hunting to our system. $\phantom{\int_\int}$

**Not separable ODE #2**: linear ***non***homogeneous ODEs (1D)

$$
a_1(t) x' + a_0(t) x = b(t),
$$
with $b$ not identically zero, can be rearranged to obtain
$$
x' = - \frac {a_0(t)}{a_1(t)}x + \frac {b(t)}{a_1(t)},
$$
which doesn't factor into $t$ dependent and $x$-dependent terms.

---

## Is the solution strategy mathematically sound?

When considering the validity of the 'just do it' recipe for implicit solutions of separable equations, there are a few different issues to address:

- Can we really multiply by $dt$?

- When we integrate one side of the equation with respect to the dependent variable, and integrate the other side with respect to the independent variable, why should those integrals be equal?

- Why do we need a constant of integration?

- Why do we only add a constant of integration to one side of the equation?

- What happens if $h(x) = 0$ for some value(s) of $x$?


---

This isn't just nitpickiness&mdash;we've seen that this approach can miss some solutions.

<br>

***Reminder:*** Our dependent variable $x$ is really a function of the independent variable $t$. 
$$
\frac {dx}{dt}(t) = x'(t) = f(t, x(t)) = g(t) h(x(t)).
$$ 

Let's assume for now that $h(x)$ never equals zero. 

Dividing both sides of this equation by $h(x(t))$ gives
$$
\frac 1 {h(x(t))} \frac {dx}{dt}(t) = g(t).
$$ 
&nbsp;
The left hand side is the product of a function of $x(t)$ and the derivative of $x$ with respect to $t$. This should bring the Chain Rule to mind.

---

If $r: \R \to \R$ is an antiderivative of the reciprocal of $h$, then 
$$
 \frac {d\ }{dt}r(x(t)) =  \frac {d r}{dx}(x(t)) \frac {d x}{dt}(t) = \frac 1 {h(x(t))} \frac {dx}{dt}(t).
$$
<br>

If $G: \R \to \R$ is an antiderivative of $g$, then 
$$
 \frac {d\ }{dt} (r(x(t)) - G(t)) =  \frac {d\ }{dt}r(x(t)) -  \frac {dG}{dt}(t) =  \frac 1 {h(x(t))} \frac {dx}{dt}(t) - g(t).
$$
&nbsp;
The right hand side equals zero for all $t$ if and only if the left hand side equals zero for all $t$.
<br>

We want $r \circ x - G$ to be a constant function.

---

Here $r \circ x$ denotes the *composition* of $r$ and $x$, i.e.
$$
(r \circ x)(t) = r(x(t)).
$$

It doesn't matter which constant function $\ r \circ x - G\ {}$ equals! 

That constant is the "constant of integration" appearing in our "just do it" formulation.

***Caution!***

The arbitrary constant must be introduced at this stage
$$
r \circ x - G = c, 
$$
***not*** added to $r^{-1} \circ G$.

If $r$ is invertible, and we can compute $r^{-1}$, we can find the explicit solution
$$
x = r^{-1} \circ (G + c), \qquad {\rm i.e.} \qquad x(t) = r^{-1}(G(t) + c).
$$

---

## Dividing by zero

There's no problem with $\ x' = g(t) h(x) \ {}$ when $\ h(x) = 0,\ {}$ but what about $\displaystyle{\ \int \! \frac {dx}{h(x)}\ {}}$?

### Reminder: Improper integrals.  

If $h(x) = 0$ for some values of $x$, there might (or might not) be functions $r$ such that
$$
r'(x) = \frac 1 {h(x)}
$$
whenever $h(x) \neq 0$, and
$$
\lim_{x \to x_*} h(x) \, r'(x) = 1
$$
whenever $h(x_*) = 0$. If such an $r$ exists, we're in business!


---

### Example: 
Consider 
$$
x' = 2 \, t \,x^p 
$$
for $0 < p < 1$ and $x \geq 0$.
&nbsp;
$G(t) = t^2\ {}$ is an antiderivative of $\ g(t) = 2 \, t$.
$$
r(x) = \frac {x^{1 - p}}{1 - p}
$$ 
satisfies
$$
h(x) r'(x) = x^p \, x^{-p} = 1
$$
for all $x \geq 0$.

---

Our implicit solution is
$$
\frac {x^{1 - p}}{1 - p} = t^2 + c.
$$
Solving for $x$ gives the explicit solution
$$
x(t) = \Bigl ((1 - p) \Bigl (t^2 + c \Bigr )\Bigr )^{\frac 1 {1 - p}} .
$$

If, say, $p = \frac 1 2$, then 
$$
x(t) = \bigl (\textstyle{\frac 1 2} \bigl (t^2 + c \bigr ) \bigr )^2
$$
and the associated IVP has solution
$$
x(t) = \Bigl (\textstyle{\frac {t^2} 2} + \sqrt{x_0} \Bigr )^2.
$$

---

## Comments about the nonuniqueness of the factorization 

$$
f(t, x) = g(t) h(x) \qquad \quad \Longleftrightarrow \qquad \quad f(t, x) = (s \, g(t)) \Bigl (\frac {h(x)} s \Bigr )
$$
for any nonzero constant $s$, so the factorization of $f$ is ***not*** unique. But...

$$
\int \frac {dx}{\Bigl (\frac {h(x)} s \Bigr )} =  \int \frac {s\, dx} {h(x)} = s \int \frac {dx} {h(x)}
$$
and 
$$
\int s \, g(t) dt + c = s \Biggl (\int g(t) dt + \frac c s \Biggr ).
$$
The constant of integration is arbitrary, so the implicit equation for the new factorization is just a nonzero rescaling of the old one, and has the same solutions.
