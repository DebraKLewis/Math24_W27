## Recap: nullclines

The $x$-*nullcline* of $\ \xv' = \fv(\xv)\ {}$ is the set 
$$
f_1^{-1}(0) = \{ \xv \in \R^2 : f_1(\xv) = 0 \}.
$$

The $y$-*nullcline* of $\ \xv' = \fv(\xv)\ {}$ is the set 
$$
f_2^{-1}(0) = \{ \xv \in \R^2 : f_2(\xv) = 0 \}.
$$

If $\xv(t) = (x(t), y(t))$ satisfies $\ \xv' = \fv(\xv),\ {}$ then
$$
x'(t) = 0 \qquad \Longleftrightarrow \qquad f_1(\xv(t)) = 0 
\qquad \Longleftrightarrow \qquad \xv(t) \in \mbox{$x$-{\rm nullcline}}
$$
and
$$
y'(t) = 0 \qquad \Longleftrightarrow \qquad f_2(\xv(t)) = 0 
\qquad \Longleftrightarrow \qquad \xv(t) \in \mbox{$y$-{\rm nullcline}}.
$$
&nbsp;

---

Non-equilibrium ***trajectories move vertically as they cross the $x$-nullcline***,  
since $x'(t) = 0\ {}$ if $\ \xv(t) = (x(t), y(t))\in x$-nullcline.

Non-equilibrium ***trajectories move horizontally as they cross the $y$-nullcline***, since $y'(t) = 0\ {}$ if $\ \xv(t)\in y$-nullcline.
&nbsp;

$\xv_0$ is an equilibrium $\quad \Longleftrightarrow \quad \xv_0\ {}$ lies on both an $x$-nullcline and a $y$-nullcline.
&nbsp;

The direction of travel across a nullcline can be determined using test points.

### Example: competing species 

The Lotka-Volterra deer-moose model:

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

---

$f_1(D, M) = 0 \quad \Longleftrightarrow \quad D = 0\ {}$ or $\ 3 - D - 2 \, M = 0$.

$$
\textcolor{Cerulean}{D{\rm-nullcline} = f_1^{-1}(0) = \{(0, M): M \geq 0 \} \cup \left \{ \left (D, {\textstyle \frac{3 - D} 2 }\right) : D \geq 0 \right \}}.\phantom{\int_\int}
$$

$f_2(D, M) = 0 \quad \Longleftrightarrow \quad M = 0\ {}$ or $\ 2 - D - M = 0$.

$$
\textcolor{red}{M{\rm-nullcline} = f_2^{-1}(0) = \{(D, 0): D \geq 0 \} \cup \{ (D, 2 - D) : D \geq 0 \}}.
$$

![](/Images/moose-deer-ncs.png){.mx-auto height=350}

---

Non-equilibrium trajectories move vertically as they cross <span style="color:#2e86c1;">$D$-nullclines</span>,  
since $D'(t) = 0\ {}$ if $\ (D(t), M(t))\in D$-nullcline.

Non-equilibrium trajectories move horizontally as they cross <span style="color:red;">$M$-nullclines</span>,  
since $\ M'(t) = 0\ {}$ if $\ (D(t), M(t))\in M$-nullcline.

![](/Images/moose-deer-nc-dirs.png){.mx-auto height=425}

---

![](/Images/moose-deer-test-pts.png){.mx-auto height=450}

![](/Images/testPts12Values.png){.mx-auto height=100}
![](/Images/testPts34Values.png){.mx-auto height=100}

---

![](/Images/moose-deer-regions.png){.mx-auto height=400} 
![](/Images/moose-deerRegionDesc.png){.mx-auto height=200}

---

### Linearization at equilibria

The classifications sink, source, saddle, etc. can be extended to equilibria of nonlinear systems.

The arrows in the sketch suggest that

- (0, 0) is a source, since all arrows in the red region point away from (0, 0)
- (1, 1) is a saddle, since some arrow point toward (1, 1), but arrows in the blue and green region point away from (1, 1)
- (3, 0) and (0, 2) could be sinks, but it's not immediately clear where trajectories in the yellow region go as $t \to \infty$.
<Spacer/>

