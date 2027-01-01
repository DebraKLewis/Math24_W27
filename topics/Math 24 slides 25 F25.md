## A nonlinear 2D system that we can solve exactly!

We can solve the system 
$$
\begin{align}
x' &= f_1(x, y) = - x \\
y' &= f_2(x, y) = y - x^2 
\end{align}
$$
using techniques for 1D ODEs.
<br>

This system is *partially decoupled*. 

$x'$ doesn't depend on $y$, so we can first solve for $x$, treating $y$ as a parameter, then 
use those expressions to construct a family of nonautonomous ODEs for $y$.

$$
x' = - x \qquad \quad {\rm has\  solutions } \quad \qquad x(t; x_0) := x_0 e^{-t}.\phantom{\int^T}
$$
<br>

---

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
y' - y = - x_0^2 e^{-2t},
$$

with a particular solution 
$$y_p(t; x_0) := \frac {x_0^2} 3 e^{-2t} = \frac {x(t; x_0)^2} 3$$ 
and general solution 
$$y(t; x_0) = C e^t + y_p(t; x_0).$$

---

$$
\begin{align}
{\mathbf x}(t)
 &= \left [ \begin{matrix} 
x_0 e^{-t} \\
C \, e^t + \tfrac {x_0^2} 3 e^{-2t}
\end{matrix} \right ] 
.
\end{align}
$$

$C > 0$. The solution lies above the graph of $g$, and approaches the $y$-axis, heading up.

$C = 0$. The solution moves along the graph of ${\displaystyle g(x) = \tfrac {x^2} 3}$ towards $(0, 0)$. 

$C < 0$. The solution lies below the graph of $g$, and approaches the $y$-axis, heading down.

![](/Images/nonlinPP.png){.mx-auto height=275}

---

To satisfy initial conditions $x(0) = x_0$ and $y(0) = y_0$, we need $C$ such that 
$$
\begin{align}
y_0 &= y(0; x_0) \\
&= C e^0 + y_p(0; x_0) \\
&= C + {\textstyle \frac {x_0^2} 3},
\end{align}
$$ 
so $\ C = y_0 - \tfrac {x_0^2} 3.\ {}$ 

Regrouping terms
$$
\begin{align}
{\mathbf x}(t)
% &= \left [ \begin{matrix} 
%x_0 e^{-t} \\
%(y_0 - \frac {x_0^2} 3)e^t + \frac {x_0^2} 3 e^{-2t}
%\end{matrix} \right ] \\
&= \left [ \begin{matrix} 
x_0 e^{-t} \\
y_0 e^t + \frac {x_0^2} 3 (e^{-2t} - e^t)
\end{matrix} \right ].
\end{align}
$$


---

### Apply our techniques for less cooperative nonlinear planar systems

$$
\begin{align}
x' &= f_1(x, y) = - x \\
y' &= f_2(x, y) = y - x^2 
\end{align}
$$
has $\ x$-nullcline: $0 = f_1(x, y) = -x  \quad \Longleftrightarrow x = 0$.

and $\ y$-nullcline: $0 = f_2(x, y) = y - x^2  \quad \Longleftrightarrow y = x^2$.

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
<br>

$(0, 0)$ is a saddle, with eigenvalues $- 1$ and $1$, and eigenvectors on the coordinate axes.

---

***Nonlinear change of coordinates***

If we set ${\displaystyle \ \tilde y := y - \tfrac {x^2} 3},\ {}$  then 
$$
\begin{align}
\tilde y' &= y' + {\textstyle \frac 2 3}x \, x' \\
&= y - x^2 - {\textstyle \tfrac 2 3} x \,(-x) \\
&= y - \tfrac {x^2} 3 \\
&= \tilde y.
\end{align}
$$
<br>

In the coordinates $(x, \tilde y)$, the system of ODEs "decouples" into
$$
x' = - x \qquad \qquad {\rm and} \qquad \qquad \tilde y' = \tilde y,
$$
with solutions
$$x(t) = x_0 e^{-t} \sands \tilde y(t) = \tilde y_0 e^t.
$$
<br>

---

![](/Images/nonlinChangeCoordsPP.png){.mx-auto height=550}

---

Since $\ y(t) =\tilde y(t) - \tfrac {x(t)^2} 3$, we can construct the solutions of the original system from those for the decoupled system.

*Observation:* If $\tilde {\mathbf x} = (x, \tilde y)$, then
$$
\tilde {\mathbf x}
= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]\tilde {\mathbf x}
= D{\mathbf f}(0, 0)\,  \tilde {\mathbf x}.
$$
<br>

***Warning!***

Finding 'nice' coordinates is typically *much* harder for nonlinear systems than for linear ones! We typically only invest the effort if we'll be working a lot with the system.

This system had only one equilibrium! In general, 'nice' coordinates only look nice near a particular equilibrium and look awful everywhere else.

---

## Some anatomical transformations

 ![](/Images/fish1.png){.mx-auto height=550}

---
 
 ![](/Images/fish2.png){.mx-auto height=550}

 <sup>*On Growth and Form*, D'Arcy Wentworth Thompson</sup>

---

![](/Images/zebra.png){.mx-auto height=550}

 <sup>*Mathematical Biology*, James Murray</sup>
 
---

![](/Images/forelimbs_comp.png){.mx-auto height=265} 
![](/Images/sock_comp.png){.mx-auto height=265}

![](/Images/sloth_comp.png){.mx-auto height=170} ![](/Images/kangaroo_comp.png){.mx-auto height=170} ![](/Images/dachshund_sea_lion.png){.mx-auto height=170}
 
<sup>*Chuck Amuck*, Chuck Jones</sup>


---

