---
marp: true
---

## A few tips for efficient calculation of eigenvectors

The standard algorithm for finding the eigenvalues and eigenvectors of a matrix can be exasperatingly time consuming to carry out, and minor arithmetic errors can lead to nightmarish miscalculations downstream.

If you can safely reduce the amount of arithmetic needed, you should.  
It's not only efficient, it's good mathematical style.

### Some new, nonstandard notation

Given a scalar $\lambda$ and a square matrix $P$, set
$$
P_\lambda = P - \lambda \, I 
$$
and let ${\mathbf p}_j(\lambda)$ denote the $j$-th column of $P_\lambda$.

${\mathbf v} \neq {\mathbf 0}$ is an eigenvector of $P$ with eigenvalue $\lambda \qquad \Longleftrightarrow \qquad P_\lambda {\mathbf v} = {\mathbf 0}$.

---

### Example:

$P =\left [ \begin{matrix} 1 &  3  \\ -1 & - 3 \end{matrix} \right ]$ and $\lambda = -2$ gives
$$
P_{-2} = P - (-2) \, I =\left [ \begin{matrix} 1 - (-2) &  3  \\ -1 & - 3 - (- 2) \end{matrix} \right ] = \left [ \begin{matrix} 3 &  3  \\ -1 & - 1 \end{matrix} \right ], 
$$
and hence 
$$
{\mathbf p}_1(-2) = \left [ \begin{matrix} 3  \\ -1 \end{matrix} \right ] = {\mathbf p}_2(-2).
$$

Same matrix $P$, but now $\lambda = 0$ gives $P_0 = P - 0 \, I = P$, and hence
$$
{\mathbf p}_1(0) = \left [ \begin{matrix} 1  \\ -1 \end{matrix} \right ]
\qquad \quad {\rm and} \qquad \quad {\mathbf p}_2(0) = \left [ \begin{matrix} 3  \\ -3 \end{matrix} \right ] = 3 \, {\mathbf p}_1(0).
$$

---

### Easy special case: eigenvectors on a coordinate axis 

Let ${\mathbf e}_j$ denote the $j$-th Euclidean basis vector, i.e. the $j$-th entry of ${\mathbf e}_j$ equals $1$ and all of the other entries are $0$.

Equivalently, ${\mathbf e}_j$ is the $j$-th column of the identity matrix $I$. 

If $A = [{\mathbf a}_1 \ {\mathbf a}_2 \ \cdots \ {\mathbf a}_n]$, then  
$$
A {\mathbf e}_j = 0 \, {\mathbf a}_1 + \cdots + 0 \, {\mathbf a}_{j - 1} + 1 \, {\mathbf a}_j + 0 \, {\mathbf a}_{j + 1} + \cdots + 0 \, {\mathbf a}_{j + 1}  + 0 \, {\mathbf a}_n = {\mathbf a}_j.
$$

If the $j$-th column ${\mathbf p}_j$ of $P$ equals $c \, {\mathbf e}_j$ for some scalar $c$, then ${\mathbf e}_j$ is an eigenvector of $P$ with eigenvalue $c$.  
$$
P {\mathbf e}_j = {\mathbf p}_j =c \, {\mathbf e}_j  .
$$

Equivalently, if ${\mathbf p}_j(\lambda) = {\mathbf 0}$, then ${\mathbf e}_j$ is an eigenvector of $P$ with eigenvalue $\lambda$.  
$$
%\begin{align}
P_\lambda {\mathbf e}_j ={\mathbf p}_j(\lambda) = {\mathbf 0}.
%&= 0 \, {\mathbf p}_1(\lambda) + \cdots + 0 \, {\mathbf p}_{j - 1}(\lambda) + 1 \, {\mathbf p}_j(\lambda) + 0 \, {\mathbf p}_{j + 1}(\lambda) + \cdots + 0 \, {\mathbf p}_{j + 1}(\lambda) \\
%&= {\mathbf z}.
%\end{align}
$$
 
---

### Examples

$$
P = \left [ \begin{matrix} 7  &  0  \\  5 & 4 \end{matrix} \right ]
$$
The second column is $(0, 4) = 4 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $P$ with eigenvalue 4.
<br/>

$$
P = \left [ \begin{matrix} 3  &  0 & 8  \\ -1 & 5 & 4 \\ 6 & 0 & -7 \end{matrix} \right ]
$$
The second column is $(0, 5, 0) = 5 \, {\mathbf e}_2$, so ${\mathbf e}_2$ is an eigenvector of $P$ with eigenvalue 5.

### Not an example!

$$
P = \left [ \begin{matrix} 3  &  2  \\  -1 & 0 \end{matrix} \right ]
$$
The second column is $(2, 0) = 2 \, {\mathbf e}_1$. 

---

### Special strategies for 2D 

In two dimensions, if $\lambda$ is an eigenvalue of $P$, then exactly one of the following is true:
- $P_\lambda$ is the zero matrix (all four entries equal 0)
- one column of $P_\lambda$ equals zero, and the other is nonzero
- both columns of $P_\lambda$ are nonzero.

