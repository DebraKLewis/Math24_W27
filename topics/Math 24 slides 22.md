## Equilibria and nullclines

An *equilibrium* of a system ${\mathbf x}' = {\mathbf f}(t, {\mathbf x})$ of ODEs is a constant solution $\ {\mathbf x}(t) \equiv {\mathbf x}_0$.

${\mathbf x}(t) \equiv {\mathbf x}_0$ is an equilibrium $\ \Longleftrightarrow \ {\mathbf f}(t, {\mathbf x}_0) = {\mathbf 0}\ {}$ for all $t$. 

We'll focus on autonomous ODEs $\ {\mathbf x}' = {\mathbf f}({\mathbf x}), \ {}$ for which finding the set of equilibria is equivalent to finding the preimage ${\mathbf f}^{-1}({\mathbf 0})$ of ${\mathbf 0}$. 

***Simple but useful observation:***
${\mathbf v} = {\mathbf 0} \ \Longleftrightarrow \ {}$ every component of ${\mathbf v}$ equals 0.

If ${\mathbf f}: {\mathbb R}^2 \to{\mathbb R}^2$ and we identify the vector ${\mathbf x}$ with the coordinate pair $(x, y)$, then  
$$
{\mathbf f}({\mathbf x}) = {\mathbf 0} \qquad \Longleftrightarrow \qquad 
\left . \begin{align}
f_1(x, y) &= 0 \\
f_2(x, y) &= 0
\end{align} \quad \right \},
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
and
$$
y'(t) = 0 \qquad \Longleftrightarrow \qquad f_2({\mathbf x}(t)) = 0 
\qquad \Longleftrightarrow \qquad {\mathbf x}(t) \in \mbox{$y$-{\rm nullcline}}.
$$
<br/>

${\mathbf x}_0$ is an equilibrium $\quad \Longleftrightarrow \quad {\mathbf x}_0\ {}$ lies on both an $x$-nullcline and a $y$-nullcline.

---

## Example: competing species 

Consider a Lotka-Volterra deer-moose model, but different constants than Friday's.
(This example, and the figures shown below, are also from *Modeling Life*.)
We allow only non-negative population sizes $D$ (deer) and $M$ (moose).
<br/>

$$
\left [\begin{matrix}
D' \\
M'
\end{matrix} \right ]
= \left [\begin{matrix}
f_1(D, M) \\
f_2(D, M) 
\end{matrix} \right ] 
\qquad {\rm for} \qquad 
\begin{align}
f_1(D, M) &= D (3 - D - 2 M) \\
f_2(D, M) &= M (2 - D - M) 
\end{align} 
$$
<br/>


### $D$-nullcline: 
$f_1(D, M) = 0 \quad \Longleftrightarrow D = 0\ {}$ or $\ 3 - D - 2 M = 0$.
<br/>
$$
D{\rm-nullcline} = f_1^{-1}(0) = \{(0, M): M \geq 0 \} \cup \{(D, {\textstyle \frac 1 2} (3 - D)) : D \geq 0 \}.
$$

---

### $M$-nullcline: 

$f_2(D, M) = 0 \quad \Longleftrightarrow M = 0\ {}$ or $\ 2 - D - M = 0$.
<br/>
$$
M{\rm-nullcline} = f_2^{-1}(0) = \{(D, 0): D \geq 0 \} \cup \{(D, 2 - D) : D \geq 0 \}.
$$

![](/Images/moose-deer-ncs.png){.mx-auto width=300}

**Equilibria**: (0, 0), (3, 0),  (2, 0), (1, 1)

---

Non-equilibrium ***trajectories move vertically as they cross the $D$-nullcline***,  
since $D'(t) = 0\ {}$ if $\ (D(t), M(t))\in D$-nullcline.

Non-equilibrium ***trajectories move horizontally as they cross the $M$-nullcline***,  
since $\ M'(t) = 0\ {}$ if $\ (D(t), M(t))\in M$-nullcline.

![](/Images/moose-deer-nc-dirs.png){.mx-auto width=300}

---

![](/Images/moose-deer-test-pts.png){.mx-auto width=300}

![](/Images/testPts12Values.png){.mx-auto width=100}
![](/Images/testPts34Values.png){.mx-auto width=100}

---

![](/Images/moose-deer-regions.png){.mx-auto width=300} 
![](/Images/moose-deerRegionDesc.png){.mx-auto width=300}


---

Sketch some representative trajectories, crossing the nullclines in the correct directions:

![](/Images/moose-deer-pp.png){.mx-auto width=300}

The two trajectories that approach the equilibrium (1, 1) split the quadrant into two regions:

- trajectories starting above those trajectories tend towards (0, 2)
- trajectories starting below those trajectories tend towards (3, 0)
