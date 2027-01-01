## A Lotka-Volterra predator-prey example: hawks and doves

In our scenario, the hawks don't have enough to eat if there aren't enough doves around.

The doves have ample food available, so their population would grow arbitrarily large in the absence of hawks.

Per capita formulation:
$$
\begin{align}
\frac {h'} h &= − 0.1 + 0.01 \, d  \\
\frac {d'} d &= 0.2 - 0.05 \, h .
\end{align}
$$

$0.01$ is the typical nutritional benefit to a hawk of an encounter with a dove.

$-0.05$ specifies a 1 in 20 chance of a dove dying in an encounter with a hawk. 

---

Standard formulation: 
$$
\begin{align}
h' &= h ( − 0.1 + 0.01 \, d) \\
d' &= d (0.2 - 0.05 \, h) 
\end{align}
$$
<br>

$h$-nullcline: $h' = 0 \quad \Longleftrightarrow \quad h = 0\ {}$ or $\ d = 10.\ {}$

$$
h-\text{nullcline} = \{ (0, d) : d \geq 0 \} \cup \{ (h, 10) : h \geq 0 \}.
$$
<br>

$d$-nullcline: $d' = 0 \quad \Longleftrightarrow \quad d = 0\ {}$ or $\ h = 4.\ {}$

$$
d-\text{nullcline} = \{ (h, 0) : h \geq 0 \} \cup \{ (4, d) : d \geq 0 \}.
$$
<br>
Equilibria: (0, 0) and (4, 10).

---

A very messy (too many arrowheads!) version of the phase portrait is

![](/Images/hawkDovePP.png){.mx-auto width=450}

---

***Generalize the previous example***

Let's analyse a family of predator-prey models that contains our example, so that we can see how the parameters are propagated through the analysis.
<br>

$$
\begin{align}
x' &= f_1(x, y) = x ( − \alpha + \beta \, y) \\[4pt]
y' &= f_2(x, y) = y (\gamma - \delta \, x) ,
\end{align}
$$
where $\alpha, \beta, \gamma, \delta\ {}$ are positive constants.
<br>

$x$-nullcline: $x = 0\ {}$ or $\ y = \tfrac \alpha \beta.\qquad y$-nullcline: $y = 0\ {}$ or $\ x = \tfrac \gamma \delta.\ {}$
<br>

Equilibria: $(0, 0)$ and $\lp  \tfrac \gamma \delta, \tfrac \alpha \beta \rp$.
<br>

---

$$
D \fv(x, y)={\begin{bmatrix}-\alpha + \beta \, y  & \beta \, x &  \\ -\delta \, y &  \gamma - \delta \, x\end{bmatrix}}.
$$

***Trivial equilibrium:***

$$
D \fv (0,0)={\begin{bmatrix}-\alpha &0\\0&\gamma \end{bmatrix}}.
$$

Since $\alpha$ and $\gamma$ are positive, $(0, 0)$ is a saddle, with collapse along the $x$-axis and growth along the $y$-axis. 
<br>

***Nontrivial equilibrium:***

$$
D \fv\lp{\tfrac {\gamma }{\delta }},{\tfrac {\alpha }{\beta }}\rp={\begin{bmatrix}0&{\tfrac {\beta \gamma }{\delta }}\\{-\tfrac {\alpha \delta }{\beta }}&0\end{bmatrix}}.
$$

---

$D \fv\lp{\frac {\gamma }{\delta }},{\frac {\alpha }{\beta }}\rp\ {}$ has eigenvalues $\pm i{\sqrt {\alpha \, \gamma }}$, so the nontrivial equilibrium is a center.
<br>

We can show that *all* trajectories for which both predator and prey populations are nonzero follow closed loops encircling the nontrivial equilibrium.

The composition of the function
$$
H(x,y):=\delta \, x - \gamma \ln x + \beta \, y -\alpha \ln y
$$
with a solution $(x, y): \R \to \R^2$ satisfies
$$
\begin{align}
\tfrac {d \ }{dt} H(x(t), y(t))
&= \tfrac {\partial H}{\partial x}(x, y) x' + \tfrac {\partial H}{\partial y}(x, y) y' \\
&= \lp \delta - \tfrac \gamma x \rp \lp x ( − \alpha + \beta \, y) \rp + \lp \beta - \tfrac \alpha y \rp \lp y (\gamma - \delta \, x) \rp \\
&= \lp \delta \, x - \gamma \rp  ( − \alpha + \beta \, y)  + \lp \beta \, y - \alpha \rp (\gamma - \delta \, x) \\
&= 0.
\end{align}
$$

---

Trajectories of this predator-prey model (with nontrivial populations of both species) are 'trapped' on level curves of $H$.

Those level curves are concentric closed loops surrounding the nontrivial equilibrium:
<br>

![](/Images/predator_prey_level_curves.png){.mx-auto width=375}

---

## SIR epidemiology model

The SIR model is a "three compartment model" of an epidemic, with some simple rules for disease spread and recovery.

The three compartments are
- ***Susceptible***: people who haven't yet had the disease
- ***Infected:*** people who currently have the disease and can spread it to others
- ***Recovered (removed)***: people who can neither catch nor spread the disease.

If $N$ is the total population size, then
$$
S + I + R = N.
$$


---

### Simplifying assumptions

- No one is born, or moves into or out of the area, so $N$ is constant.

- Members of the population randomly encounter each other. 
Location within the area is irrelevant.    

- The susceptibles can't tell who's infected, and are as likely to interact with them as with anyone else. 
The likelihood that a susceptible individual will encounter an infected one and catch the disease from them is proportional to the fraction of the population that is infected.

- The per capita rate $k$ at which infected individuals become noninfective, because they either recover or die, is constant. 

- The infection is the only cause of death.

---

### The equations

If $c$ is the likelihood of an encounter that results in infection, then 
$$
\begin{align}
\frac {S'} S &= - c \, \frac I N \\
R' &= k \, I.
\end{align}
$$
What about $I$? 

We've assumed that $S + I + R = N$ is constant, so $\ I = N - S - R\ {}$ and
$$
I' = - S' - R' = c \, \frac {S\, I} N - k \, I.
$$
In *per capita* form
$$
\frac {I'}I =c \, \frac {S} N - k.
$$


---

### The rescaled equations

Set $s = \frac S N$, $\iota  =\frac I N$, and $r = \frac R N$.

$s + \iota + r = 1\ {}$ and 
$$
\begin{align}
\frac {s'} s &= \frac {S'} S = - c \, \frac I N = - c \, \iota \\
\frac {\iota'} \iota &=\frac {I'} I = c \, \frac {S} N - k = c \, s - k \\
r' &= \frac {R'} N =  \frac {k \, I} N = k \, \iota.
\end{align}
$$
<br>

The system is in equilibrium $\ \Longleftrightarrow \ \iota = 0$. 

---

Now consider the siutation when $\iota \neq 0$. (Some people are infected.)

We only need to solve the ODEs for two of the variables, since the remaining one can be determined from the equality $\ s + \iota + r = 1.\ {}$ 

Let's work with the equations for $s$ and $r$:
$$
\begin{align}
s' &=  - c \, s \, \iota = - c \, s (1 - s - r) \\[4pt]
r' &=  k \, \iota = k (1 - s - r).
\end{align}
$$

To sketch trajectories in the phase plane, we can regard one of these dependent variables as a function of the other. 

If we treat $s$ as a function of $r$, then
$$
\frac {d(s \circ r)}{dt}(t) = \frac {ds}{dr}(r(t)) r'(t).
$$

---

$$
\frac {ds}{dr} = \frac {(s \circ r)'}{r'}
= \frac {- c \, s \, (1 - s - r)}{k \, (1 - s - r)} = -\frac {c}{k} s,
$$
with solutions
$$
s(r) = s_* e^{-\frac {c}{k} r}
$$
for some constant $s_* \in [0, 1)$. 

Given initial data $(r_0, s_0)$, we can find the compatible value of $s_*$:
$$
s_0 = s(r_0) = s_*e^{-\frac {c}{k} r_0}
\qquad \Longleftrightarrow \qquad s_* = s_0 e^{\frac {c}{k} r_0}.
$$
Set
$$
s(r; r_0, s_0) =s_0 e^{\frac {c}{k} r_0}e^{-\frac {c}{k} r} 
=s_0 e^{\frac {c}{k} (r_0 - r)}.
$$

As the number of recovered individuals increases, the number of susceptible individuals decays exponentially with respect to the recovered/removed portion.

---

### Bring time back into the picture

We can use the expression for $s$ as a function of $r$ to construct a 1D IVP for $r$.

$$
r' =  k \, \iota = k (1 - s(r) - r)
$$
is a separable nonlinear 1D ODE.

$$
\int \frac {dr}{1 - s(r) - r} = k \, t + C.
$$

The functions
$$
R(r; r_0, s_0) = \frac 1{1 - s_0 e^{\frac {c}{k} (r_0 - r)} - r}
$$
don't have closed form anti-derivatives, but solutions can be numerically approximated.



---

![](/Images/SIRComponentSols.png){.mx-auto width=445}

In this simulation, the population asymptotically approaches an equilibrium.

Roughly half the people haven't caught the disease; the other half have recovered. 

---

## SIR with temporary immunity

As we know all too well, immunity to some diseases is temporary.

We can add the effects of lost immunity to our model by assuming that individuals who have recovered become susceptible again at a known (constant) rate $b$.
<br>

The $S$ and $R$ rate of change equations now are
$$
\begin{align}
S' &= - c \, \frac {S \, I} N + b \, R \\[4pt]
R' &= k \, I - b \, R.
\end{align}
$$

The $I$ rate of change equation is the same as before, since the rate of change of the combined $S$ and $R$ compartments is still the previous one.

---

In the rescaled variables:
$$
\begin{align}
s' &= - c \, s \, \iota + b \, r \\[3pt]
\iota' &= \iota (c \, s - k) \\[3pt]
r' &= k \, \iota - b \, r.
\end{align}
$$
<br>

What are the equilibria, if any, of this system? 

What category (source, sink, etc.) do they belong to (if they exist)?

---

## An SIR variant: the zombie apocalypse

$$
\begin{align}
H' &= - c \, H \, Z \\
Z' &= (c - a) H \, Z + b \, D \\
D' &= a \, H \, Z - b \, D .
\end{align}
$$

Here 
- H: normal live humans (susceptibles)
- Z: zombies (infectives) 
- D: currently dead (recovered/removed). 

Encounters between zombies and live humans can result in the human becoming a zombie or the zombie becoming dead.

The dead sometimes spontaneously turn into zombies.