A zero column $\Longrightarrow$ no computation required:
| ${\mathbf p}_1(\lambda)$| ${\mathbf p}_2(\lambda)$ | eigenvectors of $P$ with eigenvalue $\lambda$ |
| --- | --- | --- |
| ${\mathbf 0}$ | ${\mathbf 0}$ | all nonzero vectors in ${\mathbb R}^2$ |
| ${\mathbf 0}$ | nonzero | all nonzero multiples of ${\mathbf e}_1$ |
| nonzero | ${\mathbf 0}$ | all nonzero multiples of ${\mathbf e}_2$ |

---

If ${\mathbf p}_1(\lambda) \neq {\mathbf 0} \neq {\mathbf p}_2(\lambda)$, then there are constants $c$ and $\tilde c$ such that
$$ 
{\mathbf p}_1(\lambda) = c \, {\mathbf p}_2(\lambda), \qquad \quad \tilde c \, {\mathbf p}_1(\lambda) = {\mathbf p}_2(\lambda), \qquad \quad {\rm and} \qquad \quad c \, \tilde c = 1.
$$

All nonzero multiples of $(1, -c)$, and of $(-\tilde c, 1)$, are eigenvectors of $P$ with eigenvalue $\lambda$.  

You only need multiples of $(1, -c)$, or of $(-\tilde c, 1)$, not both!

*Why?*

$$
- c (-\tilde c, 1) = (c \, \tilde c, - c) = (1, -c)
$$   
and 
$$
- \tilde c (1, -c) = (- \tilde c, \tilde c \, c) = (- \tilde c, 1),
$$   
so any nonzero multiple of one is also an nonzero multiple of the other.
<br/>

---

### Example 1 (real roots)

$$
P = \left [ \begin{matrix} 1  &  2  \\  3 & 2 \end{matrix} \right ]
$$
has characteristic polynomial
$$
\lambda^2 - {\rm trace}\, P \, \lambda + {\rm det}\, P
= \lambda^2 - (1 + 2) \, \lambda + (1 \times 2 - 2 \times 3)
= \lambda^2 - 3 \, \lambda - 4,
$$
with roots
$$
\lambda = \frac {3 \pm \sqrt{3^2 - 4 \times (-4)}} 2 = \frac {3 \pm 5} 2,
\qquad {\rm i.e.} \qquad \lambda = -1, 4.
$$
<br/>

$$
P_{-1} = \left [ \begin{matrix} 1 - (-1)  &  2  \\  3 & 2 - (-1) \end{matrix} \right ]
= \left [ \begin{matrix} 2  &  2  \\  3 & 3 \end{matrix} \right ].
$$

${\mathbf p}_1(-1)$ and ${\mathbf p}_2(-1)$ are nonzero and equal, so $c = \tilde c = 1$.

Nonzero multiples of $(1, -1)$ are the eigenvectors of $P$ with eigenvalue $-1$.

---

$$
P_{4} = \left [ \begin{matrix} 1 - 4  &  2  \\  3 & 2 - 4 \end{matrix} \right ]
= \left [ \begin{matrix} -3 &  2  \\  3 & -2 \end{matrix} \right ].
$$
<br/>

${\mathbf p}_1(4)$ and ${\mathbf p}_2(4)$ are nonzero.  $\ {\mathbf p}_1(4) = - \frac 3 2 {\mathbf p}_2(4),\ {}$ so $\ c = - \frac 3 2$.

Nonzero multiples of $\left (1, \frac 3 2 \right )$ are the eigenvectors of $P$ with eigenvalue $4$.

We could just as well work with the nonzero multiples of $\left (2, 3 \right )$, since $2 \left (1, \frac 3 2 \right ) = (2, 3)$.
<br/>

The general solution of ${\mathbf x}' = P \, {\mathbf x}$ is
$$
{\mathbf x}(t) = c_1 e^{-t} (1, -1) + c_2 e^{4 t} (2, 3),
$$
and the fundamental matrix for this system is
$$
X(t)
= \left [ \begin{matrix} e^{-t} & 2e^{4 t} \\ - e^{-t} & 3e^{4 t} \end{matrix} \right ].
$$

---

### Example 2 (complex roots)

$$
P = \left [ \begin{matrix} 2  &  -5  \\  1 & 4 \end{matrix} \right ]
$$
has characteristic polynomial
$$
\chi(\lambda) = \lambda^2 - {\rm trace}\, P \, \lambda + {\rm det}\, P
= \lambda^2 - (2 + 4) \, \lambda + (2 \times 4 - (-5) \times 1)
= \lambda^2 - 6 \, \lambda + 13,
$$
with roots
$$
\lambda = \frac {6 \pm \sqrt{6^2 - 4 \times 13}} 2 = 3 \pm 2 \, i.
$$
<br/>

$$
P_{3 + 2 \, i} = \left [ \begin{matrix} 2 - (3 + 2 \, i)  &  -5  \\ 1 & 4- (3 + 2 \, i) \end{matrix} \right ]
= \left [ \begin{matrix} -1 - 2 \, i  &  -5 \\  1 & 1 - 2 \, i \end{matrix} \right ].
$$
<br/>

