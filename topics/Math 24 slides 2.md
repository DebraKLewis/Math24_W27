### Autonomous ODEs

An ODE *autonomous* if it does ***not*** depend on the independent variable.

A first order autonomous ODE with dependent variable $x$ can be put in the form 
$$
x' = f(x)
$$
for some known function $f$.

A second order autonomous ODE can be put in the form 
$$
x'' = f(x, x').
$$

An $n$-th order autonomous ODE can be put in the form 
$$
x^{(n)} = f(x, x', x'', \ldots, x^{(n - 1)}).
$$

---

### Nonautonomous ODEs

An ODE is *nonautonomous* if it's not autonomous. 

The rule determining the change in the dependent variable depends on the independent variable.

$$
x' = f(x, t)
$$
for a function $f$ that depends nontrivially on $t$.
<Spacer/>

Later in the course, we'll consider a few special families of nonautonomous ODEs that model important engineering scenarios. 

We'll also see that we can convert any nonautonomous system to an autonomous system with one more dependent variable: add the boring ODE $\ t' = 1\ {}$ to the system.


---

### A few first order 1D examples

Here $x$ is the dependent variable and $t$ is the independent variable

Autonomous: $x' = 7 \, x$. 

Autonomous: $x' = 5 \, x (1 - 2 \, x)$

Nonautonomous: $x' = e^{3 \, t} \, x$ 

Nonautonomous: $x' = 3 \, t^2 \, x + \sqrt{t}$ 

You tell me: $x' = 2 \, x^2 - 2 \, t\qquad{}$ <span style="color:white;">nonautonomous</span>

$\displaystyle {}\qquad \qquad \ x' = e^{3 x}\qquad{}$<span style="color:white;">autonomous</span> 

$\displaystyle {}\qquad \qquad \ x' = {2 \,t^4 \over x^3}\qquad{}$ <span style="color:white;">nonautonomous</span>

---

### Initial value problems

A first order *initial value problem* (IVP) consists of a first order differential equation and 
a specified value of the dependent variable (output) at some specified value of the independent variable (input).

$$
x' = f(x, t) \sands x(t_0) = x_0.
$$
<Spacer/>

**Example**: Exponential growth or decay, with $t_0 = 0$
$$
x' = r \, x \sands x(0) = x_0
$$ 
has the (unique) solution 
$$
x(t) = x_0 \, e^{r \, t}.
$$  

---

### Higher order initial value problems

An $n$-th order *initial value problem* (IVP) consists of an $n$-th order differential equation ***and*** specified values of the dependent variable and its first $n-1$ derivatives at a specified value of the independent variable.

A second order IVP has the form
$$
x'' = f(x, x', t), \qquad 
x(t_0) = x_0, \sands
x'(t_0) = v_0.
$$ 
<Spacer/>

The differential equation component of an IVP is the *evolution equation*.

The given values $x_0, v_0, a_0, \ldots \ {}$ of the dependent variable are the *initial values*. 

The *initial conditions* are the equations 
$$
x(t_0) = x_0, \quad
x'(t_0) = v_0, \quad x''(t_0) = a_0, \ldots
$$

---

#### Example: Newton's law $\ F = m \, a \ {}$ for the motion of a particle

- $\ m > 0 \ {}$ denotes the constant mass of the particle, 

- $\ x \ {}$ denotes the particle's position along a line,

- $\ x' \ {}$ is the velocity of the particle, 

- $\ a := x''\ {}$ is the acceleration of the particle, and

- $\ F = f(x, x'),\ {}$ for some function $f$, denotes the force acting on the particle.
<Spacer/>

Rescaling by $\frac 1 m$ gives
$$
x'' = a = \tfrac 1 m (m \, a) = \tfrac 1 m F = \tfrac 1 mf(x, x').
$$

---

#### Example continued: Newton's law 

We now have a second order ODE 
$$
x'' = \smallfrac 1 m f(x, x').
$$

We can specify the position $x_0$ and velocity $v_0$ at time $t_0 = 0$.
<Spacer />

***Special case:*** Constant force $\ f(x, x') = g$

$$
x(t) = \tfrac g{2 \, m} t^2 + v_0 \, t + x_0
$$
satisfies 
$$
x(0) = x_0, \quad \qquad x'(0) = v_0, \quad \qquad  x''(t) = \tfrac g m.
$$

---

### Example: exponential growth 

***Very important question***: How do the solutions of initial value problems (IVPs) change as we change the initial values, keeping the rest of the IVP unchanged?
<Spacer/>
 
$$
x' = r \, x \sands x(0) = x_0
$$ 
has the unique solution 
$$
x(t) = x_0 \, e^{r \, t}.
$$  
<Spacer/>

A special initial value: $\ \ x_0 = 0 \quad \Longrightarrow \quad x(t) = 0\ {}$ for all $\ r \ {}$ and $\ t$.

If $x_0 \neq 0$, the solution $\, x(t)\, {}$ will change as $\,t\,{}$ changes. <br/>
Can we get an intuitive understanding of the changes?

---

#### Exponential growth: qualitative analysis

If $x$ and $y$ are solutions satisfying 
$\ x(0) = x_0 \neq 0\ {}$ and $\ y(0) = y_0,\ {}$
then
$$
\frac {y(t)}{x(t)} = \frac {y_0 \, e^{r \, t}}{x_0 \, e^{r \, t}} = \frac {y_0}{x_0}.
$$ 

The ratio of two solutions of the exponential growth ODE is constant!
<Spacer/>

$\displaystyle r < 0\qquad \Longrightarrow \qquad 
\lim_{t \to \infty} x(t) = 0\quad{}$ for any value of $x_0$.

$\displaystyle 
r > 0 \qquad \Longrightarrow \qquad
\lim_{t \to \infty} x(t) = \left \{ 
    \begin{array}{ll} - \infty \qquad & x_0 < 0 \\[3pt]
    0 & x_0 = 0 \\[3pt]
    \infty \qquad & x_0 > 0 
    \end{array} \right .
$


---

#### Exponential growth: real world data

A real world example of approximately exponential growth (from the NY Times)

![Covid cases](/Images/covid_cases_exponential.png){.mx-auto width=400}

Could this exponential growth continue indefinitely?

---

### Equilibria

A constant solution of an ODE is called an *equilibrium*. (plural: *equilibria*)
<Spacer/>

Since the rules for autonomous ODEs don't depend on the independent variable, certain special solutions remain special forever. 

The equilibria of the autonomous first order ODE
$$
x' = f(x)
$$
are the zeroes of $f$.
<Spacer/>

*Why?* If $\, f(x_0) = 0$, then the constant function $\ x(t) = x_0$ satisfies
$$
x'(t) = f(x_0) = 0.
$$

---

### Phase lines

A smidge of analysis: 
A continuous function $f$ can only change sign when the input passes through a zero of $f$.  

We will always work with ODEs determined by continuous functions.
<Spacer/>

The *phase line* of a first order autonomous ODE  $\ x' = f(x)$ is an image of the real line, with 
- a dot at each equilibrium (zero of $f$)

- a single arrowhead pointing left on each interval on which $f$ is negative

- a single arrowhead pointing right on each interval on which $f$ is positive

- a gap in the line at any point(s) at which $f$ isn't defined.
 
---

### Example: The logistic equation

$$
x' = f(x) = r \, x \lp 1 - {x \over k} \rp 
$$
for positive constants $r$ and $k$.

The logistic equation models population growth with finite resources.  

$k$ is called the *carrying capacity*. 

The equilibria of the logistic equation (the zeroes of $f$) are $0$ and $k$.  

$f(x) < 0 \quad {}$ if $\ x < 0 \ {}$ or $\ x > k \ {}$.  

$f(x) > 0 \quad {}$ if $\ 0 < x < k$.

![logistic phase line](/Images/logistic_phase_line_cc.png){.mx-auto width= 450}

---

### Constructing the phase line from the graph of $f$ 

The following image combines the graph of $\displaystyle \ f(x)= r \, x \lp 1 - {x \over k} \rp\ {}$ and the phase line of the logistic equation.

![logistic phase line](/Images/logistic_graph_phase_line.png){.mx-auto width= 350}
<Spacer/>

If combining graphs seems useful to you, use it. If it's confusing, avoid it. 

If you're asked to sketch a phase line, ***sketch only the phase line***.

---
routeAlias: qualitative-sketches-logistic-equation
---

#### Qualitative sketches of the solutions of the logistic equation

We can use the phase line to sketch the graphs of representative solutions:
<Spacer/>

![logistic sample trajectories](/Images/sample_trajectories_logistic.png){.mx-auto width=300}
<Spacer/>

As a non-equilibrium solution $x(t)$ approaches an equilibrium $x_*$, it slows down.

---

### How to interpret the phase line

The phase line doesn't fully determine a non-equilibrium solution, but it does tell you the range of the solution and the direction of travel.
<Spacer/>

As a non-equilibrium solution $x(t)$ approaches an equilibrium $x_*$, it slows down.

*Why?* &nbsp;  Since $f$ is continuous,
$$
\lim_{x \to x_*} f(x) = 0.
$$

If $\ \lim_{t \to \infty} x(t) = x_*$, then
$$
\lim_{t \to \infty} x'(t) = \lim_{t \to \infty} f(x(t))
= f(x_*) = 0.
$$ 
In fact, $x(t)$ never quite reaches $x_*$.

---

### Uniqueness of solutions

If $x(t)$ isn't an equilibrium, it never stops or doubles back.
<Spacer/>

*Why not?* &nbsp; Uniqueness of solutions of IVPs! 

The Uniqueness Theorem implies that  the under "reasonable" conditions, the trajectories (parametric plots) of solutions cannot intersect.

In 1D, equilibria form barriers that other trajectories can't cross.  
<Spacer/>

***Example.*** $\ x' = x \lp 1 - x^2 \rp$

![pitchfork phase line](/Images/pitchforkPhaseLine.png){.mx-auto width= 400}


<!--

---

### "Real world" solutions

In many applications, we're only interested in the solutions that are relvant to the scenario we're modeling. 

For example, when modeling the adoption of trends using the logistic equation, solutions with small but positive initial conditions will never exceed the carrying capacity.

A pseudo-example, from xkcd:

![xkcd hipsters graph](/Images/xkcd_hipsters_logistic.png){.mx-auto width=400}
-->

---

### The phase line is your friend

When you're computing exact solutions, the phase line is a great reality check. 
<Spacer/>

Computation of explicit solutions is often a lengthy multi-stage process, and small mistakes can sneak in.  

Small algebraic or arithmetic errors can have big consequences!
<Spacer/>

Determining the phase line is relatively straightforward&mdash;less computation means fewer opportunities for arithmetic/algebraic mistakes.
<Spacer/>

If the solutions you compute don't behave the way the phase line says they should,  
check your work!

---

#### Example: the logistic equation

$$
x' = f(x) = r \, x \lp 1 - {x \over k} \rp  \qquad \qquad \mathsf{and} \qquad \qquad x(0) = x_0
$$
has solution 
$$
x(t) = \frac {x_0 e^{r \, t}}{1 + \frac {x_0} k (e^{r \, t} - 1)}.
$$
<Spacer/>

Try sketching the graph of $x$ for some sample values of $x_0$ *without* using the DE. 

Now try computing $\ \lim_{t \to \infty} x(t)$.
<Spacer/>

Compare your answers to the [qualitative graphs](qualitative-sketches-logistic-equation) we can guesstimate using the phase line.


---

### Stability of equilibria

When using a mathematical model to make predictions, if our measurement of the initial state is slightly off, will our prediction just be slightly off, or possibly horribly wrong?
<Spacer/>

An equilibrium is 
- *stable* if all trajectories starting "close" to the equilibrium stay nearby in the future, 

- *asymptotically stable* if all trajectories starting "close" to the equilibrium asymptotically approach it in the future,
- *semi-stable* if some trajectories approach it, and others move away from it <br/>
(the adjective semi-stabile is only used in 1D), and
- *unstable* otherwise.

---

### Stability and the phase line

For 1D autonomous ODEs, the phase line shows us all we need to know about stablity!

If ***both*** of the arrows to either side of an equilibrium point ***towards*** it, the equilibrium is asympototically ***stable***.

If ***one*** of the arrows points ***away*** from the equilibrium, and the ***other*** arrow points ***towards*** the equilibrium, it's ***semi-stable***.

If ***both*** of the arrows point ***away*** from the equilibrium, it's ***unstable***.
<Spacer/>

***Example:*** What is the stability of each of the equilibria?

![pitchfork phase line](/Images/pitchforkPhaseLine.png){.mx-auto width= 350} 

<!--

---

#### Example (the logistic equation) continued 

Some sample trajectories:

![](/Images/sample_trajectories_logistic.png){.mx-auto width=300}

---

*Side observation:* 

In 1D, stability without asymptotic stability is extremely rare.

It occurs when you have an interval consisting of infinitely many equilibria side by side.
<br>

In higher dimensions, you can have trajectories that circle around an equilibrium for eternity.

In applications, the circling trajectories that remain close to the equilibrium describe an endlessly repeating cycle of small fluctuations, called oscillations.

There are lots of important systems with families of oscillatory trajectories.

-->
