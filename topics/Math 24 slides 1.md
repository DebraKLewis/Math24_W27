## Differential equations

Differential equations (DEs) are equations in which the unknowns are functions, and the equations depend on those functions, their derivative(s), and their argument(s). 
&nbsp;

Solutions of DEs are functions, including specification of the *domain* (set of permissible inputs) and *codomain* (set of permissible outputs).

The input to the unknown function is called the *independent variable*, the function itself is called the *dependent* or *state variable*.  

An *ordinary differential equation* (ODE) involves only one independent variable. 

A *partial differential equation* (PDE) involves multiple independent variables.

---

### Example 0.

The anti-derivatives of a function $f: \R \to \R$ are the solutions of 
$$y'(x) = f(x).$$
&nbsp;
The Fundamental Theorem of Calculus and properties of definite integrals guarantee that
$$
y(x) = \int_{x_0}^x f(u) du + c
$$
satisfies 
$$
y'(x) = f(x) \sands y(x_0) = c
$$
for any constant $c$.

---

### Example 1. 

Let's look for a function $y$ whose first derivative is proportional to its current value
$$y' = r \, y, \qquad {\rm i.e.} \qquad y'(x) = r \,  y(x),$$
for some constant proportionality factor $r \in \R$.
&nbsp;

For any choice of $c \in \R$, the function $y: \R \to \R$ given by
$$y(x) = c \, e^{r \, x}$$
satisfies
$$
y'(x) = c \lp r e^{r \, x} \rp = r \lp c \, e^{r \, x} \rp = r \, y(x),
$$
and hence is a solution of our ODE.  

---

### Example 2.

$$y' = y^2, \qquad {\rm i.e.} \qquad y'(x) = y(x)^2.$$

For any choice of $c \in \R$, $y: (- \infty, c) \cup (c, \infty)$
$$
y(x) = {1 \over c - x} = (c - x)^{-1}
%\qquad \text{satisfies} \qquad 
$$
satisfies
$$
y'(x) = (c - x)^{-2} = y(x)^2.
$$
The graph of $y$ has a vertical asymptote at $c$. 
<Spacer/>

Our first three examples are all *first order* ODEs, because the highest derivative appearing in the equations are first derivatives.

---

### Make educated guesses about the structure of solutions!

Several of the methods we'll cover in this course use the following strategy:

- make an "informed guess" as to the qualitative structure of a solution,

- build a template based on that guess,
- plug the template into the ODE,
- extract the algebraic equations that must be satisfied if the ODE is satisfied, 
- solve those algebraic equations, and
- plug those solutions into the template to obtain a solution of the ODE.
<Spacer/>

A good template allows us to replace differential equations with algebraic equations!
---

### Reverse engineering calculus 

When solving ODEs, sometimes we can recognize our DE as the result of a first-year calculus-style differentiation, and run that calculation backwards to find our solution.

For example, we evaluate the function $y(x) = y_0 e^{r \, x}$ by

 - multiplying the input $x$ by the constant $r$, *then* 

 - exponentiating, *then* 
 - rescaling by the constant $y_0$.

You learned in calculus how to differentiate compositions, products, and rescalings of functions.

Use that knowledge!

---

#### Reverse engineering continued: properties of the exponential

If you remember that 
- the derivative of any constant function is zero, and

- $\frac {d \ }{dx} {\displaystyle e^x = e^x}$, 

you can use the Product Rule and the Chain Rule to infer that $\, y(x) = y_0 e^{r \, x}\, {}$ satisfies
$$
y'(x) = r \, y(x).
$$
$\Longrightarrow\ \ y$ is a solution of $\ y' = r \, y$. 

If you also remember that ${\displaystyle \ e^0 = 1}$,
you know that
$$
y(0) = y_0.
$$

---

### You can't always get what you want

We can only completely solve a DE, in the sense that we obtain a tidy explicit expression in terms of familiar functions, in special situations. 
<Spacer/>

In many cases, a "closed form" expression for the answer simply doesn't exist. 

Even if it exists, the closed form expression is often so complicated that it's harder to interpret/apply than the DE itself.
<Spacer/>

We can still ***understand*** and ***apply*** a DE, even if we can't ***solve*** it!

---

### "Traditional" and "modern" (dynamical systems) techniques

Very roughly speaking, *traditional* methods involve construction of exact or approximate solutions, using techniques tailored to specific families of equations. 

Traditional approaches are well suited for precise design and tuning in largely well-understood and controlled situations (e.g. engineering applications).
<Spacer/>

*Dynamical systems* techniques emphasize direct analysis and interpretation of the equation(s) themselves, no solutions required! 

