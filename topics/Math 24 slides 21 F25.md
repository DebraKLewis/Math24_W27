## Nonlinear planar systems

Every  linear systems of ODEs can be assigned to one of a (relatively) small number of pigeonholes, and there is are standard, linear algebra-intensive algorithms associated to each pigeonhole that  can be used to find the solutions of the ODEs.

That's nice.

However, the behavior of most real world systems only kinda, sorta fits into those pigeonholes even for small intervals of the independent variable and dependent variables.

To construct models that qualitatively capture the behavior of a system for longer windows of time and a wide range of states, we need nonlinear models.

Linear systems will serve as building blocks when constructing and analysing nonlinear models.

---

## Equilibria and nullclines

A function $\fv: \R \times \R^n \to \R^n$ determines an ODE
$$\ \xv' = \fv(t, \xv).$$
<br>

$\xv_0$ is an *equilibrium* of that ODE

$\Longleftrightarrow \quad \xv(t) = \xv_0\ {}$ is a constant solution 
$\Longleftrightarrow \quad \fv(t, \xv_0) = {\mathbf 0}\ {}$ for all $t$.
<br>

If the system is autonomous, i.e. $\ \fv\ {}$ doesn't depend on $t$, then the set of equilibria equals the preimage 
$$\fv^{-1}({\mathbf 0}) = \{ \xv : \fv(\xv) =  {\mathbf 0}\}.
$$ 

---

***Reminder:***
$\vv = {\mathbf 0} \ \Longleftrightarrow \ {}$ every component of $\vv$ equals 0.

If $\fv: \R^2 \to\R^2$ and we identify the vector $\xv$ with the coordinate pair $(x, y)$, then  
$$
\fv(\xv) = {\mathbf 0} \qquad \Longleftrightarrow \qquad 
\left . \begin{align}
f_1(x, y) &= 0 \\
f_2(x, y) &= 0
\end{align} \quad \right \}.
$$
<br>

The $x$-*nullcline* of $\ \xv' = \fv(\xv)\ {}$ is the set 
$$
f_1^{-1}(0) = \{ \xv \in \R^2 : f_1(\xv) = 0 \}.
$$
<br>

The $y$-*nullcline* of $\ \xv' = \fv(\xv)\ {}$ is the set 
$$
f_2^{-1}(0) = \{ \xv \in \R^2 : f_2(\xv) = 0 \}.
$$

---

If $\xv(t) = (x(t), y(t))$ satisfies $\ \xv' = \fv(\xv),\ {}$ then
$$
x'(t) = 0 \qquad \Longleftrightarrow \qquad f_1(\xv(t)) = 0 
\qquad \Longleftrightarrow \qquad \xv(t) \in \mbox{$x$-{\rm nullcline}}
$$
$\Longrightarrow \quad {}$ trajectories move vertically as they cross an $x$-nullcline. 
<br>

$$
y'(t) = 0 \qquad \Longleftrightarrow \qquad f_2(\xv(t)) = 0 
\qquad \Longleftrightarrow \qquad \xv(t) \in \mbox{$y$-{\rm nullcline}}
$$
$\Longrightarrow \quad {}$ trajectories move horizontally as they cross a $y$-nullcline. 
&nbsp;

Useful implications:

- The equilibria are the intersections of the $x$-nullclines and $y$-nullclines.

- If $\fv$ is continuous, the signs of $x'$ and $y'$ can't change within the regions carved out by the nullclines. 

---

## Population models. 1D recap

Our simplest population model is linear: $x' = r \, x$ for some constant $r$.  

In this model, the rate at which the population increases or decreases is always proportional to the current population size.  
If $r < 0$, the population dies out.  
If $r > 0$, any initially nonero population grows arbitrarily large.
<br/>

In reality, if the population gets sufficiently large, competition for resources will curb the growth of the population:
The logistic model includes a nonconstant factor involving the carrying capacity: 
$$
x' = r \, x \left ( 1 - \frac x k \right).
$$

---

The logistic equation is nonlinear!  
There are two equilibria: 0 (unstable) and $k$ (stable).
<br/>
<br/>

For some species (e.g. rodents), a initially tiny population may thrive and grow, but 
many species die out if the initial population is below a viablity threshold $a$. 

We can model this *Allee effect* using another multiplicative factor:
$$
x' = r \, x \left (\frac x a - 1\right)\left ( 1 - \frac x k \right).
$$
This 1D ODE has three equilibria: 0 (stable), $a$ (unstable), and $k$ (stable). 
<br/>