## An example with infinitely many equilibria

$$
\begin{align}
x' &= f_1(x, y) = y - \tfrac x 2 \\
y' &= f_2(x, y) = \sin x
\end{align}
$$
<br/>

$x$-nullcline: $0 = f_1(x, y) = y - \frac x 2 \qquad \Longleftrightarrow \qquad y = \frac x 2$.
$$ 
x{\rm -nullcline} = \{ \left ( x, {\textstyle \frac x 2} \right ): x \in {\mathbb R} \}
$$
<br/>

$y$-nullcline: $0 = f_2(x, y) = \sin x \qquad \Longleftrightarrow \qquad x = k \, \pi\ {}$ for $\ k \in {\mathbb Z}$. 
$$ 
y{\rm -nullcline} = \{ \left ( k \, \pi, y \right ): k \in {\mathbb Z}, y \in {\mathbb R} \}
$$
<br/>

Equilibria: $\{ \left ( k \, \pi, {\textstyle \frac {k \, \pi} 2} \right ): k \in {\mathbb Z}\}$

---

$$
D{\mathbf f}({\mathbf x}_0) 
= \left [ \begin{matrix} 
\frac {\partial f_1}{\partial x}({\mathbf x}_0) &  \frac {\partial f_1}{\partial y}({\mathbf x}_0) \\
\frac {\partial f_2}{\partial x}({\mathbf x}_0) &  \frac {\partial f_2}{\partial y}({\mathbf x}_0) \\
\end{matrix} \right ]
= \left [ \begin{matrix} 
- \frac 1 2 & 1 \\
\cos x_0 & 0
\end{matrix} \right ].
$$

with
$$
%D{\mathbf f}\left ( k \, \pi, {\textstyle \frac {k \, \pi} 2} \right )
%= \left [ \begin{matrix} 
%- \frac 1 2 & 1 \\
%\pm 1 & 0
%\end{matrix} \right ],
%\qquad {\rm with} \qquad  
\text{trace} = - \tfrac 1 2 \sands
{\rm det}  =  -\cos x_0 = \left \{ \begin{align} 1 & \qquad k \ {\rm odd} \\
-1  & \qquad k \ {\rm even}
\end{align} \right . 
$$

![](/Images/traceDetPlaneCropped.png){.mx-auto height=300}

---

$\left ( k \, \pi, {\textstyle \frac {k \, \pi} 2} \right )$ is a saddle if $k$ is even and a spiral sink if $k$ is odd.

How do the non-equilibrium trajectories fit together in the plane?

Let's first look near the origin:

![](/Images/saddleSinkCloseUp.png){.mx-auto height=350} 

![h:](/Images/saddleSinkCloseUpMoreTrajs.png){.mx-auto height=350} 

---

The "outbound" arms of the saddle at the origin are tangent to the eigenvectors of $D{\mathbf f}(0, 0)$ with the positive eigenvalue.

![](/Images/saddleSinkCloseUpBelow.png){.mx-auto height=350} 

![](/Images/saddleSinkCloseUpAbove.png){.mx-auto height=350} 

Trajectories below the outbound arms are pulled into the spiral sink on the left.
Trajectories above those arms are pulled into the spiral sink on the right.

---

If we zoom out a little, the pattern repeats, with alternating saddles and spiral sinks:

![](/Images/saddleSinkMediumRange.png){.mx-auto height=300}
![](/Images/saddleSinkMediumBand.png){.mx-auto height=300}

All trajectories except two special trajectories per saddle approach one of the spiral sources as $t \to \infty$. 

Those special trajectories are tangent to the eigenvectors associated to the negative eigenvalue of the saddle.

---

The pattern repeats along the line of slope $\frac 1 2$ through the origin:
<br/>


![](/Images/saddleSinkWideView.png){.mx-auto height=450} 

---

### A family of nonlinear examples: a saddle-node bifurcation

We'll describe this example using polar coordinates.

Since polar coordinates aren't defined at the origin, we'll separately specify that the origin is an equilibrium. 

$$
\xv = \matx{r \, \cos \theta \\ r \, \sin \theta} = r \, R(\theta) \ev_1.
$$

Recall that 
$$
R'(\theta)= S R(\theta), \qquad \text{for} \qquad S = \matx{0 & -1 \\ 1 & 0}.
$$
Hence
$$
\xv'  = (r' \, R(\theta)  + r \, \theta' R'(\theta)) \ev_1
= \lp \tfrac{r'} r + \theta' S \rp \xv.
$$

---

$\xv \neq (0, 0)$ is an equilibrium $\quad \Longleftrightarrow \quad r' = \theta' = 0$. 
<br>

Consider the family of ODEs
$$
r' = r \lp 1 - r^2 \rp  \sands
\theta' = \sin^2 \theta - c.
$$

This $(r, \theta)$ system is decoupled.

The corrsponding system  in Euclidean coordinates is ***not*** decoupled.
<br>

$c < 0 \qquad \quad\theta' > 0$, so there are no nontrivial equilibria.

$0 \leq c \leq  1 \quad \, \theta' = 0\quad \Longleftrightarrow \quad \sin^2 \theta = c. \ {}$ 
$\qquad \qquad \quad{}$ Two nontrivial equilibria when $c = 0$ or $1$; four otherwise.

$c > 1 \qquad \quad\theta' < 0$, so there are no nontrivial equilibria.

---

Any nontrivial equilibria have radial coordinate $1$, since $r > 0$

![](/Images/saddle_node_example_trimmed.png){.mx-auto height=375}

$$0 < c < 1 \qquad \qquad \qquad  \qquad c = 0 \qquad \qquad \qquad \qquad \quad c < 0$$
