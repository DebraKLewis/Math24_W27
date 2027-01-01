## Nonlinear planar systems

Every  linear systems of ODEs can be assigned to one of a (relatively) small number of pigeonholes, and there is are standard, linear algebra-intensive algorithms associated to each pigeonhole that  can be used to find the solutions of the ODEs.

That's nice.

However, the behavior of most real world systems only kinda, sorta fits into those pigeonholes even for small intervals of the independent variable and dependent variables.

To construct models that qualitatively capture the behavior of a system for longer windows of time and a wide range of states, we need nonlinear models.

Linear systems will serve as building blocks when constructing and analysing nonlinear models.

---

## Equilibria and nullclines

A function $\fv: \R \times \R^n \to \R^n$ determines an ODE
$$\ {\mathbf x}' = {\mathbf f}(t, {\mathbf x}).$$

${\mathbf x}_0$ is an *equilibrium* of that ODE

$\Longleftrightarrow \quad {\mathbf x}(t) = {\mathbf x}_0\ {}$ is a constant solution $\quad  \Longleftrightarrow \quad {\mathbf f}(t, {\mathbf x}_0) = {\mathbf 0}\ {}$ for all $t$.

If the system is autonomous, i.e. $\ {\mathbf f}\ {}$ doesn't depend on $t$, then the set of equilibria equals the preimage 
$${\mathbf f}^{-1}({\mathbf 0}) = \{ {\mathbf x} : {\mathbf f}({\mathbf x}) =  {\mathbf 0}\}.
$$ 

---

***Reminder:***
${\mathbf v} = {\mathbf 0} \ \Longleftrightarrow \ {}$ every component of ${\mathbf v}$ equals 0.

If ${\mathbf f}: {\mathbb R}^2 \to{\mathbb R}^2$ and we identify the vector ${\mathbf x}$ with the coordinate pair $(x, y)$, then  
$$
{\mathbf f}({\mathbf x}) = {\mathbf 0} \qquad \Longleftrightarrow \qquad 
\left . \begin{align}
f_1(x, y) &= 0 \\
f_2(x, y) &= 0
\end{align} \quad \right \}.
$$

---

The $x$-*nullcline* of $\ {\mathbf x}' = {\mathbf f}({\mathbf x})\ {}$ is the set 
$$
f_1^{-1}(0) = \{ {\mathbf x} \in {\mathbb R}^2 : f_1({\mathbf x}) = 0 \}.
$$

The $y$-*nullcline* of $\ {\mathbf x}' = {\mathbf f}({\mathbf x})\ {}$ is the set 
$$
f_2^{-1}(0) = \{ {\mathbf x} \in {\mathbb R}^2 : f_2({\mathbf x}) = 0 \}.
$$
<br/>

If ${\mathbf x}(t) = (x(t), y(t))$ satisfies $\ {\mathbf x}' = {\mathbf f}({\mathbf x}),\ {}$ then
$$
x'(t) = 0 \qquad \Longleftrightarrow \qquad f_1({\mathbf x}(t)) = 0 
\qquad \Longleftrightarrow \qquad {\mathbf x}(t) \in \mbox{$x$-{\rm nullcline}}
$$
$\Longrightarrow \quad {}$ trajectories move vertically as they cross an $x$-nullcline. 

$$
y'(t) = 0 \qquad \Longleftrightarrow \qquad f_2({\mathbf x}(t)) = 0 
\qquad \Longleftrightarrow \qquad {\mathbf x}(t) \in \mbox{$y$-{\rm nullcline}}
$$
$\Longrightarrow \quad {}$ trajectories move horizontally as they cross a $y$-nullcline. 
&nbsp;
$\Longrightarrow \quad {}$ The equilibria are the intersections of the $x$-nullclines and $y$-nullclines.

---

## Review: 1D population models

To gain some insight into nonlinear interactions between dependent variables, let's start by revisiting some nonlinear autonomous systems with a single dependent variable.

Our simplest population model is linear: $x' = r \, x$ for some constant $r$.  

In this model, the rate at which the population increases or decreases is always proportional to the current population size.  
If $r < 0$, the population dies out.  
If $r > 0$, any initially nonero population grows arbitrarily large.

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

We modeled this Allee effect using another multiplicative factor:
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

Let's consider two species $x$ and $y$ that compete for resources.  
Assume that each population obeys a logistic model in the absence of the other species:

- if $\ y = 0$, then ${\displaystyle \ 
\frac {x'}{x} = r_1 \left ( 1 - \frac x {k_1} \right)}
$
- if $\ x = 0$, then  ${\displaystyle \ 
\frac {y'}{y} = r_2 \left ( 1 - \frac y {k_2} \right)}
$

for some constants $r_1, r_2, k_1, k_2$. 

We consider only non-negative values of $x$ and $y$.

---

If both species are present, each will have a negative effect on the growth of the other.  

Modify the *per capita* rates of change to include the effects of resource use by both species:
$$
\frac {x'}{x} = r_1 \left ( 1 - \frac x {k_1} - \frac y {m_2} \right)
$$
and
$$
\frac {y'}{y} = r_2 \left ( 1 - \frac x {m_1} - \frac y {k_2} \right)
$$
for some constants $r_1, r_2, k_1, k_2, m_1, m_2$.

The standard form of the system (not *per capita*) is nonlinear.
&nbsp;
What are the nullclines and equilibria for this system?

---

$$
\begin{align}
f_1(x, y) &= r_1 x \left (\textstyle{ 1 - \frac x {k_1} - \frac y {m_2} }\right)\\
f_2(x, y) &= r_2 y \left (\textstyle{ 1 - \frac x {m_1} - \frac y {k_2} }\right).
\end{align}
$$

$$
\begin{align}
\text{$x$-nullcline} = f_1^{-1}(0) &= \{ (0 , y) : y \in {\mathbb R} \} \cup \left \{ y = m_2 \left ( \textstyle{1 - \frac x {k_1}}\right) : x \in {\mathbb R} \right \}\\
\text{$y$-nullcline} = f_2^{-1}(0) &= \{ (x, 0) : x \in {\mathbb R} \} \cup \left \{ y = k_2 \left (\textstyle{ 1 - \frac x {m_1}} \right) : x \in {\mathbb R} \right \}.\phantom{\int_\int}
\end{align}
$$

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

---

If $k_1 k_2 \neq m_1 m_2$, we can solve this nonhomogeneous linear system for $x$ and $y$.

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

![h:200](Images/blank.png) ![h:350](Images/moose-deer-ncs.png)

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
<br/>
<br/>
<br/>

*Side comment:* This system is an example of a Lotka-Volterra model. 
(More about this family of two-species population models later.)


---

Non-equilibrium trajectories move vertically as they cross <span style="color:#2e86c1;">$D$-nullclines</span>,  
since $D'(t) = 0\ {}$ if $\ (D(t), M(t))\in D$-nullcline.

Non-equilibrium trajectories move horizontally as they cross <span style="color:red;">$M$-nullclines</span>,  
since $\ M'(t) = 0\ {}$ if $\ (D(t), M(t))\in M$-nullcline.


![h:100](Images/blank.png) ![h:425](Images/moose-deer-nc-dirs.png)

---

![h:100](Images/blank.png)![h:450](Images/moose-deer-test-pts.png)

![h:100](Images/blank.png)![h:100](Images/testPts12Values.png)
![h:100](Images/blank.png)![h:85](Images/testPts34Values.png)

---

![h:200](Images/blank.png)![h:400](Images/moose-deer-regions.png) 
![h:150](Images/blank.png)![h:150](Images/blank.png)![h:150 ](Images/moose-deerRegionDesc.png)


---

Sketch some representative trajectories, crossing the nullclines in the correct directions:

![h:150](Images/blank.png)![h:375](Images/moose-deer-pp.png)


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
<br/>

The signs of the constants are determined by the fundamental nature of the relationships between the two species:  

- deer and moose are both herbivores
- in a predator-prey system, what signs make sense?

---

If there aren't any predators, how should the prey population behave?  

If there aren't aren't prey, what will happen to the predator population?

How should the presence of predators influence the per capita rate of change of the prey species?

How should the presence of prey influence the per capita rate of change of the predator species?
<br/>
<br/>
<br/>

---

## Checking your Learning Objectives status

Go to the [Learning Mastery](Images/https://community.canvaslms.com/t5/Student-Guide/How-do-I-view-my-Learning-Mastery-scores-in-the-Grades-page/ta-p/477) tab on the Grades page:

![](Images/learningObjectivesStudents.png)

---
