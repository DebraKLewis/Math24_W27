## Shifting eigenvalues

If $\yv$ satisfies 
$$
\yv' = A_c \yv, \qquad \text{where} \qquad A_c := A - c \, \idm n,
$$
then the Product Rule implies that
$$
\xv(t) := e^{c \, t} \yv(t)
$$
satisfies 
$$
\xv' = A \xv \sands \xv(0) = \yv(0).
$$
<br>

***Strategy:*** Choose a $c$ such that $A_c$ is easier to work with than $A$.
<br>

---

### Familiar application: real eigenvalue

An  eigenvector ${\mathbf v}$ of $A$, with associated eigenvalue $\lambda \in \R$, is also an eigenvector of 
$$A_\lambda = A - \lambda \, \idm n,$$
with eigenvalue 0, i.e. $\ \vv \in \text{ker}\,A_\lambda.$

The constant function $\ {\mathbf y}(t):= {\mathbf v}\ {}$ satisfies 
$$
{\mathbf y}'(t) = A_\lambda {\mathbf y}(t) = A_\lambda {\mathbf v} = {\mathbf 0},
$$ 
so 
$$
{\mathbf x}(t) := e^{\lambda \, t} {\mathbf v} = e^{\lambda \, t} {\mathbf y}(t) 
$$
satisfies
$$
{\mathbf x}' = A \, {\mathbf x} \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf v}.
$$

----

### Meta-example with complex eigenvalues

$$
A = \left [ \begin{matrix} \alpha &  -\beta  \\  \beta & \alpha \end{matrix} \right ] = \alpha \, \idm 2 + \beta \, S
$$
has characteristic polynomial
$$
\chi_A(\lambda) 
= \lambda^2 - \text{tr} \, A\, \lambda + \text{det} \, A
= \lambda^2 - 2 \, \alpha \, \lambda + \alpha^2 + \beta^2,
$$
with roots $\lambda = \alpha \pm \beta \, i$.
<br>

Applying the calculations of the last few slides, we see that the solution of the IVP
$$
{\mathbf x}'x = A {\mathbf x} \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf x}_0
$$
is
$$
{\mathbf x}(t) = e^{\alpha \, t} R(\beta \, t) {\mathbf x}_0.
$$

---

The initial value ${\mathbf x}_0$ is simultaneously rotated through the angle $\beta \, t$ and rescaled by $e^{\alpha \, t}$.

Trajectories spiral in towards the origin if $\alpha < 0$.

Trajectories spiral outward away from the origin if $\alpha > 0$.

![h:100](Images/blank.png) ![h:350](Images/spiralSinkNSD.png) ![h:100](Images/blank.png)![h:350](Images/spiralSourceNSD.png)

---

## Exploiting changes of basis

If $B$ is an invertible $n \times n$ matrix and ${\mathbf y}(t)$ satisfies

$$
{\mathbf y}' = \tilde A {\mathbf y}
$$
for some  $n \times n$ matrix $\tilde A$, then 
$$
%\begin{align}
{\mathbf x}(t) := B \, {\mathbf y}(t) %\\
%&\ = y_1(t) {\mathbf b}_1 + y_2(t) {\mathbf b}_2 + \cdots + y_n(t) {\mathbf b}_n 
%\end{align}
$$
satisfies
$$
\begin{align}
{\mathbf x}' &= B {\mathbf y}' \\
&=  B \tilde A {\mathbf y} \\
&= \underbrace{B \tilde A  B^{-1}}_{\text{call this $A$}}\, {\mathbf x}.
\end{align}
$$

---


***Strategy:*** If we're given a "difficult" matrix $A$, but can find a "nice" matrix $\tilde A$ and invertible matrix $B$ such that 
$$A = B \tilde A B^{-1},$$ 
we can find the solutions ${\mathbf y}$ of 
$$\ \yv' = \tilde A \, \yv, 
$$
knowing that 
$${\mathbf x} := B \, {\mathbf y} 
\qquad \Longrightarrow \qquad {\mathbf x}' = A \, {\mathbf x}.$$
<br>

$B$ is invertible $\Longleftrightarrow$ the columns $\{ {\mathbf b}_1, {\mathbf b}_2, \ldots, \bv_n \}$ of $B$ form a basis of ${\mathbb R}^n$.

What would be particularly convenient bases in this context?

---

### Eigenbases

If ${\mathbf b}_1$ and ${\mathbf b}_2$ are linearly independent eigenvectors of $A$, with associated eigenvalues $\lambda_1$ and $\lambda_2$, then
$$
A =B \tilde A B^{-1} \qquad {\rm for} \qquad \tilde A =\left [ \begin{matrix} \lambda_1 &  0\\  0 & \lambda_2 \end{matrix} \right ] 
\qquad {\rm and} \qquad B = [{\mathbf b}_1 \ {\mathbf b}_2].
$$

*Verify:*

$$
\begin{align}
AB &= [A {\mathbf b}_1 \ A {\mathbf b}_2] \\
&= [\lambda_1 {\mathbf b}_1 \ \lambda_2 {\mathbf b}_2] \\
&= B \left [ \begin{matrix} \lambda_1 &  0\\  0 & \lambda_2 \end{matrix} \right ] \\
&= B \tilde A.
\end{align}
$$

