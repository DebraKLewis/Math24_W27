---
marp: true
---

## Using eigenvectors to solve constant coefficient linear systems of ODEs

In the second example discussed in Wednesday's (prerecorded) lecture, we solved a system of linear ODEs one component at a time.

That example involved an *upper triangular matrix* 
$$
P(t) =\left [ \begin{matrix} 7  &  t^{-3}  \\  0 & \frac 3 t  \end{matrix} \right ].
$$

We will now develop an more general technique that uses eigenvalue-eigenvector pairs to identify 1D subsystems hidden (or not) within a multidimensional system.

We'll restrict our attention (for now) to homogeneous systems with a constant coefficient matrix $P$ with real entries.

---

$\lambda$ is called an *eigenvalue* of a matrix $P$ with eigenvector ${\mathbf v}$ if $\ P {\mathbf v} = \lambda \ {\mathbf v}\ {}$ and $\ {\mathbf v} \neq {\mathbf 0}$.

We really should say that $\lambda$ is an eigenvalue of the linear map "multiply by $P$", but it's traditional to just say "eigenvalue of $P$". 

If $\lambda$ is an eigenvalue of $P$ with eigenvector ${\mathbf v}$, then the vector-valued function ${\mathbf x}(t) = e^{\lambda \, t} {\mathbf v}$ is the unique solution of the IVP
$$
{\mathbf x}' = P {\mathbf x} \qquad \qquad {\rm and} \qquad \qquad {\mathbf x}(0) = {\mathbf v},
$$
since
$$
{\mathbf x}'(t) = \frac {d \ }{dt}e^{\lambda \, t} {\mathbf v} = \lambda \, e^{\lambda \, t} {\mathbf v} = e^{\lambda \, t} (\lambda \, {\mathbf v})= e^{\lambda \, t} (P \, {\mathbf v}) = P {\mathbf x}.
$$
We now know how to solve IVPs ${\mathbf x}' = P {\mathbf x}$ for which the initial conditions are eigenvectors of $P$ with real eigenvalues.

---

### What about IVPs with more general initial conditions? 

If $\lambda_j$ is an eigenvalue of $P$ with eigenvector ${\mathbf v}_j$ for $j = 1, \ldots, k$, then for any constants $c_1, \ldots, c_k$, the unique solution of the IVP
$$
{\mathbf x}' = P {\mathbf x} \qquad \qquad {\rm and} \qquad \qquad {\mathbf x}(0) = c_1 {\mathbf v}_1 + \cdots c_k {\mathbf v}_k
$$
is 
$$
{\mathbf x}(t) = c_1 e^{\lambda_1 \, t} {\mathbf v}_1 + \cdots + c_k e^{\lambda_k \, t} {\mathbf v}_k,
$$ 
since linearity of differentiation and of matrix multiplication imply that
$$
\begin{align}
{\mathbf x}'(t) &= c_1 \left (\frac {d \ }{dt} e^{\lambda_1 \, t} {\mathbf v}_1 \right ) + \cdots + c_k \left (\frac {d \ }{dt}e^{\lambda_k \, t} {\mathbf v}_k \right )\\
&= c_1 \left (P e^{\lambda_1 \, t} {\mathbf v}_1 \right ) + \cdots + c_k \left (P e^{\lambda_k \, t} {\mathbf v}_k \right )\\
&= P \left ( c_1 e^{\lambda_1 \, t} {\mathbf v}_1  + \cdots + c_k  e^{\lambda_k \, t} {\mathbf v}_k \right )\\
&= P {\mathbf x}(t).
\end{align}
$$ 

---

### Meta-example
If $P$ is a diagonal matrix
$$
P =\left [ \begin{matrix} r_1  &  0  \\  0 & r_2 \end{matrix} \right ],
$$
then 
$$
P \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ] =
\left [ \begin{matrix} r_1  &  0  \\  0 & r_2 \end{matrix} \right ] \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ]
= v_1 \,  \left [ \begin{matrix} r_1  \\  0  \end{matrix} \right ] 
+ 0 \, \left [ \begin{matrix} 0 \\ r_2  \end{matrix} \right ] = r_1\ \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ] 
$$
implies that for any $v_1 \neq 0$, $(v_1, 0)$ is an eigenvector of $P$ with eigenvalue $r_1$. 

Hence 
$$ 
{\mathbf x}(t) = e^{r_1 t} (v_1, 0) = (e^{r_1 t} v_1, 0)
$$
is the unique solution of ${\mathbf x}' = P \, {\mathbf x}$ and ${\mathbf x}(0) = (v_1, 0)$.

---

Analogously,
$$
P \left [ \begin{matrix} 0 \\ v_2 \end{matrix} \right ] =
\left [ \begin{matrix} r_1  &  0  \\  0 & r_2 \end{matrix} \right ] \left [ \begin{matrix} 0 \\ v_2 \end{matrix} \right ] = 
 0 \, \left [ \begin{matrix} r_1  \\  0  \end{matrix} \right ] 
