### Linear transformations

Matrix-vector multiplication is linear:
$$
A (\xv + \yv) = A \xv + A \yv 
\sands
A (s \, \xv ) = s \, A \xv,
$$
where $\xv$ and $\yv$ are vectors and $s$ is a scalar.
<Spacer/>

Differentiation is linear, too!
$$
\ddt {} (x(t) + y(t)) = \ddt x(t) + \ddt y(t)
\sands
\ddt {} (s\, x(t)) = s \, \ddt x(t),
$$
where $x$ and $y$ are differentiable functions and $s$ is a constant. 
<br>

***Protip:*** Exploit the combination of linearity with the identities
$$c + 0 = c \qquad \qquad \text{and} \qquad \qquad c \times 0 = 0.$$

---

### Linear ODEs

Linear equations are constructed by first rescaling and then summing the unknowns, and then setting that sum equal to something known.

If an ODE is a *linear* equation with respect to the dependent variable and its derivatives (our unknowns), we call it a *linear ODE*.
<Spacer/>

A first order linear ODE with dependent variable $x$ and independent variable $t$ can be put in the form
$$
a_1(t) x'(t) + a_0(t) x(t) = b(t) %\qquad \qquad \qquad {\rm concise\ form:} \quad  a_1 x' + a_0 x = b
$$
for some (possibly constant) given functions $a_0$, $a_1$, and $b$. 

---

***Crucial:*** The linearity or nonlinearity of a DE is determined by the dependent variable, ***not*** the independent variable.
<br>

If the right hand side $b$ is identically zero, the linear ODE is called *homogeneous*. 

If $b(t) \neq 0$ for some value(s) $t$ in the domain of $b$, the linear ODE is *nonhomogeneous*. 
<br>

You may recall homogeneous and nonhomogenous systems of equations from linear algebra.

$$
A \xv = \bv 
$$
is homogeneous if $\bv = \bzero$, and nonhomegeneous if $\bv \neq \bzero$.


---

### Examples (some linear, some nonlinear):

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$

Autonomous and nonlinear: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous, linear, and homogeneous: $x' = e^{3 \, t} \, x$ 

Nonautonomous, linear, and nonhomogeneous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

Nonautonomous and nonlinear: $x' = 2 \, x^2 -  2 \, t$