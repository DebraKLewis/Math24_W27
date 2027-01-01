## Recap from Monday: nullclines

The $x$-*nullcline* of $\ {\mathbf x}' = {\mathbf f}({\mathbf x})\ {}$ is the set 
$$
f_1^{-1}(0) = \{ {\mathbf x} \in {\mathbb R}^2 : f_1({\mathbf x}) = 0 \}.
$$

The $y$-*nullcline* of $\ {\mathbf x}' = {\mathbf f}({\mathbf x})\ {}$ is the set 
$$
f_2^{-1}(0) = \{ {\mathbf x} \in {\mathbb R}^2 : f_2({\mathbf x}) = 0 \}.
$$
<br/>

Non-equilibrium ***trajectories move vertically as they cross the $x$-nullcline***,  
since $x'(t) = 0\ {}$ if $\ {\mathbf x}(t) = (x(t), y(t))\in x$-nullcline.

Non-equilibrium ***trajectories move horizontally as they cross the $y$-nullcline***, since $y'(t) = 0\ {}$ if $\ {\mathbf x}(t)\in y$-nullcline.
&nbsp;

---

### Monday's deer-moose competing species model

$$
\left [\begin{matrix}
D' \\
M'
\end{matrix} \right ]
= \left [\begin{matrix}
D (3 - D - 2 M) \\
M (2 - D - M) 
\end{matrix} \right ] 
$$

$$
\textcolor{Cerulean}{D{\rm-nullcline} =  \{(0, M): M \geq 0 \} \cup \left \{ \left (D, {\textstyle \frac{3 - D} 2 }\right) : D \geq 0 \right \}}.\phantom{\int^T}
$$
$$
\textcolor{red}{M{\rm-nullcline} =  \{(D, 0): D \geq 0 \} \cup \{ (D, 2 - D) : D \geq 0 \}}.\qquad
$$

![h:275](/Images/moose-deer-ncs.png)

---

![h:425](/Images/moose-deer-regions.png) 
![h:150 ](/Images/moose-deerRegionDesc.png)

---

## Linearization at equilibria

The classifications sink, source, saddle, etc. can be applied to equilibria of nonlinear systems.

The arrows in the deer-moose phase portrait suggest that

- (0, 0) is a source, since all arrows in the red region point away from (0, 0)
- (1, 1) is a saddle, since some arrow point toward (1, 1), but arrows in the blue and green region point away from (1, 1)
- (3, 0) and (0, 2) could be sinks, but it's not immediately clear where trajectories in the yellow region go as $t \to \infty$.


To predict what happens near an equilibrium ${\mathbf x}_0$ of a nonlinear autonomous ODE ${\mathbf x}' = {\mathbf f}({\mathbf x})$, we use the linearization of ${\mathbf f}$ at ${\mathbf x}_0$. 

---

## The Jacobian matrix

The *Jacobian matrix* $D{\mathbf f}({\mathbf x}_0)$ of a vector-valued function ${\mathbf f}: {\mathbb R}^2 \to {\mathbb R}^2$ is the matrix
$$
D{\mathbf f}({\mathbf x}_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}({\mathbf x}_0) &  \frac {\partial f_1}{\partial y}({\mathbf x}_0) \\
\frac {\partial f_2}{\partial x}({\mathbf x}_0) &  \frac {\partial f_2}{\partial y}({\mathbf x}_0) \\
\end{matrix} \right ]
$$
of partial derivatives of ${\mathbf f}$, evaluated at the point ${\mathbf x}_0$.
<br>

The Jacobian matrix is defined at any valid input for ${\mathbf f}$, but we will only evaluate the Jacobian matrix at zeroes of ${\mathbf f}$.

The Taylor series expansion of ${\mathbf f}$ at ${\mathbf x}_0$ has the form 
$$
{\mathbf f}({\mathbf x}) = {\mathbf f}({\mathbf x}_0) + D{\mathbf f}({\mathbf x}_0) ({\mathbf x} - {\mathbf x}_0) + {\rm higher\ order\ terms}.
$$

---

If ${\mathbf f}({\mathbf x}_0) = {\mathbf 0}$, then 
$$
{\mathbf f}({\mathbf x}) \approx D{\mathbf f}({\mathbf x}_0) ({\mathbf x} - {\mathbf x}_0)
$$
for ${\mathbf x}$ near ${\mathbf x}_0$.