${\mathbf p}_1(3 + 2 \, i)$ and ${\mathbf p}_2(3 + 2 \, i)$ are nonzero, with $\ {\mathbf p}_2(3 + 2 \, i) = (1 - 2 \, i){\mathbf p}_1(3 + 2 \, i)$.  

---

Verify the scaling works for the first component, too: 
$$
- (1 + 2 \, i)(1 - 2 \, i) = -1 + (2 \, i)^2 = -1 - 4 = -5.
$$

Nonzero multiples of $(-1 + 2 \, i, 1)$ are eigenvectors of $P$ with eigenvalue $3 + 2 \, i$.

Taking the complex conjugates of both the eigenvalue and eigenvectors, we know that
nonzero multiples of $(-1 - 2 \, i, 1)$ are eigenvectors of $P$ with eigenvalue $3 - 2 \, i$.
<br/>

We can express the general solution of the *real* ${\mathbf x}' = P \, {\mathbf x}$ as
$$
{\mathbf x}(t) = {\rm Re}({\mathbf z}(t)) = \frac {{\mathbf z}(t) + \overline{{\mathbf z}(t)}} 2,
$$
for 
$$
{\mathbf z}(t) = (c_1 - c_2 i) e^{(3 + 2 \, i)t } (-1 + 2 \, i, 1).
$$

---

Note: 
$$
{\rm Re}({\mathbf z}(t)) = c_1{\rm Re} \, \left (e^{(3 + 2 \, i)t } (-1 + 2 \, i, 1) \right) 
+c_2 \, {\rm Im} \left (e^{(3 + 2 \, i)t } (-1 + 2 \, i, 1) \right).
$$
<br/>

Using Euler's formula gives
$$
{\mathbf z}(t) = (c_1 - c_2 i) e^{3 \,t }(\cos (2 \, t) + i \,\sin (2 \, t) ) (-1 + 2 \, i, 1).
$$

Expanding using $i^2 = -1$ and $i^3 = -i$, then taking the real part gives
$$
{\mathbf x}(t) = X(t)\left [ \begin{matrix} c_1  \\  c_2 \end{matrix} \right ] 
$$
for the fundamental matrix
$$
X(t)
= e^{3t}\left[
\begin{matrix}
 -2 \sin (2 t)-\cos (2 t) & 2 \cos (2 t)-\sin (2 t) \\
 \cos (2 t) & \sin (2 t)
\end{matrix}
\right ].
$$


---

## Example 3

$$
P = \left [ \begin{matrix} -1  &  2  \\  -3 & 1 \end{matrix} \right ]
$$
has characteristic polynomial
$$
\lambda^2 - {\rm trace}\, P \, \lambda + {\rm det}\, P
= \lambda^2 - (-1 + 1) \, \lambda + ((-1) \times 1 - (-3) \times 2)
= \lambda^2 + 5,
$$
with roots
$$
\lambda = \pm \sqrt{5} \, i.
$$
<br/>

$$
P_{5 \, i} = \left [ \begin{matrix} -1 - \sqrt{5} \, i  &  2  \\ -3 & 1 - \sqrt{5} \, i) \end{matrix} \right ].
$$

<br/>

${\mathbf p}_1(\sqrt{5} \, i)$ and ${\mathbf p}_2(\sqrt{5} \, i)$ are nonzero, with $\ {\mathbf p}_1(\sqrt{5} \, i) = - \frac {1 +\sqrt{5} \, i} 2 {\mathbf p}_2(\sqrt{5} \, i)$.  

---

Verify the scaling works for the second component, too: 
$$
- \frac {1 + \sqrt{5} \, i} 2 (1 - \sqrt{5} \, i) = - \frac {1 + 5} 2 = -3.
$$

Nonzero multiples of $(2, 1 + \sqrt{5} \, i)$ are eigenvectors of $P$ with eigenvalue $\sqrt{5} \, i$.
<br/>

We can express the general solution of the *real* ${\mathbf x}' = P \, {\mathbf x}$ as
$$
{\mathbf x}(t) = {\rm Re}({\mathbf z}(t)) = \frac {{\mathbf z}(t) + \overline{{\mathbf z}(t)}} 2,
$$
for 
$$
\begin{align}
{\mathbf z}(t) &= (c_1 - c_2 i) e^{\sqrt{5} \, i \, t } (2, 1 + \sqrt{5} \, i) \\
&=(c_1 - c_2 i) (\cos (\sqrt{5} t) + i \, \sin (\sqrt{5} t))(2, 1 + \sqrt{5} \, i).
\end{align}
$$

---

$$
{\mathbf x}(t) = X(t)\left [ \begin{matrix} c_1  \\  c_2 \end{matrix} \right ] 
$$
for
$$
X(t) = \left [ \begin{matrix}
2 \cos (\sqrt{5} t) &  2 \sin (\sqrt{5} t) \\
\cos (\sqrt{5} t) - \sqrt{5}\sin (\sqrt{5} t) &  \sqrt{5} \cos (\sqrt{5} t)  + \sin (\sqrt{5} t)
\end{matrix} \right ].
$$
