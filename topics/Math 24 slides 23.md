## Top level strategy for solving constant coefficient linear IVPs

Let ${\cal E}$ denote a collection of meta-examples, i.e. matrices (officially known as normal forms) for which you know explicit expressions for the solutions. 

If $P$ belongs to ${\cal E}$, you know the solution of the IVP $\ {\mathbf x}' = P {\mathbf x}\ {}$ and $\ {\mathbf x}(0) = {\mathbf x}_0$.

If $P$ *doesn't* belong to ${\cal E}$, 
> Step 1. Use a change of basis to construct a related matrix that belongs to  ${\cal E}$
Step 2. Convert the known solution of the new IVP back to the standard basis.

#### 2 x 2 real meta-examples:

$$
\left [ \begin{matrix}
\lambda_1 & 0  \\
0 & \lambda_2 
\end{matrix} \right ], \qquad 
\left [ \begin{matrix}
\alpha & - \beta  \\
\beta & \alpha 
\end{matrix} \right ], \qquad 
\left [ \begin{matrix}
\lambda & 1 \\
0 & \lambda
\end{matrix} \right ]. 
$$

---

### Recap: known solutions

$$
\begin{align}
{\mathbf x}(t) &= \left [ \begin{matrix}
e^{\lambda_1 \ t} & 0  \\
0 & e^{\lambda_2 \, t} 
\end{matrix} \right ] {\mathbf x}_0
& {\rm satisfies} \qquad
{\mathbf x}' = \left [ \begin{matrix}
\lambda_1 & 0  \\
0 & \lambda_2 
\end{matrix} \right ] {\mathbf x} \\ \\
{\mathbf x}(t) &= e^{\alpha \ t} \left [ \begin{matrix}
\cos \beta \, t & - \sin \beta \, t \\
\sin \beta \, t &  \, \cos \beta \, t
\end{matrix} \right ] {\mathbf x}_0
&  {\rm \ satisfies} \qquad
{\mathbf x}' = \left [ \begin{matrix}
\alpha & - \beta  \\
\beta & \alpha 
\end{matrix} \right ] {\mathbf x} \\ \\
{\mathbf x}(t) &= e^{\lambda \ t} \left [ \begin{matrix}
1 & t  \\
0 & 1 
\end{matrix} \right ] {\mathbf x}_0 & {\rm satisfies} \qquad
{\mathbf x}' = \left [ \begin{matrix}
\lambda & 1 \\
0 & \lambda
\end{matrix} \right ] {\mathbf x} 
\end{align}
$$

All three functions satisfy the initial condition ${\mathbf x}(0) = {\mathbf x}_0$.

---

### Recap: using a change of basis

If $\{{\mathbf u}_1, {\mathbf u}_2 \}$ is a basis of ${\mathbb R}^2$ and $U = [ {\mathbf u}_1 \ {\mathbf u}_2 ]$ is the (invertible) matrix with columns ${\mathbf u}_1$ and ${\mathbf u}_2$, then 
$$
{\mathbf x} = y_1 {\mathbf u}_1 + y_2 {\mathbf u}_2 = U {\mathbf y} \qquad \Longleftrightarrow \qquad
{\mathbf y} = U^{-1} {\mathbf x}.
$$
The entries of ${\mathbf y}$ are the coefficients of ${\mathbf x}$ with respect to the basis $\{{\mathbf u}_1, {\mathbf u}_2 \}$.

If $P = U \tilde P U^{-1}$ and ${\mathbf x}(t) = U \, {\mathbf y}(t)$, then
$$
{\mathbf x}'(t) = P\, {\mathbf x}(t) \qquad \Longleftrightarrow
\qquad {\mathbf y}'(t) = \tilde P \, {\mathbf y}(t) 
$$
because
$$
{\mathbf x}'(t) = U {\mathbf y}'(t) 
=  U \tilde P {\mathbf y}(t)
= U \tilde P  U^{-1} {\mathbf x}(t).
$$

If $P \not \in {\cal E}$, find a basis $\{{\mathbf u}_1, {\mathbf u}_2 \}$ such that 
$$
\tilde P =  U^{-1} P U \in {\cal E} \qquad {\rm for} \qquad U = [ {\mathbf u}_1 \ {\mathbf u}_2 ].
$$

---

If the basis consists of eigenvectors ${\mathbf u}_1, {\mathbf u}_2$ of $P$ with real eigenvalues $\lambda_1, \lambda_2$, then 
$$
\tilde P =  U^{-1} P U  = \left [ \begin{matrix}
\lambda_1 & 0  \\
0 & \lambda_2 
\end{matrix} \right ] \in {\cal E}.
$$

If $P$ has complex conjugate eigenvalues $\alpha \pm \beta \, i$, and the basis has the form
- $\{ {\mathbf u}_1, \frac 1 \beta (P - \alpha \, I)  {\mathbf u}_1 \}$ for an arbitrary nonzero vector ${\mathbf u}_1$, or 
- $\{ {\rm Re} \,z, {\rm Im} \, z \}$ for an eigenvector $z$ of $P$ with assocated eigenvalue $\alpha - \beta \, i$,
then
$$
\tilde P =  U^{-1} P U  = \left [ \begin{matrix}
\alpha & - \beta  \\
\beta & \alpha 
\end{matrix} \right ] \in {\cal E}.
$$ 

If $P$ has a repeated eigenvalue $\lambda$, we can solve the IVP without a change of basis: 
$$
{\mathbf x}(t) = e^{\lambda \ t} (I + t (P - \lambda \, I))  {\mathbf x}_0 \qquad {\rm satisfies} \qquad
{\mathbf x}' = P {\mathbf x} .
$$