If ${\mathbf f}({\mathbf x}_0) = {\mathbf 0}\ {}$, $\ P = D{\mathbf f}({\mathbf x}_0)$, and ${\mathbf u}(t)$ is a solution of the linear ODE
$$
{\mathbf u}' = P \, {\mathbf u},
$$
then ${\mathbf x}(t) = {\mathbf x}_0 + {\mathbf u}(t)\ {}$ satisfies
$$ 
\begin{align}
{\mathbf x}' &= {\mathbf u}' \\ &= P \, {\mathbf u} \\
&= {\mathbf f}({\mathbf x}_0) + D{\mathbf f}({\mathbf x}_0) ({\mathbf x} - {\mathbf x}_0) \\
&\approx {\mathbf f}({\mathbf x})
\end{align}
$$
if ${\mathbf u}$ is "sufficiently small".

---

***Blast from the past:*** When graphing a function $f: \R \to \R$,

- $f'(x_0) < 0 \quad \Longrightarrow \quad f(x)$ decreases as $x$ increases near $x_0$

- $f'(x_0) > 0 \quad \Longrightarrow \quad f(x)$ increases as $x$ does near $x_0$

- $f'(x_0) = 0 \phantom{\quad  \Longrightarrow \quad {}}$ who knows?!?  
<br>

If $A = D{\mathbf f}({\mathbf x}_0)\ {}$ is **hyperbolic**, i.e. the eigenvalues of $A$ have nonzero real part, then this approximation reliably predicts the behavior of trajectories near ${\mathbf x}_0$. 

Small higher order terms can't overpower the behavior of the first order (linear) term.
<br>

If $A = D{\mathbf f}({\mathbf x}_0)\ {}$ is **nonhyperbolic**, the higher order terms can dominate the linear terms.


---

### Example: the deer-moose model

Let $x = D$ and $y = M$. Differentiating 
$$
\begin{align}
f_1({\mathbf x}) &= x (3 - x - 2 y) \\
f_2({\mathbf x}) &= y (2 - x - y) 
\end{align} 
$$
gives
$$
D{\mathbf f}({\mathbf x}_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}({\mathbf x}_0) &  \frac {\partial f_1}{\partial y}({\mathbf x}_0) \\
\frac {\partial f_2}{\partial x}({\mathbf x}_0) &  \frac {\partial f_2}{\partial y}({\mathbf x}_0) \\
\end{matrix} \right ]
= \left [ \begin{matrix} 
(3 - x_0 - 2 y_0) - x_0 & - 2 \, x_0 \\
- y_0 & (2 - x_0 - y_0) - y_0
\end{matrix} \right ].
$$

<br/>

$$
D{\mathbf f}(0, 0)
= \left [ \begin{matrix} 
3 & 0 \\
0 & 2
\end{matrix} \right ]
$$

$(0, 0)$ is source. The eigenvectors for $D{\mathbf f}(0, 0)$ are the coordinate axes.

---

$$
D{\mathbf f}(3, 0)
= \left [ \begin{matrix} 
-3 & -6 \\
0 & -1
\end{matrix} \right ] 
$$

$(3, 0)$ is a sink, with eigenvalues $-3, -1$.
<br>

$D{\mathbf f}(3, 0)$ has one 'freebie' eigenvector: the first column is $-3 {\mathbf e}_1$, so $D{\mathbf f}(3, 0){\mathbf e}_1 = -3 {\mathbf e}_1$.
<br>

A little algebra is required to find the eigenvectors with eigenvalue -1.

$$
(D{\mathbf f}(3, 0))_{-1} =  D{\mathbf f}(3, 0) - (-1) \idm 2 = \left [ \begin{matrix} 
-2 & -6 \\
0 & 0
\end{matrix} \right ].
$$

The second column is the rescaling of the first column by 3, so $(-3, 1)$ is an eigenvector of $D{\mathbf f}(3, 0)$ with eigenvalue $-1$.

---

$$
D{\mathbf f}(0, 2)
= \left [ \begin{matrix} 
-1 & 0 \\
-2 & -2
\end{matrix} \right ],
$$

so $(0, 2)$ is another sink, with eigenvalues $-1, -2$.
<br>

$D{\mathbf f}(0, 2)$ has the 'freebie' eigenvector ${\mathbf e}_2$, with eigenvalue $-2$.
<br>

$$
(D{\mathbf f}(0, 2))_{-1} =  D{\mathbf f}(0, 2) - (-1) \idm 2 = \left [ \begin{matrix} 
0 & 0 \\
-2 & -1
\end{matrix} \right ],
$$

so $\matx{-2 \\ 1}$ is an eigenvector of $D{\mathbf f}(0, 2)$ with eigenvalue $-1$.
<br>
<br>

---

Finally,

