## Example: finding a convenient change of basis 

The real matrix
$$
A = \left [ \begin{matrix} 2  &  -5  \\  1 & 4 \end{matrix} \right ]
$$
has eigenvalues $\lambda = 3 \pm 2 \, i$. 

$$
A_3 = \left [ \begin{matrix} 2 - 3  &  -5  \\  1 & 4 - 3 \end{matrix} \right ] 
= \left [ \begin{matrix} -1  &  -5  \\  1 & 1 \end{matrix} \right ] .
$$
<br>

If we choose ${\mathbf b}_1 = \matx{1 \\ 0}$, then 
$$
{\mathbf b}_2 = \frac 1 2 A_3 {\mathbf b}_1 = \frac 1 2 \left [ \begin{matrix} -1  \\  1  \end{matrix} \right ].
$$

---

Hence
$$
B =\left [ \begin{matrix} 1  &  -\frac 1 2  \\  0 & \frac 1 2 \end{matrix} \right ] 
%= \frac 1 2 \left [ \begin{matrix} 2  &  -1 \\  0 & 1 \end{matrix} \right ],
\qquad {\rm with \ inverse} \qquad
B^{-1} =\left [ \begin{matrix} 1  &  1 \\  0 & 2  \end{matrix} \right ].
$$
<br>

Plugging into our formula gives $\ {\mathbf x}(t) = U(t) {\mathbf x}_0\ {}$ for
$$
\begin{align}
U(t) &= e^{3 t} B R(2 \, t) B^{-1} \phantom{\int_x}\\
&= \frac {e^{3 t}} 2 \left [ \begin{matrix} 2  &  -1 \\  0 & 1 \end{matrix} \right ]\left [ \begin{matrix}
\cos(2 \, t) & - \sin (2 \, t) \\
\sin (2 \, t) &  \cos (2 \, t)
\end{matrix} \right ]\left [ \begin{matrix} 1  &  1 \\  0 & 2  \end{matrix} \right ]  \phantom{\int_\int}
\end{align}
$$
as the solution of the IVP 
$${\mathbf x}' = A {\mathbf x} \sands {\mathbf x}(0) = {\mathbf x}_0.$$

---

If you expand the expression for ${\mathbf x}(t)$, you get
$$ 
{\mathbf x}(t) = \left [ \begin{array}{cc}
x_0 \lp e^{3 t} \cos (2 t)-\frac{1}{2} e^{3 t} \sin (2 t) \rp  + y_0 \lp -\frac{5}{2} e^{3 t} \sin (2 t) \rp \\
x_0 \lp \frac{1}{2} e^{3 t} \sin (2 t) \rp + y_0 \lp  \frac{1}{2} e^{3 t} \sin (2 t)+e^{3 t} \cos (2 t) \rp
\end{array} \right ],
$$
but it's usually best to stick with the factored expression for the solution.
<br>
<br>
<br>
<br>
<br>

---

### Another example  

$$
A = \left [ \begin{matrix} -1  &  2  \\  -3 & 1 \end{matrix} \right ]
$$
has eigenvalues $\lambda = \pm \sqrt{5} \, i$.
<br>

Since the real part of the complex conjugate pair of eigenvalues is 0, we work with $A_0 = A$.

If we choose ${\mathbf u}_1 = \matx{1 \\ 0}$, then 
$$
{\mathbf u}_2 = \frac 1 {\sqrt{5}} A {\mathbf u}_1 = \frac 1 {\sqrt{5}} \left [ \begin{matrix} -1  \\  -3  \end{matrix} \right ].
$$

---

Hence
$$
B =\left [ \begin{matrix} 1  &  -\frac 1 {\sqrt{5}}  \\  0 &  -\frac 3 {\sqrt{5}}\end{matrix} \right ],
\qquad {\rm with \ inverse} \qquad
B^{-1} =\left [ \begin{matrix} 1 & -\frac{1}{3} \\
 0 & -\frac{\sqrt{5}}{3} \end{matrix} \right ].