---

### Per capita representation of population models

All three of our population models have 0 as an equilibrium.  
None of these models make biological sense for negative values.

If we restrict our attention to $x > 0$, we can express our models in the form
$$
\frac {x'}{x} = {\it per\ capita}{\rm \ rate\ of\ change}.
$$
<br/>

Exponential growth/decay: ${\displaystyle \ \frac {x'}{x} = r}$ 

Logistic: ${\displaystyle \ 
\frac {x'}{x} = r \left ( 1 - \frac x k \right)}
$ 

Logistic with Allee effect: ${\displaystyle \ 
\frac {x'}{x} = r \left (\frac x a - 1\right)\left ( 1 - \frac x k \right)}
$ 

---

## Multi-species population models

Now consider two species that occupy the same territory and eat the same food.  
If the available resources are finite, the two populations will compete for those resources.

Competition doesn't mean literal fighting.  
It simply means that what is used by one population isn't available for the other population. 

Assume that each population obeys a logistic model in the absence of the other species:

- $y = 0 \qquad \Longrightarrow \qquad {\displaystyle \ 
\frac {x'}{x} = r_1 \left ( 1 - \frac x {k_1} \right)}
$
- $x = 0 \qquad \Longrightarrow \qquad {\displaystyle \ 
\frac {y'}{y} = r_2 \left ( 1 - \frac y {k_2} \right)}
$

for some constants $r_1, r_2, k_1, k_2$. 

---

We consider only non-negative values of $x$ and $y$.

If both species are present, each will have a negative effect on the growth of the other.  

Modify the *per capita* rates of change to include the effects of resource use by both species, introducing new constants $m_1$ and $m_2$:
$$
\frac {x'}{x} = r_1 \left ( 1 - \frac x {k_1} - \frac y {m_2} \right)
$$
and
$$
\frac {y'}{y} = r_2 \left ( 1 - \frac x {m_1} - \frac y {k_2} \right ).
$$

<br>

The standard form of the system (not *per capita*) is nonlinear.

---

$$
\fv(x, y) = \matx{r_1 x \left ( 1 - \frac x {k_1} - \frac y {m_2} \right) \\ r_2 y \left ( 1 - \frac x {m_1} - \frac y {k_2} \right )}.
$$

What are the nullclines of this system?

$$
\begin{align}
f_1(x, y) &= r_1 x \left (\textstyle{ 1 - \frac x {k_1} - \frac y {m_2} }\right)\\
f_2(x, y) &= r_2 y \left (\textstyle{ 1 - \frac x {m_1} - \frac y {k_2} }\right).
\end{align}
$$

$$
\begin{align}
\text{$x$-nullcline} = f_1^{-1}(0) &= \{ (0 , y) : y \in \R \} \cup \left \{ y = m_2 \left ( \textstyle{1 - \frac x {k_1}}\right) : x \in \R \right \}\\
\text{$y$-nullcline} = f_2^{-1}(0) &= \{ (x, 0) : x \in \R \} \cup \left \{ y = k_2 \left (\textstyle{ 1 - \frac x {m_1}} \right) : x \in \R \right \}.\phantom{\int_\int}
\end{align}
$$

---

What are the equilibria?

- Trivial equilibrium: $(0, 0)$
- $x$ at carrying capacity, no $y$: $(k_1, 0)$
- $y$ at carrying capacity, no $x$: $(0, k_2)$
- $x \neq 0 \neq y$, and...

$$
\left . \begin{align}
\textstyle{1 - \frac x {k_1} - \frac y {m_2}} &= 0 \\
\textstyle{1 - \frac x {m_1} - \frac y {k_2}} &= 0 
\end{align} \quad \right \} 
\qquad \Longleftrightarrow \qquad
\left [ \begin{matrix}
\frac 1 {k_1} & \frac 1 {m_2} \\
\frac 1 {m_1} & \frac 1 {k_2} \\
\end{matrix} \right ]
\left [ \begin{matrix}
x \\ y
\end{matrix} \right ]
= \left [ \begin{matrix}
1 \\ 1
\end{matrix} \right ].
$$
<br>

If $k_1 k_2 \neq m_1 m_2$, we can solve this nonhomogeneous linear system for $x$ and $y$.

$\frac 1 {k_1 k_2 - m_1 m_2} \lp ?, ?? \rp \ {}$ is the fourth equilibrium.

---

### Example

*Modeling Life* gives an example of competition between deer and moose that uses the numerical values 
- $r_1 = k_1 = 3\ {}$ and $\ m_2 =\frac 3 2$
- $r_2 = k_2 = m_1 = 2,\ {}$

where the constants should be interpreted as number of animals per unit area (e.g. acre).  

This gives the nonlinear planar system of ODEs

$$
\begin{align}
D' &= 3 D \left ( 1 - \frac D 3 - \frac {2 \, M} 3 \right) = D (3 - D - 2 \, M) \phantom{\int_\int} \\
M' &= 2 M \left ( 1 - \frac D 2 - \frac M 2 \right) = M \left (2 - D - M \right )
\end{align}
$$

---

$f_1(D, M) = 0 \quad \Longleftrightarrow \quad D = 0\ {}$ or $\ 3 - D - 2 \, M = 0$.

$$
\textcolor{Cerulean}{D{\rm-nullcline} = f_1^{-1}(0) = \{(0, M): M \geq 0 \} \cup \left \{ \left (D, {\textstyle \frac{3 - D} 2 }\right) : D \geq 0 \right \}}.\phantom{\int_\int}
$$

$f_2(D, M) = 0 \quad \Longleftrightarrow \quad M = 0\ {}$ or $\ 2 - D - M = 0$.

$$
\textcolor{red}{M{\rm-nullcline} = f_2^{-1}(0) = \{(D, 0): D \geq 0 \} \cup \{ (D, 2 - D) : D \geq 0 \}}.
$$

![h:200](Images/blank.png) ![h:300](Images/moose-deer-ncs.png)

---

The <span style="color:#2e86c1;">D-nullclines</span> and the <span style="color:red;">M-nullclines</span> intersect at (0, 0), (3, 0),  (0, 2), and (1, 1).

The four equilibria for this system are
- No deer or moose
- Three deer per unit area, no moose
- Two moose per unit area, no deer 
- One deer and one moose per unit area

<br/>
What do non-equilibrium trajectories look like?
<br/>

We can use the nullclines to determine the qualitative behavior of trajectories.
<br>
<br>
<br>
<br>
<br>
<br>
<br>


---

Non-equilibrium trajectories move vertically as they cross <span style="color:#2e86c1;">$D$-nullclines</span>,  
since $D'(t) = 0\ {}$ if $\ (D(t), M(t))\in D$-nullcline.

Non-equilibrium trajectories move horizontally as they cross <span style="color:red;">$M$-nullclines</span>,  
since $\ M'(t) = 0\ {}$ if $\ (D(t), M(t))\in M$-nullcline.


![h:100](Images/blank.png) ![h:375](Images/moose-deer-nc-dirs.png)

---

![h:100](Images/blank.png)![h:350](Images/moose-deer-test-pts.png)

![h:50](Images/blank.png)![h:95](Images/testPts12Values.png)
![h:50](Images/blank.png)![h:85](Images/testPts34Values.png)

---

![h:200](Images/blank.png)![h:400](Images/moose-deer-regions.png) 
![h:150](Images/blank.png)![h:150](Images/blank.png)![h:150 ](Images/moose-deerRegionDesc.png)


---

Sketch some representative trajectories, crossing the nullclines in the correct directions:

![h:150](Images/blank.png)![h:350](Images/moose-deer-pp.png)


The two trajectories that approach the equilibrium (1, 1) split the quadrant into two regions:

- trajectories starting above those trajectories tend towards (0, 2)
- trajectories starting below those trajectories tend towards (3, 0)

---

### Lotka-Volterra models

*Lotka-Volterra* models are two-species population models with nonhomogeneous linear *per capita* rates of change:
$$
\begin{align}
\frac {x'}{x} &= a \, x + b \, y + c \\
\frac {y'}{y} &= d \, x + e \, y + f
\end{align}
$$
for some constants $a, b, c, d, e, f$.

The signs of the constants are determined by the fundamental nature of the relationships between the two species:  

- deer and moose are both herbivores
- in a predator-prey system, which signs make sense for the coefficients?

---

If there aren't any predators, how should the prey population behave?  
<br>

If there aren't aren't prey, what will happen to the predator population?

<br>

How should the presence of predators influence the per capita rate of change of the prey species?
<br>

How should the presence of prey influence the per capita rate of change of the predator species?
<br/>
<br/>
<br/>