Modern methods support prediction of roughly what will (or won't) happen even in novel situations, but aren't great at predicting *when* something will happen.

---

#### "Traditional" and "modern": which to use?!? 

As you gain experience with DEs, you'll learn to recognize when you can probably (mostly) solve an ODE, and when you should probably analyze it without trying to solve it.
<Spacer/>

***Don't do more work than you have to!***

Find the information and/or insight you want as efficiently as possible.
<Spacer/>

***Do all the work you need to do!*** 

Many of the solution techniques we'll study involve several steps and *lots* of algebra. 
A little mistake can lead to a bonkers final answer. 
<Spacer/>

Check that your "solution" actually satisfies the ODE!

---

### Course arc

*This week:* Interweave traditional and dynamical systems approaches, applying them to some simple but ubiquitous families of ODEs.

*The 5 weeks after that:* Apply traditional techniques to solve various special kinds of ODEs either 
- completely, using "reverse engineering" and/or linear algebra,

- up to some integrals that we can't or won't evaluate ("reduction to quadrature"), or 
- up to some algebraic equations that we won't solve (implicit solutions).

We'll briefly cover the relevant linear algebra. 
Understanding the concepts of linearity, vector spaces, and bases will be more important being able to rapidly crunch matrix-vector calculations.

---

#### Course arc continued

In the 7th and 8th weeks, we'll cover new ground, while making ample use of the earlier material. This phase of the course will

- Introduce you to nonlinear systems.

- Solidify your mastery of the earlier material.
- Show you how to "bootstrap" from our collection of special cases to more general ODEs.

In the 9th week, we'll take a quick peek at three traditional methods&mdash;undetermined coefficients, variation of parameters, and power series&mdash;that typically involve more stamina and organization than mathematical insight.

Finally, we consider some applications to epidemiology and economics.

---

### A second order example

$$
x'' = 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) = 4 \, x(t) - \sin t.
$$
<Spacer/>

In this example, $t$ is the independent variable and $x$ is the dependent variable.

This is called a *second order* DE, because the highest derivative appearing in the equation is a second derivative.  

**Claim:** Any function of the form
$$
x(t) = c_1 e^{2 \, t} + c_2 e^{-2 \, t} + \frac {\sin t} 5
$$
for arbitrary constants $c_1, c_2$ is a solution of this DE.

---

*Verify:* 
$$
x'(t) = c_1 (2 \, e^{2 \, t}) + c_2 (- 2 \, e^{-2 \, t}) + \frac {\cos t} 5
$$
and
$$
\eqa{
x''(t) &= c_1 (2 \, (2 \, e^{2 \, t})) + c_2 (-2 \, (-2 \, e^{-2 \, t})) + \left (- \frac {\sin t} 5 \right )\\
&=  4 \, c_1 e^{2 \, t} + 4 \, c_2 e^{-2 \, t} + \left (\frac 4 5 - 1 \right) \sin t \\
&= 4 \left ( c_1 \, e^{2 \, t} + c_2  \, e^{-2 \, t} + \frac {\sin t} 5 \right ) - \sin t \\
&= 4 \, x(t) - \sin t.
}
$$

---

### Another example: "just" a sign change in the previous example

We now change the sign of the coefficient of $x$ in the RHS:

$$
x'' = - 4 \, x - \sin t, \qquad {\rm i.e.} \qquad x''(t) = - 4 \, x(t) - \sin t.
$$
The only difference between this example and the previous one is that we now have *negative* 4, not *positive* 4.
&nbsp;

**Claim:** Any function of the form
$$
x(t) = c_1 \cos 2 t + c_2 \sin 2 t - \frac {\sin t} 3
$$
for arbitrary constants $c_1, c_2$ is a solution of this DE.

---

*Verify:*

$$
x'(t) = c_1 (- 2 \, \sin 2 t) + c_2 (2 \, \cos 2 t) - \frac {\cos t} 3.
$$

$$
\eqa{
x''(t) &= c_1 (- 2 \, (2 \, \cos 2 t)) + c_2 (2 \, (-2 \, \sin 2 t)) - \left (- \frac {\sin t} 3 \right )\\
&= - 4 c_1 \cos 2 t - 4 c_2 \sin 2 t - \left (1 - \frac 4 3 \right ) \sin t \\
&= - 4 \left ( c_1 \cos 2 t + c_2 \sin 2 t - \frac {\sin t} 3 \right ) - \sin t \\
&= - 4 \, x(t) - \sin t.
}
$$

---

### Foreshadowing: Euler's formula and the role of roots

Euler's formula for the exponential of a complex number is
$$
e^{a + b \, i} = e^a (\cos b + i \sin b).
$$
<Spacer/>

We see exponentials in the first example because a relevant quadratic polynomial has real roots $\pm 2$.

We see trigonometric functions in the second example because the corresponding quadratic polynomial has imaginary roots $\pm 2 i$, and 
$$
e^{\pm 2 \, i \, t} = \cos (2 \, t) \pm i \sin (2 \, t).
$$ 
<Spacer/>

We'll go into this later in the course!