$$
<br>

Since $e^{0 \, t} = 1$ for all $t$, plugging into our formula gives
$$
{\mathbf x}(t) = U(t){\mathbf x}_0 \qquad \text{for} \qquad U(t) = B R(\sqrt{5} \, t) B^{-1}.
$$
<br/>

Expanding the expression for $U(t)$ gives
$$ 
U(t) = \frac 1 {\sqrt{5}} \left [ \begin{matrix}
\sqrt{5} \cos \left(\sqrt{5} t\right)-\sin \left(\sqrt{5} t\right) & 2 \sin \left(\sqrt{5} t\right) \\
 -3 \sin \left(\sqrt{5} t\right) & \sin \left(\sqrt{5} t\right)+\sqrt{5} \cos \left(\sqrt{5} t\right)
   \end{matrix}
\right ].
$$

---

## Stability of the origin for matrices with complex eigenvalues

If the eigenvalues of $A$ are $\alpha \pm \beta \, i$, with $\alpha < 0 \neq \beta$, the origin is a *spiral sink*.

If the eigenvalues of $A$ are purely imaginary, the origin is a *center*.

If the eigenvalues of $A$ are $\alpha \pm \beta \, i$, with $\alpha > 0 \neq \beta$, the origin is a *spiral source*.

![h:300](Images/spiralSinkNSD.png) ![h:30](Images/blank.png) ![h:300](Images/centerNSD.png) ![h:30](Images/blank.png) ![h:300](Images/spiralSourceNSD.png)

---

## Centers

$A = \left [ \begin{matrix}
0 & -1 \\
1 & 0
\end{matrix} \right ] \ {}$ has purely imaginary eigenvalues -i and i. 

$${\mathbf x}(t) = R(t){\mathbf x}_0, \qquad {\rm where} \qquad
R(t) = \left [
\begin{array}{cc}
 \cos t & -\sin t \\
 \sin t & \cos t 
% \cos \theta & -\sin \theta \\
%\sin \theta & \cos \theta \\
 \end{array}
\right].
$$

![h:100](Images/blank.png) ![h:200](Images/blank.png)![h:250](Images/centerNSD.png)

Solutions travel counterclockwise.

---

$A = \left [ \begin{matrix}
0 & 1 \\
-1 & 0
\end{matrix} \right ] \ {}$ also has purely imaginary eigenvalues -i and i,  
but it's the negative of the previous example, so

$${\mathbf x}(t) = R(-t){\mathbf x}_0.\phantom{\int_\int}$$

![h:100](Images/blank.png)![h:200](Images/blank.png)![h:250](Images/centerBNSD.png)

Solutions travel clockwise.

---

## Centers with nonstandard bases

$A = \left [ \begin{matrix}
-1 & -2 \\
2 & 1
\end{matrix} \right ] \ {}$ has purely imaginary eigenvalues $\pm \sqrt{3}\, i$. 

$$
A = B \left [ \begin{matrix}
0 & - \sqrt{3} \\
\sqrt{3} & 0
\end{matrix} \right ]B^{-1} \qquad {\rm for} \qquad
B = \left [
\begin{array}{cc}
 \sqrt{3} & -1 \\
 0 & 2 \\
\end{array}
\right]
$$
and 
$$
{\mathbf x}(t) = B R \lp \sqrt{3} \, t \rp B^{-1} {\mathbf x}_0.
$$ 
<br>

The trajectories are now elliptical, rather than circular.

Multiplication by $B$ changes a (nonzero) vector's direction, as well as its magnitude.

---

![h:250](Images/blank.png) ![h:450](Images/tiltedCenterNSD.png)
<br>

You won't be asked to figure out and draw the exact shapes of centers with $B \neq \idm 2$.

---

## Spiral sinks and sources

$A = \left [ \begin{matrix}
2 & -2 \\
2 & 0
\end{matrix} \right ] \ {}$ has complex conjugate eigenvalues $1 \pm \sqrt 3 \, i$. 

