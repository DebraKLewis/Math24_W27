## Sinks, sources, and saddles

If all eigenvalues of $A$ are negative, $\zerov$ is called a *sink* of the system $\xv' = A \xv$.
<br>

If all eigenvalues of $A$ are positive, $\zerov$ is called a *source* of  $\xv' = A \xv$.
<br>

If some eigenvalues of $A$ are positive and all others are negative, $\zerov$ is called a *saddle* of  $\xv' = A \xv$.
<br>

Sinks are *stable*: all solutions approach $\zerov$ as $t \to \infty$. 

Sources and saddles are *unstable*: there are solutions starting arbitrarily close to $\zerov$ that move away from $\zerov$.

---

### Phase portrait example

$$A = \left [ \begin{matrix}
1 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{t} & 0 \\ 0 & e^{2t}}  \matx{x_0 \\ y_0}
= \matx{e^{t} x_0 \\ e^{2 t} y_0}. \phantom{\frac \int \int}
$$ 

![](/Images/sourceNoSideData.png){.mx-auto height= 350px}

The origin is a source.

---

### Another example

$$A = \left [ \begin{matrix}
-2 & 0 \\
0 & -1
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{-2t} & 0 \\ 0 &e^{-t}}  \matx{x_0 \\ y_0}
= \matx{e^{-2t} x_0 \\ e^{-t} y_0}. \phantom{\frac \int \int}
$$ 

![](/Images/sinkNoSideData.png){.mx-auto height= 350px}

The origin is a sink.


---

### How to figure out the qualitative behavior without graphing tools

$${\mathbf x}(t)= \matx{x(t) \\ y(t)} = \matx{ e^{\lambda_1 t} x_0 \\ e^{\lambda_2 t} y_0}.\phantom{\frac \int {\int_\int}}$$

If $x_0 \neq 0 \neq \lambda_1$, we can solve for $t$ in terms of $x$, obtaining
$$
t = \frac 1 {\lambda_1} \ln \lp \frac {x}{x_0} \rp, \phantom{\frac \int \int}
%\frac {\ln x - \ln x_0}{\lambda_1},\vspace{0.5in}
$$

and then express $y$ as a function of $x$.

$$
y(x) = y_0 e^{\frac {\lambda_2}{\lambda_1} \ln \left (\frac {x}{x_0} \right )} 
=  K\, x^{\frac {\lambda_2}{\lambda_1}}
$$
for
$$
K = y_0 \, x_0^{-\frac {\lambda_2}{\lambda_1}} .
$$

---

### First example again

$$A = \left [ \begin{matrix}
1 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{t} & 0 \\ 0 & e^{2t}}  \matx{x_0 \\ y_0}
= \matx{e^{t} x_0 \\ e^{2 t} y_0}. \phantom{\frac \int \int}
$$ 
$\lambda_1 = 1$ and $\lambda_2 = 2, \ {}$ so solving for $y$ in terms of $x$ gives
$$
y(x) = K \, x^2 \qquad \qquad {\rm if} \ x_0 \neq 0.
$$
![](/Images/sourceNoSideData.png){.mx-auto height=350px}

---

### Second example again

$$A = \left [ \begin{matrix}
-2 & 0 \\
0 & -1
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{-2t} & 0 \\ 0 &e^{-t}}  \matx{x_0 \\ y_0}
= \matx{e^{-2t} x_0 \\ e^{-t} y_0}. \phantom{\frac \int \int}
$$ 

$\lambda_1 = -2$ and $\lambda_2 = -1, \ {}$ so solving for $y$ in terms of $x$ gives
$$
y(x) = K \, x^{\frac 1 2} = K \sqrt{x} \qquad \qquad  {\rm if} \ x_0 \neq 0.
$$

![](/Images/sinkNoSideData.png){.mx-auto height=350px}

---

## Matrices typically aren't diagonal

If we change one of the off-diagonal entries in the previous example, say
$$
A = \left [ \begin{matrix}
-2 & 1 \\
0 & -1
\end{matrix} \right ],
$$  
the eigenvalues are still -2 and -1. 

The eigenvectors of $A$ with eigenvalue -2 are still nonzero multiples of $(1, 0)$, since
$$
A \matx{1 \\ 0} = 1 \ \matx{-2 \\ 0} + 0 \matx{1 \\ - 1} = \matx{-2 \\ 0} = - 2 \matx{1 \\ 0},
$$
but now
$$
A \matx{0 \\ 1} = 0 \ \matx{-2 \\ 0} + 1 \matx{1 \\ - 1} = \matx{1 \\ - 1} \neq c \, \matx{0 \\ 1} \qquad \text{for any } c \in \R .
$$

---

We ***do*** have
$$
A \matx{1 \\ 1} = A \matx{1 \\ 0} + A \matx{0 \\ 1} = \matx{-2 \\ 0} + \matx{1 \\ - 1} = - \matx{1 \\ 1},
$$
so nonzero scalar multiples of $(1, 1)$ are eigenvectors of $A$ with eigenvalue $-1$.

![](/Images/tiltedSinkNSD.png){.mx-auto height=350px}

---

### Another example

$$
A = \left [ \begin{matrix}
5 & -4 \\
4 & -5
\end{matrix} \right ] 
\qquad \text{has} \qquad
\chi_A(\lambda) = \lambda^2 - 9 = (\lambda + 3)(\lambda - 3).
$$ 

The eigenvectors of $A$ with eigenvalue -3 are nonzero multiples of (1, 2).
The eigenvectors of $A$ with eigenvalue 3 are nonzero multiples of (2, 1). 

