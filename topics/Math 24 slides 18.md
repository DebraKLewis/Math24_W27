## Rotation matrices and purely imaginary eigenvalues

Define
$$
R(\theta) = \left [ \begin{matrix}
\cos \theta & - \sin \theta \\
\sin \theta &  \cos \theta
\end{matrix} \right ], \qquad {\rm with \ columns} \qquad 
{\mathbf r}_1(\theta) = \left [ \begin{matrix}
\cos \theta \\
\sin \theta 
\end{matrix} \right ], \qquad 
{\mathbf r}_2(\theta) = \left [ \begin{matrix}
-\sin \theta \\
\cos \theta 
\end{matrix} \right ].
$$
and
$$
 S = \left [ \begin{matrix} 0 &  -1  \\ 1 & 0 \end{matrix} \right ] = R\lp {\textstyle \frac \pi 2} \rp.
 $$
 Multiplication of a vector ${\mathbf v}$ by $R(\theta)$ is the same as counter-clockwise rotation of ${\mathbf v}$ through the angle $\theta$.
&nbsp;

$$
R'(\theta) = \left [ \begin{matrix}
- \sin \theta & - \cos \theta \\
\cos \theta &  - \sin \theta
\end{matrix} \right ].
$$

---

The first column of $R'(\theta)$ is 
$$
 \left [ \begin{matrix}
- \sin \theta  \\
\cos \theta 
\end{matrix} \right ] = 
\cos \theta \left [ \begin{matrix} 0  \\ 1 \end{matrix} \right ]  +
\sin \theta \left [ \begin{matrix} -1  \\ 0 \end{matrix} \right ]  =
\left [ \begin{matrix} 0 &  -1  \\ 1 & 0 \end{matrix} \right ] {\mathbf r}_1(\theta) = S \, {\mathbf r}_1(\theta)
$$
and the second column of $R'(\theta)$ is 
$$
\left [ \begin{matrix}
- \cos \theta  \\
-\sin \theta 
\end{matrix} \right ] = 
-\sin \theta \left [ \begin{matrix} 0  \\ 1 \end{matrix} \right ]  +
\cos \theta \left [ \begin{matrix} -1  \\ 0 \end{matrix} \right ]  =
\left [ \begin{matrix} 0 &  -1  \\ 1 & 0 \end{matrix} \right ] {\mathbf r}_2(\theta) = S \, {\mathbf r}_2(\theta),
$$
so
$$
R'(\theta) = S \, R(\theta).% \qquad {\rm for} \qquad S = \left [ \begin{matrix} 0 &  -1  \\ 1 & 0 \end{matrix} \right ] .
$$
&nbsp;
$R(\theta)$ is the solution of a matrix-valued linear differential equation!
&nbsp;
The space of $k \times n$ matrices with real entries forms a vector space, with the usual component-by-component matrix addition. Linearity makes sense in this context.

---

More generally, the fundamental solution matrix $U(t)$ can be thought of as the solution of a matrix-valued linear differential equation (not necessarily constant coefficient). 

If $U(t)$ also satisfies $U(0) = \idm n$, then the expressions for solutions of the corresponding linear system on $\R^n$ are particularly tidy.

&nbsp;
If $U(t)$ satisfies
$$
U'(t) = A(t) U(t) \qquad \text{for all } t \in \R, \sands U(0) = \idm n
$$
then for any vector ${\mathbf x}_0 \in {\mathbb R}^n$, 
$${\mathbf x}(t) = U(t) {\mathbf x}_0$$
satisfies
$$
{\mathbf x}'(t) = U'(t) {\mathbf x}_0 = A \, U(t) {\mathbf x}_0 = A \, {\mathbf x}(t) \sands {\mathbf x}(0) = {\mathbf x}_0.
$$
and ${\mathbf x}(0) = {\mathbf x}_0.$

---

## Meta-example

$$
A = \left [ \begin{matrix} 0 &  -\beta  \\  \beta & 0 \end{matrix} \right ] = \beta \, S
$$
has characteristic polynomial
$$
\chi_A(\lambda) = {\rm det}\, (A - \lambda \idm 2)
= \lambda^2 + \beta^2,
$$
with roots $\lambda = \pm \beta \, i.$
&nbsp;
$$U(t) = R(\beta \, t) \qquad \Longrightarrow \qquad
U'(t) = \beta \, R'(\beta t) = \beta  \, S\, R(\beta \, t) = A U(t).
$$
and
$$
U(0) = R(\beta \, 0) = R(0) =
\left [ \begin{matrix}
\cos 0& - \sin 0\\
\sin 0 &  \cos 0
\end{matrix} \right ] = 
\left [ \begin{matrix}
1 & 0\\
0 & 1
\end{matrix} \right ] = \idm 2.
$$