+ v_2 \, \left [ \begin{matrix} 0 \\ r_2  \end{matrix} \right ] = r_2\ \left [ \begin{matrix} 0 \\ v_2  \end{matrix} \right ] 
$$
implies that for any $v_2 \neq 0$, $(0, v_2)$ is an eigenvector of $P$ with eigenvalue $r_2$. 

Hence 
$$ 
{\mathbf x}(t) = e^{r_2 t} (0, v_2) = (0, e^{r_2 t} v_2)
$$
is the unique solution of ${\mathbf x}' = P \, {\mathbf x}$ and ${\mathbf x}(0) = (0, v_2)$.

Combining these solutions, we see that the IVP 
$$
{\mathbf x}' = P \, {\mathbf x} \qquad \quad {\rm and} \qquad \quad {\mathbf x}(0) = (v_1, v_2) = (v_1, 0) + (0, v_2)
$$
has the unique solution
$$
{\mathbf x}(t) = (e^{r_1 t} v_1, 0) + (0, e^{r_2 t} v_2) =(e^{r_1 t} v_1,e^{r_2 t} v_2).
$$

---

### Another meta-example

If $P$ is an upper triangular matrix
$$
P =\left [ \begin{matrix} a  &  b  \\  0 & d \end{matrix} \right ],
$$
then 
$$
P \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ] =
\left [ \begin{matrix} a  &  b  \\  0 & d \end{matrix} \right ] \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ]
= v_1 \,  \left [ \begin{matrix} a  \\  0  \end{matrix} \right ] 
+ 0 \, \left [ \begin{matrix} b \\ d  \end{matrix} \right ] = a \, \left [ \begin{matrix} v_1  \\  0  \end{matrix} \right ] 
$$
implies that for any $v_1 \neq 0$, $(v_1, 0)$ is an eigenvector of $P$ with eigenvalue $a$. 

Hence 
$$ 
{\mathbf x}(t) = e^{a t} (v_1, 0)
$$
is the unique solution of ${\mathbf x}' = P \, {\mathbf x}$ and ${\mathbf x}(0) = (v_1, 0)$.

---

If $b \neq 0$, then $(0, v_2)$ is ***not*** an eigenvector of $P$, since
$$
P \left [ \begin{matrix} 0 \\ v_2 \end{matrix} \right ] =
\left [ \begin{matrix} a  &  b  \\  0 & d \end{matrix} \right ] \left [ \begin{matrix} 0 \\ v_2 \end{matrix} \right ] = 
v_2 \, \left [ \begin{matrix} b \\ d  \end{matrix} \right ] 
$$
is ***not*** a rescaling of $(0, v_2)$.
<br/>

We need to consider ${\mathbf v} = (v_1, v_2)$ with two nonzero components.

$\lambda \, {\mathbf v} = P {\mathbf v} \qquad \Longleftrightarrow$ 
<br/>
$$
\left [ \begin{matrix} \lambda v_1 \\  \lambda \, v_2 \end{matrix} \right ] =\lambda \, {\mathbf v} = P {\mathbf v} =
P \left [ \begin{matrix} v_1 \\ v_2 \end{matrix} \right ] =
v_1 \,  \left [ \begin{matrix} a  \\  0  \end{matrix} \right ] +
v_2 \, \left [ \begin{matrix} b \\ d  \end{matrix} \right ] 
=\left [ \begin{matrix} a v_1 + b v_2 \\  d v_2 \end{matrix} \right ].
$$
<br/>

$$
\qquad \Longleftrightarrow \qquad 
\left .
\begin{align}
\lambda \, v_1 &=a v_1 + b v_2  \\
 \lambda \, v_2 &=d v_2 
\end{align}
 \right \}.
$$

---
The second equation implies that $\lambda = d$. 

Substituting $\lambda = d$ into the first equation gives
$$
d \, v_1 = a \, v_1 + b \, v_2 \qquad \Longleftrightarrow \qquad (d - a) v_1 = b \, v_2.
$$
Any nonzero multiple of ${\mathbf v} = (b, d - a)$  is an eigenvector of $P$ with eigenvalue $d$.  
If $d \neq a$, such an eigenvector will be linearly independent from any eigenvector $(v_1, 0)$ with eigenvalue $a$.

In the case $d \neq a$,
$$
{\mathbf x}(t) = c_1 e^{a\, t}\left [ \begin{matrix} 1 \\ 0 \end{matrix} \right ] + c_2 e^{d \, t}\left [ \begin{matrix} b \\ d - a \end{matrix} \right ]
= \left [ \begin{matrix} e^{a\, t} & b \, e^{d \, t} \\ 0 & (d - a)e^{d \, t}\end{matrix} \right ]\left [ \begin{matrix} c_1 \\  c_2 \end{matrix} \right ] 
$$
is the solution of ${\mathbf x}' = P {\mathbf x}$ for any $c_1$ and $c_2$.

---