![](/Images/tiltedSaddleBNSD.png){.mx-auto height=350px}

---

## Linear ODEs on the vector space of $n \times n$ matrices

The fundamental solution matrix $U(t)$ of $\ \xv' = A \, \xv \ {}$ can be thought of as the solution of a matrix-valued linear differential equation. 
&nbsp;

***Very convenient IVP:*** If $U(t)$ satisfies
$$
U'(t) = A(t) U(t) \qquad \text{for all } t \in \R, \sands U(0) = \idm n
$$
then for any vector $\xv_0 \in \R^n$, 
$$\xv(t) = U(t)\xv_0$$
satisfies
$$
{\mathbf x}'(t) = U'(t) {\mathbf x}_0 = A \, U(t) {\mathbf x}_0 = A \, {\mathbf x}(t) \sands {\mathbf x}(0) = {\mathbf x}_0.
$$

---

## Rotation matrices and purely imaginary eigenvalues

Define
$$
R(\theta) := \left [ \begin{matrix}
\cos \theta & - \sin \theta \\
\sin \theta &  \cos \theta
\end{matrix} \right ], 
$$
with columns
$$
{\mathbf r}_1(\theta) := \matx{\cos \theta \\ \sin \theta}
\sands 
{\mathbf r}_2(\theta) := \matx{-\sin \theta \\ \cos \theta}, 
$$
<br>

 Multiplication of a vector ${\mathbf v}$ by $R(\theta)$ is the same as counter-clockwise rotation of ${\mathbf v}$ through the angle $\theta$.
<br>

---

If we set 
$$
 S := \matx{ 0 &  -1  \\ 1 & 0}  = R\lp {\textstyle \frac \pi 2} \rp,
 $$
then
$$
{\mathbf r}_1'(\theta) = \matx{- \sin \theta  \\ \cos \theta}  = 
\cos \theta \matx{ 0  \\ 1 } +
\sin \theta \matx{ -1  \\ 0 } 
= S \, {\mathbf r}_1(\theta)
$$
and 
$$
{\mathbf r}_2'(\theta) = \matx{ - \cos \theta  \\ -\sin \theta} = 
-\sin \theta \matx{0  \\ 1 }  +
\cos \theta \matx{ -1  \\ 0 }  =
S \, {\mathbf r}_2(\theta),
$$
so
$$
R' = S \, R.% \qquad {\rm for} \qquad S = \left [ \begin{matrix} 0 &  -1  \\ 1 & 0 \end{matrix} \right ] .
$$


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

### What about eigenvalues with nonzero real and imaginary parts?

We now worked with matrices with (distinct) real roots and with purely imaginary roots. 

We can combine our results for those situations to determine the solutions of 2D constant coefficient linear ODEs
$$
\xv' = A \xv
$$
when $A$ has complex conjugate eigenvalues 
$$\alpha + \beta \, i \sands \alpha - \beta \, i$$ 
for some $\alpha, \beta \in \R$.
<br>

***Important:*** If a matrix $A$ has real entries, any complex eigenvalues must appear in complex conjugate pairs.

---

## Shifting eigenvalues

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda$, then for any scalar $c$,  
${\mathbf v}$ is also an eigenvector of $A_c = A - c \, \idm 2$, since
$$
\begin{align}
A_c {\mathbf v} &=(A - c \, \idm 2) {\mathbf v} \\
&= A {\mathbf v} - c \, {\mathbf v} \\
&= \lambda \, {\mathbf v} - c \, {\mathbf v} \\
&= (\lambda - c) {\mathbf v}.
\end{align}
$$

Solutions of the ODE
$$
\yv' = A_c \yv
$$
determined by the shifted matrix $A_c$ are related to the solutions of the original ODE 
$\xv' = A \xv$ by a time-dependent rescaling.

---

If ${\mathbf y}(t)$ satisfies 
$${\mathbf y}' = A_c {\mathbf y},$$
then the Product Rule implies that
$$
{\mathbf x}(t) = e^{c \, t} {\mathbf y}(t)
$$
satisfies
$$
\begin{align}
{\mathbf x}'(t) &= c \, e^{c \, t} {\mathbf y}(t) + e^{c \, t} {\mathbf y}'(t) \\
&=  c \, {\mathbf x}(t) + e^{c \, t} A_c {\mathbf y}(t) \\
&= (c \, \idm 2 + A_c) {\mathbf x}(t) \\
&= (c \, \idm 2 + (A - c \, \idm 2)){\mathbf x}(t) \\
&= A \, {\mathbf x}(t).
\end{align}
$$

***Strategy:*** Choose a $c$ such that $A_c$ is a convenient matrix to work with!

---

### Familiar application: real eigenvalue

If ${\mathbf v}$ is an eigenvector of $A$ with associated eigenvalue $\lambda \in \R$, then ${\mathbf v}$ is also an eigenvector of 
$$A_\lambda = A - \lambda \, \idm n,$$
with eigenvalue 0, i.e. $\ \vv \in \text{ker}\,A_\lambda.$

The constant function ${\mathbf y}(t) = {\mathbf v}$ satisfies 
$$
{\mathbf y}'(t) = A_\lambda {\mathbf y}(t) = A_\lambda {\mathbf v} = 0 \, {\mathbf v} = {\mathbf 0},
$$ 
so 
$$
{\mathbf x}(t) = e^{\lambda \, t} {\mathbf y}(t) = e^{\lambda \, t} {\mathbf v}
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

![](/Images/spiralSinkNSD.png){.mx-auto height=350px} 

![](/Images/spiralSourceNSD.png){.mx-auto height=350px}