---

## Shifting eigenvalues

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda$, then for any scalar $c$,  
${\mathbf v}$ is also an eigenvector of $A_c = A - c \, I$, since
$$
A_c {\mathbf v} =(A - c \, I) {\mathbf v} = A {\mathbf v} - c \, {\mathbf v} = \lambda \, {\mathbf v} - c \, {\mathbf v} = (\lambda - c) {\mathbf v}.
$$
&nbsp;
If ${\mathbf y}(t)$ satisfies ${\mathbf y}'(t) = A_c {\mathbf y}(t)$, then the Product Rule implies that
$$
{\mathbf x}(t) = e^{c \, t} {\mathbf y}(t)
$$
satisfies
$$
\begin{align}
{\mathbf x}'(t) &= c \, e^{c \, t} {\mathbf y}(t) + e^{c \, t} {\mathbf y}'(t) \\
&=  c \, {\mathbf x}(t) + e^{c \, t} A_c {\mathbf y}(t) \\
&= (c \, I + A_c) {\mathbf x}(t) \\
&= A \, {\mathbf x}(t).
\end{align}
$$

---

### Familiar application: real eigenvalue

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda \in \R$, then ${\mathbf v}$ is also an eigenvector of 
$$A_\lambda = A - \lambda \, \idm n,$$
with eigenvalue 0, i.e. 
$$\vv \in \text{ker}\,A_\lambda.$$
&nbsp;
The constant function ${\mathbf y}(t) = {\mathbf v}$ satisfies 
$$
{\mathbf y}'(t) = A_\lambda {\mathbf y}(t) = A_\lambda {\mathbf v} = 0 \, {\mathbf v} = {\mathbf 0},
$$ 
so 
$$
{\mathbf x}(t) = e^{\lambda \, t} {\mathbf y}(t) = e^{\lambda \, t} {\mathbf v}
$$
satisfies the IVP
$$
{\mathbf x}'(t) = A \, {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf v}.
$$

----

### Meta-example with complex eigenvalues

$$
A = \left [ \begin{matrix} \alpha &  -\beta  \\  \beta & \alpha \end{matrix} \right ] = \alpha \, I + \beta \, S
$$
has characteristic polynomial
$$
\chi_A(\lambda) = {\rm det}\,( A - \lambda \, \idm 2)
= \lambda^2 - 2 \alpha \, \lambda + \alpha^2 + \beta^2,
$$
with roots $\lambda = \alpha \pm \beta \, i$.

Applying the calculations of the last few slides, we see that the solution of the IVP
$$
{\mathbf x}'(t) = A {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf x}_0
$$
is
$$
{\mathbf x}(t) = e^{\alpha \, t} R(\beta \, t) {\mathbf x}_0.
$$
&nbsp;
The initial value ${\mathbf x}_0$ is simultaneously rotated through the angle $\beta \, t$ and rescaled by $e^{\alpha \, t}$.

---

## Exploiting changes of basis

If $B$ is an invertible matrix and ${\mathbf y}(t)$ satisfies
$$
{\mathbf y}'(t) = \tilde A {\mathbf y}(t) 
$$
for some matrix $\tilde A$, then ${\mathbf x}(t) = B \, {\mathbf y}(t)$ satisfies
$$
\begin{align}
{\mathbf x}'(t) &= B {\mathbf y}'(t) \\
&=  B \tilde A {\mathbf y}(t) \\
&= B \tilde A  B^{-1} {\mathbf x}(t).
\end{align}
$$
Hence ${\mathbf x}$ is a solution of
$$
{\mathbf x}'(t) = A \, {\mathbf x}(t) \qquad 
\qquad {\rm for}\qquad \qquad A = B \tilde A B^{-1}.
$$
&nbsp;
$B$ is invertible $\Longleftrightarrow$ the columns ${\mathbf b}_1$ and ${\mathbf b}_2$ of $B$ form a basis of ${\mathbb R}^2$.

$$
{\mathbf x}(t) = B \, {\mathbf y}(t) = y_1(t) {\mathbf b}_1 + y_2(t) {\mathbf b}_2.
$$