The fundamental matrix is
$$
X(t) =\left [ \begin{matrix} e^{a\, t} & b \, e^{d \, t} \\ 0 & (d - a)e^{d \, t}\end{matrix} \right ].
$$

***Choose some numbers***:
 
If $a = 4, b = 9, d = -5$, then 
$(1, 0)$ is an eigenvector of $P = \left [ \begin{matrix} 4  &  9  \\  0 & -5 \end{matrix} \right ]$ with eigenvalue 4, and  
$(9/(-5 - 4), 1) = (-1, 1)$ is an eigenvector of $P$ with eigenvalue -5,  
so
$$
{\mathbf x}(t) = c_1 e^{4 t}\left [ \begin{matrix} 1 \\ 0 \end{matrix} \right ] + c_2 e^{-5 t}\left [ \begin{matrix} -1 \\ 1 \end{matrix} \right ]
= \left [ \begin{matrix} e^{4 t} & - e^{-5 t} \\ 0 & e^{-5 t}\end{matrix} \right ]\left [ \begin{matrix} c_1 \\  c_2 \end{matrix} \right ] 
$$
is the solution of ${\mathbf x}' = P {\mathbf x}$ for any $c_1$ and $c_2$.

---

## Finding eigenvalues and eigenvectors 

When finding the eigendata (eigenvalues and eigenvectors) of an arbitrary square matrix, it helps to convert the task to one that involves finding solutions of a homogeneous system of equations.

To do that, we introduce the *identity matrix*, which is the unique matrix $I_k$ such that $I_k {\mathbf x} = {\mathbf x}$ for all $\ {\mathbf x} \in {\mathbb R}^k$.

$$
I_2 =\left [ \begin{matrix} 1  &  0  \\  0 & 1 \end{matrix} \right ], \qquad \qquad
I_3 =\left [ \begin{matrix} 1  &  0 & 0  \\  0 & 1 & 0 \\ 0 & 0 & 1\end{matrix} \right ], 
$$
and so on. When the dimension $k$ of ${\mathbb R}^k$ is clear in context, or our expressions are valid for all dimensions, we'll just write $I$.

$$
P {\mathbf v} = \lambda \, {\mathbf v}  \qquad \qquad \Longleftrightarrow \qquad \qquad 
(P - \lambda \, I) {\mathbf v} = P {\mathbf v} - \lambda \, {\mathbf v} = {\mathbf 0}.
$$

---

The *kernel*, or *nullspace* of a linear map $L: V \to W$ is the space of solutions of the homogeneous equation determined by $L$.
$$
{\rm ker} \, L = \{ {\mathbf v} \in V : L({\mathbf v}) = {\mathbf 0}\}.
$$
In the traditional abuse of jargon, given a matrix $P$, we'll refer to the kernel of $P$ when we really mean the kernel of the linear map "multiply by P".
<br/>

Linearity of $L$ implies that $L({\mathbf 0}) = {\mathbf 0}$.  

We say that the kernel of $L$ is *trivial* if ${\rm ker} \, L = \{ {\mathbf 0}\}$,  
i.e. if ${\mathbf 0}$ is the only vector mapped to ${\mathbf 0}$ by $L$.  

The kernel of $L$ is *nontrivial* if ${\rm ker} \, L \neq \{ {\mathbf 0}\}$.
<br/>

$\lambda$ is an eigenvalue of $P$ if and only if ${\rm ker} \, (P - \lambda \, I)$ is nontrivial. 

---

A linear map $L: V \to V$ has trivial kernel $\quad \Longleftrightarrow \quad L$ is invertible.

A popular test for invertibility of a square matrix involves the determinant: 
$P$ is invertible $\quad \Longleftrightarrow \quad {\rm det} \, P \neq 0$.

$2 \times 2$ case:
$$
P = \left [ \begin{matrix} a  &  b  \\  c & d \end{matrix} \right ]\qquad \Longrightarrow \qquad  
{\rm det} \, P = a \, d - b \, c.
$$
When seeking eigenvalues of $P$, we want values $\lambda$ such that $P - \lambda \, I$ has a ***nontrivial*** kernel, so we want 
$$
{\rm det} \, (P - \lambda \, I) =  0.
$$
If 
$$P = \left [ \begin{matrix} a  &  b  \\  c & d \end{matrix} \right ],$$

---

then
$$
P - \lambda \, I =\left [ \begin{matrix} a - \lambda  &  b  \\  c & d - \lambda \end{matrix} \right ]
$$
has determinant
$$
\begin{align}
{\rm det} \, (P - \lambda \, I)  &= (a - \lambda)(d - \lambda) -  b  \,  c  \\
&= \lambda^2 - (a + d) \lambda + (a \, d - b \, c) \\
&= \lambda^2 - {\rm tr} P \, \lambda + {\rm det} \, P, \\
\end{align}
$$ 
where ${\rm tr} \, P$, the *trace* of $P$, denotes the sum of the diagonal elements of $P$. 
<br/>

In higher dimensions, the expressions for the determinant are more complicated, but there are systematic procedures for evaluating determinants.