To predict what happens near an equilibrium $\xv_0$ of a nonlinear autonomous ODE $\xv' = \fv(\xv)$, we use the linearization of $\fv$ at $\xv_0$. 

---

The *Jacobian matrix* $D\fv(\xv_0)$ of a vector-valued function $\fv: \R^2 \to \R^2$ is the matrix
$$
D\fv(\xv_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}(\xv_0) &  \frac {\partial f_1}{\partial y}(\xv_0) \\
\frac {\partial f_2}{\partial x}(\xv_0) &  \frac {\partial f_2}{\partial y}(\xv_0) \\
\end{matrix} \right ]
$$
of partial derivatives of $\fv$, evaluated at the point $\xv_0$.

The Jacobian matrix is defined at any valid input for $\fv$, but we will only evaluate the Jacobian matrix at zeroes of $\fv$.

The Taylor series expansion of $\fv$ at $\xv_0$ has the form 
$$
\fv(\xv) = \fv(\xv_0) + D\fv(\xv_0) (\xv - \xv_0) + {\rm higher\ order\ terms}.
$$
If $\fv(\xv_0) = {\mathbf 0}$, then 
$$
\fv(\xv) \approx D\fv(\xv_0) (\xv - \xv_0)
$$
for $\xv$ near $\xv_0$.

---

If $\fv(\xv_0) = {\mathbf 0}\ {}$, $\ P = D\fv(\xv_0)$, and $V(t)$ is a solution of the linear ODE
$$
V' = P \, V,
$$
then $\xv(t) = \xv_0 + V(t)\ {}$ satisfies
$$ 
\eqa{
\xv' &= V' \\ &= P \, V \\
&= \fv(\xv_0) + D\fv(\xv_0) (\xv - \xv_0) \\
&\approx \fv(\xv)
}
$$
if $V$ is "sufficiently small".

If $P = D\fv(\xv_0)\ {}$ is hyperbolic, i.e. the eigenvalues of $P$ have nonzero real part, then this approximation reliably predicts the behavior of trajectories near $\xv_0$. 

If $P = D\fv(\xv_0)\ {}$ isn't hyperbolic, the higher order terms can dominate the linear terms.

---

### Example: the deer-moose model

Let $x = D$ and $y = M$. Differentiating 
$$
\eqa{
f_1(\xv) &= x (3 - x - 2 y) \\
f_2(\xv) &= y (2 - x - y) 
} 
$$
gives
$$
D\fv(\xv_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}(\xv_0) &  \frac {\partial f_1}{\partial y}(\xv_0) \\
\frac {\partial f_2}{\partial x}(\xv_0) &  \frac {\partial f_2}{\partial y}(\xv_0) \\
\end{matrix} \right ]
= \left [ \begin{matrix} 
(3 - x_0 - 2 y_0) - x_0 & - 2 \, x_0 \\
- y_0 & (2 - x_0 - y_0) - y_0
\end{matrix} \right ].
$$

<Spacer/>