---

If we're given a "difficult" matrix $A$, but can find a "nice" matrix $\tilde A$ and invertible matrix $B$ such that $A = B \tilde A B^{-1}$, we can find the solutions ${\mathbf y}(t)$ of
$$
{\mathbf y} ' = \tilde A \, {\mathbf y},
$$
then convert those solutions to solutions $\ {\mathbf x} = B {\mathbf y} \ {}$ of 
$${\mathbf x}' = A \, {\mathbf x}.$$

### Eigenbases

If ${\mathbf b}_1$ and ${\mathbf b}_2$ are linearly independent eigenvectors of $A$, with associated eigenvalues $\lambda_1$ and $\lambda_2$, then
$$
A =B \tilde A B^{-1} \qquad {\rm for} \qquad \tilde A =\left [ \begin{matrix} \lambda_1 &  0\\  0 & \lambda_2 \end{matrix} \right ] 
\qquad {\rm and} \qquad B = [{\mathbf b}_1 \ {\mathbf b}_2].
$$

---

Verify:
$$
AB = [A {\mathbf b}_1 \ A {\mathbf b}_2] = [\lambda_1 {\mathbf b}_1 \ \lambda_2 {\mathbf b}_2] = B \left [ \begin{matrix} \lambda_1 &  0\\  0 & \lambda_2 \end{matrix} \right ]
= B \tilde A
$$
implies 
$$
A = (AB) B^{-1} = (B \tilde A)B^{-1} .
%B \tilde A B^{-1} \qquad \Longleftrightarrow \qquad AB = B \tilde A.
$$
&nbsp;
${\mathbf y}' = \tilde A {\mathbf y}$ and ${\mathbf y}(0) = {\mathbf y}_0$ has solution
$$
{\mathbf y}(t) =\left [ \begin{matrix} e^{\lambda_1 t} &  0\\  0 & e^{\lambda_2t} \end{matrix} \right ]{\mathbf y}_0.
$$
&nbsp;
${\mathbf x}' =  A {\mathbf x}$ and ${\mathbf x}(0) = {\mathbf x}_0$ has solution
$$
{\mathbf x}(t) = B \left [ \begin{matrix} e^{\lambda_1 t} &  0\\  0 & e^{\lambda_2t} \end{matrix} \right ] B^{-1} {\mathbf x}_0.
$$

---

### Constructing "nice" bases for $2 \times 2$ matrix $A$ with complex eigenvalues

If $A$ has complex eigenvalues $\alpha \pm \beta i$, we'll work primarily with 
$$A_\alpha = A - \alpha \, \idm 2,$$
with eigenvalues $\pm \beta i$.

$$
A_\alpha^2 = A_\alpha A_\alpha = - \beta^2 \idm 2.
$$

Choose a nonzero vector ${\mathbf b}_1$, and set 
$${\mathbf b}_2 = \frac 1 \beta A_\alpha {\mathbf b}_1 \sands  
B = [{\mathbf b}_1 \ {\mathbf b}_2 ].
$$

$$
A_\alpha {\mathbf b}_2 = \frac 1 \beta A_\alpha A_\alpha {\mathbf b}_1 = \frac 1 \beta (-\beta^2) {\mathbf b}_1 = - \beta {\mathbf b}_1
$$
implies that
$$
A_\alpha B = [A_\alpha {\mathbf b}_1 \ A_\alpha {\mathbf b}_2] = [\beta {\mathbf b}_2 \ - \beta {\mathbf b}_1] = \beta \, B S,
$$
so $A_\alpha = B (\beta \, S) B^{-1}.$

---

Since 
$$
A = \alpha \idm 2 + A_\alpha = \alpha \idm 2 +B (\beta \, S) B^{-1} 
= B(\alpha \idm 2 + \beta \, S) B^{-1},
$$
our previous calculations show that the solution of the IVP
$$
{\mathbf x}'(t) = A {\mathbf x}(t) \qquad {\rm and} \qquad {\mathbf x}(0) = {\mathbf x}_0.
$$
is 
$$
{\mathbf x}(t) = U(t) \xv_0 \qquad \text{for} \qquad U(t) = e^{\alpha t} B R(\beta \, t) B^{-1}.
$$

<br/>