---

Since
$$
A =B \tilde A B^{-1} \qquad \Longleftrightarrow \qquad A B = B \tilde A,
$$
we're done!
&nbsp;

${\mathbf y}' = \tilde A {\mathbf y}\ {}$ and $\ {\mathbf y}(0) = {\mathbf y}_0\ {}$ has solution
$$
{\mathbf y}(t) =\left [ \begin{matrix} e^{\lambda_1 t} &  0\\  0 & e^{\lambda_2t} \end{matrix} \right ]{\mathbf y}_0,
$$
so $\ {\mathbf x}' =  A {\mathbf x}\ {}$ and $\ {\mathbf x}(0) = {\mathbf x}_0\ {}$ has solution
$$
{\mathbf x}(t) = B \left [ \begin{matrix} e^{\lambda_1 t} &  0\\  0 & e^{\lambda_2t} \end{matrix} \right ] B^{-1} {\mathbf x}_0.
$$

---

### Constructing "nice" bases for $2 \times 2$ matrix $A$ with complex eigenvalues

If $A$ has complex eigenvalues $\alpha \pm \beta i$, we'll work primarily with 
$$A_\alpha = A - \alpha \, \idm 2,$$
with eigenvalues $\pm \beta i$.

Important observation: ${\displaystyle A_\alpha^2 = A_\alpha A_\alpha = - \beta^2 \idm 2.}$

If we choose a nonzero vector ${\mathbf b}_1$, and set 
$${\mathbf b}_2 = \frac 1 \beta A_\alpha {\mathbf b}_1, \qquad \text{so} \qquad
 A_\alpha {\mathbf b}_1 = \beta \, {\mathbf b}_2,  
$$
then
$$
A_\alpha {\mathbf b}_2 = \frac 1 \beta A_\alpha A_\alpha {\mathbf b}_1 = \frac 1 \beta (-\beta^2) {\mathbf b}_1 = - \beta {\mathbf b}_1.
$$

---

If we set $B := [{\mathbf b}_1 \ {\mathbf b}_2 ],\ {}$ the matrix with columns ${\mathbf b}_1$ and ${\mathbf b}_2, \ {}$ then
$$
A_\alpha B = [A_\alpha {\mathbf b}_1 \ A_\alpha {\mathbf b}_2] = [\beta {\mathbf b}_2 \ - \beta {\mathbf b}_1] = \beta \, B S,
$$
so $\ A_\alpha = \beta \, B S  B^{-1}.$

Since 
$$
\begin{align}
A &= \alpha \idm 2 + A_\alpha \\
&= \alpha \idm 2 +\beta \, B S B^{-1}\\
& = B(\alpha \idm 2 + \beta \, S) B^{-1},
\end{align}
$$
our previous calculations show that the solution of the IVP
$$
{\mathbf x}'(t) = A {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf x}_0
$$
is 
$$
{\mathbf x}(t) = U(t) \xv_0 \qquad \text{for} \qquad U(t) = e^{\alpha t} B \, R(\beta \, t)\, B^{-1}.
$$

---

*Pro tip:* If an invertible $2 \times 2$ matrix $B$ has first column $\bv_1 = \matx{1 \\ 0}$, so does $B^{-1}$:
$$
\matx{ 1  &  -\frac {b_{12}}{b_{22}}  \\  0 & \frac 1 {b_{22}} }
\matx{ 1  &  b_{12}  \\  0 & b_{22} }
$$
has first column
$$
1 \, \matx{1 \\ 0} + 0 \, \matx{-\frac {b_{12}}{b_{22}}  \\ \frac 1 {b_{22}}} = \matx{1 \\ 0}
$$
and second column
$$
b_{12}  \, \matx{1 \\ 0} + b_{22} \, \matx{-\frac {b_{12}}{b_{22}}  \\  \frac 1 {b_{22}}} = \matx{0 \\ 1}.
$$

---

Hence
$$
B^{-1} = \left [ \begin{matrix} 1  &  -\frac {b_{12}}{b_{22}}  \\  0 & \frac 1 {b_{22}} \end{matrix} \right ].
$$
<br/>

Anaogously, if an invertible $2 \times 2$ matrix $B$ has second column $\bv_2 = \matx{0 \\ 1}$, so does $B^{-1}$.
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>


---

### Example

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

### Which way does it go?

 We can determine the direction of travel using sample points.
 
 ${\mathbf e}_1 = \matx{1 \\ 0}$ and ${\mathbf e}_2 = \matx{0 \\ 1}$ are convenient choices, since $A {\mathbf e}_j$ equals the $j$-th column of $A$.

 If, for example, both entries of the first column of $A$ are positive, then trajectories must be moving upward and to the right as they cross the positive x-axis. 
 
 If the first entry of the first column of $A$ is positive and the second entry is negative, then trajectories must be moving downward and to the right as they cross the positive x-axis, and so on. 
&nbsp;
This strategy can be used to determine the handedness (clockwise or counter-clockwise rotation) of centers and spiral sinks and sources. 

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