$$
D\fv(0, 0)
= \left [ \begin{matrix} 
3 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \qquad  \qquad  \qquad  
D\fv(1, 1)
= \left [ \begin{matrix} 
-1 & -2 \\
-1 &-1 
\end{matrix} \right ] 
$$
$$
D\fv(3, 0)
= \left [ \begin{matrix} 
-3 & -6 \\
0 & -1
\end{matrix} \right ] \qquad\qquad \qquad  \quad  
D\fv(0, 2)
= \left [ \begin{matrix} 
-1 & 0 \\
-2 & -2
\end{matrix} \right ]
$$

---

The eigenvectors for $D\fv(0, 0)$ are the coordinate axes.
<br/>

$D\fv(3, 0)$ has one 'freebie' eigenvector: the first column is $-3 {\mathbf e}_1$, so $D\fv(3, 0){\mathbf e}_1 = -3 {\mathbf e}_1$.

A little algebra is required to find the eigenvectors with eigenvalue -1.
$$
D\fv(3, 0) - (-1) I = \left [ \begin{matrix} 
-2 & -6 \\
0 & 0
\end{matrix} \right ].
$$
The second column is the rescaling of the first column by 3, so $(-3, 1)$ is an eigenvector of $D\fv(3, 0)$ with eigenvalue $-1$.
<br/>

What are some eigenvectors for $D\fv(0, 2)$ and $D\fv(1, 1)$?

---

---

---

### Another example

$$
\eqa{
x' &= f_1(x, y) = - x \\
y' &= f_2(x, y) = y - x^2 
}
$$
$x$-nullcline: $-x  = 0 \quad \Longleftrightarrow x = 0$.

$y$-nullcline: $y - x^2 = 0 \quad \Longleftrightarrow y = x^2$.

Equilibrium: (0, 0)
<br/>

$$
D\fv(\xv_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}(\xv_0) &  \frac {\partial f_1}{\partial y}(\xv_0) \\
\frac {\partial f_2}{\partial x}(\xv_0) &  \frac {\partial f_2}{\partial y}(\xv_0) \\
\end{matrix} \right ]
= \left [ \begin{matrix} 
-1 & 0 \\
- 2 \, x_0 & 1
\end{matrix} \right ].
$$
$
D\fv(0, 0)
= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]
\qquad \Longrightarrow \qquad$ (0, 0) is a saddle, 
$\qquad \qquad \qquad \qquad \qquad \qquad\qquad \quad$ with eigenvectors on the coordinate axes.

---

We can solve this system exactly using techniques for 1D ODEs.

The $x$ equation doesn't depend on $y$, so we can regard it as a 1D ODE 
$$
x' = - x \qquad \quad {\rm has\  solutions } \quad \qquad x(t; x_0) = x_0 e^{-t}.
$$

Substituting $x(t; x_0)$ into $f_2$ gives
$$
y'(t) = f_2(x(t), y) = y - x(t; x_0)^2 = y - x_0^2 e^{-2t}.
$$

This is a first order linear ODE for $y$:
$$
y' - y = - x_0^2 e^{-2t},
$$
with particular solution 
$$y_p(t; x_0) = \frac {x_0^2} 3 e^{-2t} = \frac {x(t; x_0)^2} 3$$ 
and general solution ${\displaystyle \ y(t; x_0) = C e^t + y_p(t; x_0).}$ 

---

If $C = 0$, $\xv(t) = (x(t; x_0); y_p(t; x_0))$ moves along the graph of $g(x) = \frac {x^2} 3$.
&nbsp;
To solve the general IVP 
$$
\eqa{
x' = f_1(x, y) = - x \qquad \qquad  \quad  &x(0) = x_0 \\
y' = f_2(x, y) = y - x^2\qquad \qquad  &y(0) = y_0 
}
$$
we need to find $C$ such that 
$$
y_0 = y(0; x_0) = C e^0 + y_p(0; x_0) = C + \frac {x_0^2} 3.
$$ 
$C = y_0 - \frac {x_0^2} 3$, and hence
$$
\xv(t) = \left [ \begin{matrix} 
x_0 e^{-t} \\
(y_0 - \frac {x_0^2} 3)e^t + \frac {x_0^2} 3 e^{-2t}
\end{matrix} \right ]
= \left [ \begin{matrix} 
x_0 e^{-t} \\
y_0 e^t + \frac {x_0^2} 3 (e^{-2t} - e^t)
\end{matrix} \right ].
$$

---

***Nonlinear change of coordinates***

If we set ${\displaystyle \ \tilde y = y - \frac {x^2} 3},\ {}$  then 
$$
\tilde y' = y' + {\textstyle \frac 2 3}x \, x' = y - x^2 - {\textstyle \frac 2 3} x \,(-x) = y - \frac {x^2} 3 = \tilde y.
$$
In the coordinates $(x, \tilde y)$, the system of ODEs "decouples" into
$$
x' = - x \qquad \qquad {\rm and} \qquad \qquad \tilde y' = \tilde y.
$$
If $\tilde \xv = (x, \tilde y)$, then
$$
\tilde \xv
= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]\tilde \xv
= D\fv(0, 0)\,  \tilde \xv.
$$
Finding 'nice' coordinates is typically *much* harder for nonlinear systems than for linear ones!  We typically only invest the effort if we'll be working a lot with the system.