$$
D{\mathbf f}(1, 1)
= \left [ \begin{matrix} 
-1 & -2 \\
-1 &-1 
\end{matrix} \right ], 
$$
$$
\chi_{D{\mathbf f}(1, 1)}(\lambda) = \lambda^2 - (-1 + -1) \lambda + (-1)^2 - (-1)(-2) 
= \lambda^2 + 2 \, \lambda - 1,
$$
with roots $-1 \pm \sqrt{2}$, so $(1, 1)$ is a saddle.
<br>

---

## Another example

$$
\begin{align}
x' &= f_1(x, y) = - x \\
y' &= f_2(x, y) = y - x^2 
\end{align}
$$
<br>

$x$-nullcline: $0 = f_1(x, y) = -x  \quad \Longleftrightarrow x = 0$.

$y$-nullcline: $0 = f_2(x, y) = y - x^2  \quad \Longleftrightarrow y = x^2$.
<br>

Equilibrium: (0, 0)

$$
D{\mathbf f}({\mathbf x}_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}({\mathbf x}_0) &  \frac {\partial f_1}{\partial y}({\mathbf x}_0) \\
\frac {\partial f_2}{\partial x}({\mathbf x}_0) &  \frac {\partial f_2}{\partial y}({\mathbf x}_0) \\
\end{matrix} \right ]
= \left [ \begin{matrix} 
-1 & 0 \\
- 2 \, x_0 & 1
\end{matrix} \right ].
$$

---

$$
D{\mathbf f}(0, 0)
= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]
$$
The origin is a saddle, with eigenvectors on the coordinate axes.

---

We can solve this system exactly using techniques for 1D ODEs.
<br>

The $x$ equation doesn't depend on $y$, so we can regard it as a 1D ODE 
$$
x' = - x \qquad \quad {\rm has\  solutions } \quad \qquad x(t; x_0) = x_0 e^{-t}.
$$
<br>

Substituting $x(t; x_0)$ into $f_2$ gives
$$
\begin{align}
y'(t) &= f_2(x(t), y)\\
&= y - x(t; x_0)^2 \\
&= y - x_0^2 e^{-2t}.
\end{align}
$$

This is a first order linear ODE for $y$:
$$
y' - y = - x_0^2 e^{-2t}.
$$

---

This linear ODE has a particular solution 
$$y_p(t; x_0) = \frac {x_0^2} 3 e^{-2t} = \frac {x(t; x_0)^2} 3$$ 
and general solution 
$$xy(t; x_0) = C e^t + y_p(t; x_0).$$
<br>

If $C = 0$, ${\mathbf x}(t) = (x(t; x_0); y_p(t; x_0))$ moves along the graph of $g(x) = \frac {x^2} 3$.
&nbsp;
To satisfy initial conditions $x(0) = x_0$ and $y(0) = y_0$, we need to find $C$ such that 
$$
y_0 = y(0; x_0) = C e^0 + y_p(0; x_0) = C + {\textstyle \frac {x_0^2} 3}.
$$ 
$C = y_0 - \frac {x_0^2} 3$.

---

Putting it all together,
$$
\begin{align}
{\mathbf x}(t) &= \left [ \begin{matrix} 
x_0 e^{-t} \\
(y_0 - \frac {x_0^2} 3)e^t + \frac {x_0^2} 3 e^{-2t}
\end{matrix} \right ] \\
&= \left [ \begin{matrix} 
x_0 e^{-t} \\
y_0 e^t + \frac {x_0^2} 3 (e^{-2t} - e^t)
\end{matrix} \right ].
\end{align}
$$


---

***Nonlinear change of coordinates***

We've seen that linear changes of coordinates (change of basis) can be useful.
Nonlinear changes of coordinates can be helpful, too!

If we set 
$$
\tilde y := y - \frac {x^2} 3,
$$
then 
$$
\begin{align}
\tilde y' &= y' + {\textstyle \frac 2 3}x \, x' \\
&= y - x^2 - {\textstyle \frac 2 3} x \,(-x) \\
&= y - \frac {x^2} 3 \\
&= \tilde y.
\end{align}
$$

---

In the coordinates $(x, \tilde y)$, the system of ODEs "decouples" into a pair of 1D linear ODEs:
$$
x' = - x \qquad \qquad {\rm and} \qquad \qquad \tilde y' = \tilde y.
$$
<br>

If $\tilde {\mathbf x} = (x, \tilde y)$, then
$$
\begin{align}
\tilde {\mathbf x}
&= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]\tilde {\mathbf x} \\
&= D{\mathbf f}(0, 0)\,  \tilde {\mathbf x}.
\end{align}
$$
<br>

Finding 'nice' coordinates for nonlinear systems is typically *much* harder than finding nice bases for linear ones!  

We typically only invest the effort if we'll be working a ***lot*** with the system.