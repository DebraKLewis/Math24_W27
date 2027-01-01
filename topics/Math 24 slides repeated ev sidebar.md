---
marp: true
paginate: true
---

## Repeated eigenvalues

$\newcommand{\R}{\mathbb{R}}
\newcommand{\av}{\mathbf{a}}
\newcommand{\bv}{\mathbf{b}}
\newcommand{\fv}{\mathbf{f}}
\newcommand{\gv}{\mathbf{g}}
\newcommand{\xv}{\mathbf{x}}
\newcommand{\yv}{\mathbf{y}}
\newcommand{\uv}{\mathbf{u}}
\newcommand{\vv}{\mathbf{v}}
\newcommand{\wv}{\mathbf{w}}
\newcommand{\zv}{\mathbf{z}}
\newcommand{\zerov}{\mathbf{0}}
\newcommand{\zerom}{\mathbb{0}}
\newcommand{\id}{\text{\rm Id}}
\newcommand{\idm}[1]{{\mathbb 1}_{\!#1}}
\newcommand{\sands}{\qquad \text{and}\qquad}
\newcommand{\smallfrac}[2]{{\textstyle {#1 \over #2}}}
\newcommand{\ddt}[1]{\smallfrac {d #1 }{d t}}
\newcommand{\lp}{\left (}
\newcommand{\rp}{\right )}
\newcommand{\lsb}{\left [}
\newcommand{\rsb}{\right ]}
\newcommand{\matx}[1]{\lsb \begin{matrix} #1 \end{matrix} \rsb}
$If the characteristic polynomial of $A$ has a repeated root, we *may* need to augment our recipe for finding the solutions of the IVP 

$$
{\mathbf x}' = A {\mathbf x} \sands {\mathbf x}(0) = {\mathbf x}_0.
$$ 

Fortunately, in the 2D setting, there are only two "pigeonholes" for repeated eigenvalues:
- $A = \lambda \, \idm 2$ for some scalar $\lambda$.
- $A \neq \lambda \, \idm 2$ for any scalar $\lambda$.

If $A = \lambda \, \idm 2$, our general strategy of shifting $A$ by $\lambda \, \idm 2$ yields the zero matrix $\zerom$.

The solutions of $\ \xv' = \zerom \xv = \zerov\ {}$ are the constant functions, so our shift recipe yields
$$
A = \lambda \, \idm 2 \qquad \Longrightarrow \qquad {\mathbf x}(t) = e^{\lambda t} {\mathbf x}_0.
$$ 

The case $A \neq \lambda \, \idm 2$ is trickier.

---

## Meta-examples

If $\ A = N := \left [ \begin{matrix}
0 & 1 \\
0 & 0
\end{matrix} \right ],\ {}$ then $\ {\mathbf x}(t) = (\idm 2 + t \, N) {\mathbf x}_0,\ {}$ i.e.
$$
\left [ \begin{matrix}
x(t) \\ y(t)
\end{matrix} \right ] 
= \left [ \begin{matrix}
1 & t \\
0 & 1
\end{matrix} \right ] 
\left [ \begin{matrix}
x_0 \\ y_0
\end{matrix} \right ]
= \left [ \begin{matrix}
x_0 + t \, y_0 \\ y_0
\end{matrix} \right ].
$$

***Verify:***

$$
\left [ \begin{matrix}
x'(t) \\ y'(t)
\end{matrix} \right ] 
= \frac {d \ }{dt} \left [ \begin{matrix}
x_0 + t \, y_0 \\ y_0
\end{matrix} \right ]
=  \left [ \begin{matrix}
y_0 \\ 0
\end{matrix} \right ]
= \left [ \begin{matrix}
0 & 1 \\
0 & 0
\end{matrix} \right ] 
\left [ \begin{matrix}
x_0 \\ y_0
\end{matrix} \right ].
$$

### Case $\lambda \neq 0\, {}$:

$$\begin{align}
\ A= \left [ \begin{matrix}
\lambda & 1 \\
0 & \lambda
\end{matrix} \right ] = \lambda \, \idm 2 + N 
&\qquad \Longrightarrow \qquad 
A - \lambda \, \idm 2 = N \\
&\qquad \Longrightarrow \qquad 
{\mathbf x}(t) = e^{\lambda t} (\idm 2 + t \,N) {\mathbf x}_0.
\end{align}
$$

---

![h:100](Images/tallBlankSpace.png)![h:400](Images/negativeRepeatedEV.png) ![h:200](Images/tallBlankSpace.png)   ![h:400](Images/positiveRepeatedEV.png)

$$ \lambda < 0 \qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad \lambda > 0 $$
&nbsp;
Phase portraits for these situations have only one invariant line. 

2D phase portraits for sinks and sources with *distinct* eigenvalues have two invariant lines.

---

This recipe always works for a 2 x 2 real matrix with a repeated eigenvalue:  

If $A$ has the repeated eigenvalue $\lambda$, then 
$$
{\mathbf x}(t) = e^{\lambda t} (\idm 2 + t \, (A - \lambda \, \idm 2)) {\mathbf x}_0.
$$
is the solution of the IVP $\ {\mathbf x}' = A {\mathbf x}\ {}$ and $\ {\mathbf x}(0) = {\mathbf x}_0$.

### Example

$A = \left [ \begin{matrix}
3 & -1 \\
1 & 5
\end{matrix} \right ]\ \ {}
$ has characteristic polynomial 
$$\lambda^2 - 8 \lambda + 16 = (\lambda - 4)^2,
$$
so $A$ has the repeated eigenvalue 4. 
&nbsp;
We need to use the appropriate recipe to concoct the solutions.

$A$ is not a rescaling of $\idm 2$, so...

---

$$
\begin{align}
{\mathbf x}(t) &= e^{4 t} (\idm 2 + t \, (A - 4 \, \idm 2)) {\mathbf x}_0 \\
&= e^{4 t} \left [ \begin{matrix}
1 - t & -t \\
t & 1 + t
\end{matrix} \right ] \left [ \begin{matrix} x_0 \\ y_0
\end{matrix} \right ].
\end{align}
$$
&nbsp;
![h:300](Images/blank.png) ![h:400](Images/repeatedEVExample.png)