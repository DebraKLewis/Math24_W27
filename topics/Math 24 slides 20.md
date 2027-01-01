## Recap from Wednesday: Classifying 2D linear ODEs

The typical situations, called *hyperbolic*, are 
- ***sink*** both eigenvalues are strictly negative
- ***source*** both eigenvalues are strictly positive
- ***saddle*** one eigenvalue is strictly negative and the other is strictly positive 
- ***spiral sink*** complex conjugate eigenvalues with strictly negative real part
- ***spiral source*** complex conjugate eigenvalues with strictly positive real part.

The *non-hyperbolic* (uncommon) situations are 
- ***trivial*** zero matrix
- ***nilpotent*** both eigenvalues are zero, but the matrix is nonzero
-  one zero eigenvalue, one nonzero eigenvalue 
- ***center*** purely imaginary eigenvalues.

---

## The trace-determinant plane

The *trace* of a square matrix is the sum of its diagonal elements. 

The characteristic polynomial $\, \chi_A(\lambda)\, {}$ of ${\displaystyle\ A = \matx{a & b \\ c & d} \ {}}$ is 
$$
\begin{align}
\chi_A(\lambda)&= \text{det} (A - \lambda \, \idm 2)\phantom{int^\int} \\
&= (a - \lambda)(d - \lambda) - b \, c \phantom{int^\int} \\
&= \lambda^2 - (a + d) \lambda + a \, d - b \, c \phantom{int^\int}\\
&= \lambda^2 - ({\rm trace} \, A) \lambda + \text{det} \, A,\phantom{int^\int}
\end{align}
$$
so $({\rm trace} \, A, {\rm det}\, A) \in \R^2$ determines the eigenvalues of $A$. 
&nbsp; 
Since the eigenvalues of $A$ determine the classification of the ODE $\, \xv' = A \, \xv,\,{}$
let's map the regions in the trace-determinant plane associated to each pigeonhole.

---

![h:100](Images/blank.png)![h:600](Images/traceDetPlane.png)

---

## Romeo, Juliet, and linear systems

'Moral' of the trace-determinant plane: many matrices share the same qualitative behavior. 

We don't need to know the exact values of the entries of $A$ to determine the qualitative behavior of the ODE ${\mathbf x}' = A \, {\mathbf x}.$  

If $A$ determines hyperbolic behavior, any matrix sufficiently to $A$ will determine the same qualitative behavior. 

A famous "application" of the robustness of hyperbolic linear systems was created by S. Strogatz. He modeled the emotions of the star-crossed lovers Romeo and Juliet regarding each other as a linear system.

We let $r$ represent Romeo's love/hate for Juliet (positive values indicate love, negative ones indicate aversion or hate), and $j$ represent Juliet's love/hate for Romeo.

---

A choice of 2 x 2 matrix $A$ determines a linear model of the changes in the couple's emotions over time:
$$
\left [ \begin{matrix} r' \\ j' \end{matrix} \right ] = A \left [ \begin{matrix} r \\ j \end{matrix} \right ].
$$
We can associate personality types or interaction styles to families of matrices $A$ and use the trace-determinant plane to predict the evolution of Romeo and Juliet's relationship.

### Example 1

If Romeo is drawn to girls (Juliet was 13) who play hard to get, he might be increasingly attracted to Juliet if she dislikes him.  
If Juliet loves to be loved, she might be increasingly attracted to Romeo if he loves her.  
We'll assume that neither Romeo nor Juliet has much self-awareness, so they aren't influenced by their current emotional state.

---

$$
A =\left [ \begin{matrix} 0 &  b  \\  c & 0 \end{matrix} \right ]
$$ 
for $b < 0 < c\ {}$ provides a simple model of this scenario.

How do the solutions of the ODE ${\mathbf x}' = A \, {\mathbf x}$ behave in this case?

$({\rm trace} \, A, {\rm det}\, A) = (0, - b \, c)\ {}$ lies on the positive determinant axis if $\ b < 0 < c$, so the origin is a center.

Their feelings for each other cycle (counterclockwise) endlessly between love and hate.

To know the magnitudes of the fluctuations in their emotions, we'd need to know the actual values of $b$ and $c$.
<br/>
<br>

---

### Example 2

Let's modify the previous scenario by assuming that Romeo *is* aware of his emotions, and tends to suppress his feelings (good or bad) for Juliet to avoid intense emotions. 
&nbsp;
Staying within the realm of linear systems, this introduces another negative entry in $A$:

$$
A =\left [ \begin{matrix} a &  b  \\  c & 0 \end{matrix} \right ]
$$ 
for $a < 0$ and $b < 0 < c\ {}$.

We now have $({\rm trace} \, A, {\rm det}\, A) = (a, - b \, c)$, which determines a spiral sink for 'small' $a$, and a sink if $a$ is sufficiently negative.
&nbsp;
Romeo's aversion to intense emotion will cause their feelings for each other to fade over time, but there will be like/dislike flip-flopping if he's not all that chill.

---

### Example 3

If Romeo's into drama, so his emotions tend to build on themselves, we can model *that* by making $a > 0$.

That puts their relationship into spiral source or source territory.  
It's going to be an intense relationship.
<br/>

***Other scenarios?***

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

---

### Linear systems as perturbations from equilibrium

Many linear mathematical models are *linearizations at an equilibrium* of a nonlinear model. 

Let $\fv: \R^n \to \R^n$ be differentiable, and let $\pv_*$ be an equilibrium of the autonomous ODE
$$
\pv' = \fv(\pv), \qquad \text{i.e.}\qquad \fv(\pv_*) = \zerov.
$$
&nbsp;
Set $\, A\, {}$ equal to the *Jacobian matrix of $\fv$ at $\pv_*$*
$$
A = \matx{ \frac {\partial f_1}{\partial p_1}(\pv_*) & \cdots & \frac {\partial f_1}{\partial p_n}(\pv_*) \\
\vdots & \cdots & \vdots \\ 
 \frac {\partial f_n}{\partial p_1}(\pv_*) & \cdots & \frac {\partial f_n}{\partial p_n}(\pv_*)},
 $$
 where $f_1, \ldots, f_n$ are the components of $\fv$.
&nbsp;
If we interpret $\xv \in \R^n$ as a perturbation away from $\pv_*$, then Taylor's Theorem implies

---

$$
\begin{align}
\fv(\pv_* + \xv) &= \fv(\pv_*) + A \, \xv + \text{higher order terms}\\
&= A \, \xv + \text{higher order terms},
\end{align}
$$
since $\fv(\pv_*) = \zerov$. 

Here "higher order terms" means expressions involving products and powers of the components of $\xv$.

If the components of $\xv$ are all smaller than 1, those products and powers will be even smaller, so we will ignore them.

If $\xv$ is the solution of the linear IVP
$$
\xv' = A \xv \sands \xv(0) = \xv_0,
$$
then the solution $\pv$ of the nonlinear IVP
$$
\pv' = \fv(\pv) \sands \pv = \pv_* + \xv_0
$$
is close to $\ \pv_* + \xv(t), \ {}$ as long as $\xv(t)$ is "close enough" to $\zerov$.