*Pro tip:* If an invertible $2 \times 2$ matrix $B$ has first column $\bv_1 = (1, 0)$, so does $B^{-1}$:
$$
\left [ \begin{matrix} 1  &  -\frac {b_{12}}{b_{22}}  \\  0 & \frac 1 {b_{22}} \end{matrix} \right ]
\left [ \begin{matrix} 1  &  b_{12}  \\  0 & b_{22} \end{matrix} \right ]
= \left [ \begin{matrix} 1  &  0 \\  0 & 1 \end{matrix} \right ]
\qquad \Longrightarrow \qquad
B^{-1} = \left [ \begin{matrix} 1  &  -\frac {b_{12}}{b_{22}}  \\  0 & \frac 1 {b_{22}} \end{matrix} \right ].
$$
<br/>

If an invertible $2 \times 2$ matrix $B$ has second column $\bv_2 = (0, 1)$, so does $B^{-1}$.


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
If we choose ${\mathbf b}_1 = (1, 0)$, then 
$$
{\mathbf b}_2 = \frac 1 2 A_3 {\mathbf b}_1 = \frac 1 2 \left [ \begin{matrix} -1  \\  1  \end{matrix} \right ],
$$
so
$$
B =\left [ \begin{matrix} 1  &  -\frac 1 2  \\  0 & \frac 1 2 \end{matrix} \right ] 
= \frac 1 2 \left [ \begin{matrix} 2  &  -1 \\  0 & 1 \end{matrix} \right ],
\qquad {\rm with \ inverse} \qquad
B^{-1} =\left [ \begin{matrix} 1  &  1 \\  0 & 2  \end{matrix} \right ].
$$

---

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
&nbsp;
If you expand the expression for ${\mathbf x}(t)$, you get
$$ 
{\mathbf x}(t) = \left [ \begin{array}{cc}
x_0 \lp e^{3 t} \cos (2 t)-\frac{1}{2} e^{3 t} \sin (2 t) \rp  + y_0 \lp -\frac{5}{2} e^{3 t} \sin (2 t) \rp \\
x_0 \lp \frac{1}{2} e^{3 t} \sin (2 t) \rp + y_0 \lp  \frac{1}{2} e^{3 t} \sin (2 t)+e^{3 t} \cos (2 t) \rp
\end{array} \right ],
$$
but it's usually best to stick with the factored expression for the solution.

---

### Another example  

$$
A = \left [ \begin{matrix} -1  &  2  \\  -3 & 1 \end{matrix} \right ]
$$
has eigenvalues $\lambda = \pm \sqrt{5} \, i$.

Since the real part of the complex conjugate pair of eigenvalues is 0, we work with $A_0 = A$.

If we choose ${\mathbf u}_1 = (1, 0)$, then 
$$
{\mathbf u}_2 = \frac 1 {\sqrt{5}} A_0 {\mathbf u}_1 = \frac 1 {\sqrt{5}} \left [ \begin{matrix} -1  \\  -3  \end{matrix} \right ],
$$
so
$$
B =\left [ \begin{matrix} 1  &  -\frac 1 {\sqrt{5}}  \\  0 &  -\frac 3 {\sqrt{5}}\end{matrix} \right ],
\qquad {\rm with \ inverse} \qquad
B^{-1} =\left [ \begin{matrix} 1 & -\frac{1}{3} \\
 0 & -\frac{\sqrt{5}}{3} \end{matrix} \right ].
$$

---

Since $e^{0 \, t} = 1$ for all $t$, plugging into our formula gives
$$
{\mathbf x}(t) = U(t){\mathbf x}_0 \qquad \text{for} \qquad U(t) = B R(\sqrt{5} \, t) B^{-1} 
$$
as the solution of the IVP ${\mathbf x}' = A {\mathbf x}$ and ${\mathbf x}(0) = {\mathbf x}_0$.
<br/>

If you expand the expression for $U(t)$, you get
$$ 
U(t) = \frac 1 {\sqrt{5}} \left [ \begin{matrix}
\sqrt{5} \cos \left(\sqrt{5} t\right)-\sin \left(\sqrt{5} t\right) & 2 \sin \left(\sqrt{5} t\right) \\
 -3 \sin \left(\sqrt{5} t\right) & \sin \left(\sqrt{5} t\right)+\sqrt{5} \cos \left(\sqrt{5} t\right)
   \end{matrix}
\right ].
$$


---

If  ${\mathbf b}$ is a complex eigenvector of $A$ with associated eigenvalue $\alpha + \beta i$, we can take the real or the imaginary part of ${\mathbf b}$ as our ${\mathbf b}$.