$${\mathbf x}(t) = e^t \, B R \left (\sqrt 3 \, t \right ) B^{-1} {\mathbf x}_0, \qquad {\rm where} \qquad
B = \left [
\begin{array}{cc}
\sqrt 3 & 1 \\
0 & 2 
 \end{array}
\right].
$$

![h:300](Images/blank.png)![h:325](Images/spiralSourceNSD.png)

---

### Which way does it go?

 We can determine the direction of travel using sample points.
 
 ${\mathbf e}_1 = \matx{1 \\ 0}$ and ${\mathbf e}_2 = \matx{0 \\ 1}$ are convenient choices, since $A {\mathbf e}_j$ equals the $j$-th column of $A$.

 If, for example, both entries of the first column of $A$ are positive, then trajectories must be moving upward and to the right as they cross the positive x-axis. 
 
 If the first entry of the first column of $A$ is positive and the second entry is negative, then trajectories must be moving downward and to the right as they cross the positive x-axis, and so on. 
&nbsp;
This strategy can be used to determine the handedness (clockwise or counter-clockwise rotation) of centers and spiral sinks and sources. 

---

***First example again:***

$$
A = \left [ \begin{matrix} 2  &  -5  \\  1 & 4 \end{matrix} \right ], \qquad \text{with} \qquad \av_1 = \matx{2 \\ 1},
$$
so trajectories move upward and to the right as they cross the positive x-axis.
$\Longrightarrow \qquad{}$ counterclockwise rotation. 

We could also use $\ \av_2 = \matx{-5 \\ 4},\ {}$ and infer that trajectories are moving upward and to the left as they cross the positive y-axis. 

<br>

$A$ has eigenvalues $\lambda = 3 \pm 2 \, i$.

Sketch a phase portrait that is consistent with this information.

---

---

***Second example again:***

$$
A = \left [ \begin{matrix} -1  &  2  \\  -3 & 1 \end{matrix} \right ], \qquad \text{with} \qquad \av_1 = \matx{-1 \\ -3 } 
$$
so trajectories move downward and to the left as they cross the positive x-axis.
$\Longrightarrow \qquad{}$ clockwise rotation. 

We could also use $\ \av_2 = \matx{2 \\ 1},\ {}$ and infer that trajectories are moving upward and to the right as they cross the positive y-axis. 
<br>

$A$ has eigenvalues $\lambda = \sqrt{5} \, i$.

Sketch a phase portrait that is consistent with this information.

---

---

## Classifying 2D linear ODEs

The typical situations, called *hyperbolic*, are 
- ***sink*** both eigenvalues are strictly negative
- ***source*** both eigenvalues are strictly positive
- ***saddle*** one eigenvalue is strictly negative and the other is strictly positive 
- ***spiral sink*** complex conjugate eigenvalues with strictly negative real part
- ***spiral source*** complex conjugate eigenvalues with strictly positive real part.
<br>

If you perturb (change by a small amount) a matrix determining a hyperbolic system, the perturbed system will have the same classification as the original.

The eigenvalues will (typically) change, but not enough to switch pigeonholes.

---

The *non-hyperbolic* (uncommon) situations are 
- ***trivial*** zero matrix
- ***nilpotent*** both eigenvalues are zero, but the matrix is nonzero
-  one zero eigenvalue, one nonzero eigenvalue 
- ***center*** purely imaginary eigenvalues.

You have a 0% probability of hitting a non-hyperbolic system by pure chance: 
Any perturbation will make the zero matrix nonzero, and almost all perturbations will change the pigeonhole of the other kinds of non-hyperbolic systems. Nonetheless...

- some very important mathematical models *must* have non-hyperbolic behavior
- you will encounter non-hyperbolic systems when moving between "regions of hyperbolic systems".

---

## The trace-determinant plane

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

This introduces another negative entry in $A$:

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