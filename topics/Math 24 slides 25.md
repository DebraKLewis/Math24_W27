## Playful deformations

Chuck Jones' approach to comparative anatomy: 

![](/Images/forelimbs_comp.png){.mx-auto width=275}

![](/Images/sock_comp.png){.mx-auto width=275}

---

![](/Images/sloth_comp.png){.mx-auto width=175} ![](/Images/kangaroo_comp.png){.mx-auto width=175} ![](/Images/dachshund_sea_lion.png){.mx-auto width=175}

---

### Recap

$$
\begin{align}
x' &= f_1(x, y) = - x \\
y' &= f_2(x, y) = y - x^2 
\end{align}
$$
has solutions
$$
x(t) = x(t; x_0) = x_0 e^{-t} \qquad \text{and} \qquad y(t; x_0) = C e^t + \frac {x(t; x_0)^2} 3.
$$

$$
y_0 = y(0; x_0) = C + \frac {x_0^2} 3\qquad \Longleftrightarrow \qquad C = y_0 - \frac {x_0^2} 3.
$$

- $C = 0$. The solution moves along the graph of ${\displaystyle g(x) = \frac {x^2} 3}$ towards $(0, 0)$. 
- $C > 0$. The solution lies above the graph of $g$, and approaches the $y$-axis, moving upward.
- $C < 0$. The solution lies below the graph of $g$, and approaches the $y$-axis, moving downward.

---

***Nonlinear change of coordinates***

![](/Images/nonlinChangeCoordsPP.png){.mx-auto width=600}

---

If we set ${\displaystyle \ \tilde y = y - \frac {x^2} 3},\ {}$  then 
$$
\tilde y' = y' + {\textstyle \frac 2 3}x \, x' = y - x^2 - {\textstyle \frac 2 3} x \,(-x) = y - \frac {x^2} 3 = \tilde y.
$$
In the coordinates $(x, \tilde y)$, the system of ODEs "decouples" into
$$
x' = - x \qquad \qquad {\rm and} \qquad \qquad \tilde y' = \tilde y.
$$
If $\tilde {\mathbf x} = (x, \tilde y)$, then
$$
\tilde {\mathbf x}
= \left [ \begin{matrix} 
-1 & 0 \\
0 & 1
\end{matrix} \right ]\tilde {\mathbf x}
= D{\mathbf f}(0, 0)\,  \tilde {\mathbf x}.
$$
Finding 'nice' coordinates is typically *much* harder for nonlinear systems than for linear ones! We typically only invest the effort if we'll be working a lot with the system.

This system had only one equilibrium - in general, 'nice' coordinates only look nice near a particular equilibrium and look awful everywhere else.

---

## Fitting it all together: an example with infinitely many equilibria

$$
\begin{align}
x' &= f_1(x, y) = y - \frac x 2 \\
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
<br/>

with trace $=  - \frac 1 2$ and determinant 

$$
%D{\mathbf f}\left ( k \, \pi, {\textstyle \frac {k \, \pi} 2} \right )
%= \left [ \begin{matrix} 
%- \frac 1 2 & 1 \\
%\pm 1 & 0
%\end{matrix} \right ],
%\qquad {\rm with} \qquad  
{\rm det}  =  -\cos x_0 = \left \{ \begin{align} 1 & \qquad k \ {\rm odd} \\
-1  & \qquad k \ {\rm even}
\end{align} \right . 
$$

![](/Images/traceDetPlaneCropped.png){.mx-auto width=300}

---

$\left ( k \, \pi, {\textstyle \frac {k \, \pi} 2} \right )$ is a saddle if $k$ is even and a spiral sink if $k$ is odd.

How do the non-equilibrium trajectories fit together in the plane?

Let's first look near the origin:

![](/Images/saddleSinkCloseUp.png){.mx-auto width=400}  
![](/Images/saddleSinkCloseUpMoreTrajs.png){.mx-auto width=400}

---

The "outbound" arms of the saddle at the origin are tangent to the eigenvectors of $D{\mathbf f}(0, 0)$ with the positive eigenvalue.

![](/Images/saddleSinkCloseUpBelow.png){.mx-auto width=400}
![](/Images/saddleSinkCloseUpAbove.png){.mx-auto width=400} 

Trajectories below the outbound arms are pulled into the spiral sink on the left.
Trajectories above those arms are pulled into the spiral sink on the right.

---

If we zoom out a little, the pattern repeats, with alternating saddles and spiral sinks:

![](/Images/saddleSinkMediumRange.png){.mx-auto width=350} 
![](/Images/saddleSinkMediumBand.png){.mx-auto width=350}

All trajectories except two special trajectories per saddle approach one of the spiral sources as $t \to \infty$. 

Those special trajectories are tangent to the eigenvectors associated to the negative eigenvalue of the saddle.

---

The pattern repeats along the line of slope $\frac 1 2$ through the origin:
<br/>

![](/Images/saddleSinkWideView.png){.mx-auto width=500}

---

### A family of nonlinear examples: a saddle-node bifurcation

![](/Images/saddleNodeExampleEqs.png){.mx-auto width=200}

![](/Images/saddleNodeExamplePlots.png){.mx-auto width=200}

