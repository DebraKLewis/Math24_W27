## Appendix: Existence and Uniqueness Theorems

How do we know if an IVP has a solution? 

How do we know if we've found all of the solutions of an IVP?

Can different solution techniques lead to different solutions of the same IVP? 
&nbsp;

We want to know if solutions even exist to a given ODE.

If this models a physical phenomona and no solutions exists, then there is something seriously wrong about your model.
Why spend time trying to find a solution, and doing all the things in previous sections if no solutions exist.

---

### Some IVPs have multiple solutions

$$
x' = 3 \, x^{2/3}
 \sands
x(0)=0
$$
has the 'obvious' solution $\ x(t)=0$. 

Slightly less obvious solution: $x(t) = t^3$.

We can combine these solutions:
$$
x(t) = \begin{cases} \,0 & t \leq 0 \\ t^3 & t > 0.\end{cases}
$$

We can shift the location of the "weld"
$$
x(t) = \begin{cases} \quad 0 & t \leq c \\ (t - c)^3 & t > c > 0.\end{cases}
$$ 

---

We could also reverse the welding process, putting the $t^3$ chunk to the left of the origin. 

We just need to ensure that the Frankenfunction satisfies $x(0) = 0$.
<br>

***Another example***

$$
x' = 2 \, \sqrt{x}  \sands x(0)=0
$$
Obvious solution: $x(t) = 0$.

Slightly less obvious solution: $x(t) = t^2$.
<br>

As in the previous example, we can weld together segments of these two solutions to create infinitely many solutions to this IVP.

---

### Some IVPs have no solutions

***Example:***

$$
x' = \begin{cases} -1 & \qquad x < 0 \\[3pt]
\ \ 1 & \qquad x \geq 0
\end{cases}
\sands
x(0) = 0.
$$

At a first glance, 
$$
x(t) = |t| 
$$
might look good, but the absolute value function isn't differentiable at the origin.

Directly setting $x(0) = 0$ wouldn't remove the difficulty. 
$$
x'(t) = \lim_{h \to 0} \tfrac {x(t + h) - x(t)} h
$$
***if*** that limit exists, and we get different limits if we consider positive $h$ vs. negative $h$.

---

## Existence and uniqueness theorems

<span style="color:blue;">Existence </span> and <span style="color:red;">uniqueness</span>  ($\textcolor{blue}{\exists}\textcolor{red}{!}$) results provide the analytical foundation for solving differential equations.
<br>

These theorems don't tell us what the solutions are, or how to find them!

They "just" tell us whether or not we can be confident that 
-  at least solution exists, and/or 
- once we've found one solution of an IVP, we've found them all 
(so we don't need to look for others).

<br>

We need some analysis machinery to state the basic $\exists!$ theorem.

---

## Continuous functions

***The naive characterization of continuity of functions $f: (a, b) \to \R$***

A function $f: (a, b) \to \R$ is continuous if we can draw the graph from start to finish without ever once picking up our pencil, i.e., there are no gaps in the graph of $f$.
&nbsp;
***A more precise characterization of continuity of functions $f: (a, b) \to \R$***

$f: (a, b) \to \R$ is *continuous at the point* $x_* \in (a, b)$ if
$$
\lim_{x \to x_*} f(x) = f(x_*).
$$
&nbsp;

It's not enough to have continuity at a single point! 

---

Given a subinterval $(\tilde a, \tilde b)$ of the domain of $f$, where $\ a \leq \tilde a < \tilde b \leq b,$
$f$ is *continuous on the open interval* $(\tilde a, \tilde b)$ if 
$$
\tilde a < x < \tilde b \qquad \Longrightarrow \qquad f \ \text{is continuous at } x.
$$


***Heads up!*** In many relevant examples, there will be a gap in the domain of $f$.

A function cannot be continuous at a point at which it isn't defined!
&nbsp;

***Continuity of functions $\fv: D \to \R^n$, where $D \subset \R^n$ is an open rectangle***

An *open rectangle* $D  \subset \R^n$ has the form
$$
\begin{align} D &= (a_1, b_1) \times (a_2, b_2) \times \cdots \times (a_n, b_n)\phantom{x_{\int}}\\
 &= \{ (x_1, \ldots, x_n) : a_1 < x_1 < b_1, a_2 < x_2 < b_2, \ldots a_n < x_n < b_n \}. \phantom{x_{\int_\int}}
 \end{align}
$$

---

$\fv: D \to \R^n$ is *continuous at the point* $\xv_* \in D$ if
$$
\lim_{\xv \to \xv_*} \fv(\xv) = \fv(\xv_*).
$$

$\fv$ is *continuous on the open rectangle* $D$ if 
$$
\xv \in D \qquad \Longrightarrow \qquad \fv \ \text{is continuous at } \xv.
$$ 
<br>

For the sake of notational simplicity, we'll first state the $\exists!$ theorem for 1D non-autonomous IVPs. 
<br>

We need sufficiently "nice" behavior of $f$ with respect to both the dependent and independent variables.


---

### Existence of solutions of 1D IVPs 

If a function $f: \R^2 \to \R$ is continuous on an open rectangle 
$$
R = (a, b) \times (c, d) = \{ (t, x) : a < t < b \quad \text{and} \quad c < x < d \}
$$
containing $(t_0, x_0)$, i.e. $\ a < t_0 < b \quad \text{and} \quad c < x_0 < d,\ {}$ then the IVP
$$
x' =𝑓(t, 𝑥) \sands x(t_0) = x_0
$$
has ***at least one solution*** on some open subinterval of  $(𝑎,𝑏)$ containing $t_0$, 
i.e. there exist $\tilde a$ and $\tilde b$ satisfying 
$$
a \leq \tilde a < t_0 < \tilde b \leq b
$$
and a function $\ x: (\tilde a, \tilde b) \to \R\ {}$ satisfying $\ x(t_0) = x_0\ {}$ and
$$
\tilde a < t < \tilde b \qquad \Longrightarrow \qquad x'(t) =𝑓(t, 𝑥(t)).
$$

---

Our example

$$
x' = \begin{cases} -1 & \qquad x < 0 \\[3pt]
\ \ 1 & \qquad x \geq 0
\end{cases}
\sands
x(0) = 0
$$
isn't continuous at $0$. 
<br>

### If &ne; only if

The theorem doesn't say that no solution of $\ x' = f(t, x)\ {}$ can exist in a region containing a discontinuity of $f$.

***Example:***

$$
f(t) = \begin{cases}
2\, t \sin \lp \tfrac 1 t \rp − \cos\lp \tfrac 1 t \rp & \qquad  t \neq 0 \\
0 & \qquad t = 0.
\end{cases}
$$

---
 
$f$ is discontinuous at $0$, with more and more rapid oscillations as $t$ approaches $0$.
![](/Images/wrigglyf.png){.mx-auto width=300}

Nonetheless, the IVP $\ x' = f(t)\ $ and $x(0 ) = 0\ {}$ has the solution
$$
x(t) = \begin{cases}
t^2 \sin \lp \tfrac 1 t \rp & \qquad  t \neq 0 \\
0 & \qquad t = 0.
\end{cases}
$$
![](/Images/wrigglySol.png){.mx-auto width=300}

---

### Uniqueness of solutions of 1D IVPs 
 
If both $𝑓$ and $\frac{\partial f}{ \partial x}$ are continuous on $R = (a, b) \times (c, d)$, then the IVP has a unique solution on some open subinterval $(\hat a, \hat b)$ of $(a, b)$ containing $t_0$.
<br>

Our earlier examples with multiple solutions shared the form
$$
x' = f_p(x) := p \, x^{\frac {p - 1} p}
 \sands
x(0)=0
$$
for $p \in \mathbb{N}$, $p > 1$. 

$f_p$ is continuous, but 
$$f_p'(x) = (p - 1) x^{-\frac 1 p}$$
is undefined at $x = 0$.

---

### Existence and uniqueness for 2D (and higher dimensional) IVPs

In higher dimensions, the open interval $(c, d)$ replaced by an open rectangle and the partial derivative $\textstyle \frac{\partial f}{ \partial x}(t, x)$ is replaced by the Jacobian matrix
$$
\matx{ \frac {\partial f_1}{\partial x_1}(t, \xv) & \cdots & \frac {\partial f_1}{\partial x_n}(t, \xv) \\
\vdots & \cdots & \vdots \\ 
 \frac {\partial f_n}{\partial x_1}(t, \xv) & \cdots & \frac {\partial f_n}{\partial x_n}(t, \xv)}.
 $$
&nbsp;

***Important special case:*** If $A: \R \to \R^{n \times n}$ is a continuous matrix-valued function, then 
$$
\xv' = \fv(t, \xv) := A(t) \xv 
$$
satisfies the conditions of the existence and uniqueness theorem for any initial data $\xv_0$.

---

## Implications for trajectories of autonomous ODEs

***Trajectories cannot intersect*** if the conditions of the theorem are satisfied for all $t$ and $\xv$.

*Why not?* If two solutions $\ \xv: \R \to \R^n\ {}$ and $\ \yv: \R \to \R^n\ {}$ of $\ \xv' = \fv(\xv)\ {}$ satisfy
$$
\xv(t_\diamond) = \yv(t_\triangleright)
$$
for some times $t_\diamond$ and $t_\triangleright$, we can define new functions 
$$
\tilde \xv(t) := \xv(t + t_\diamond)
\sands
\tilde \yv(t) := \yv(t + t_\triangleright).
$$

$\tilde \xv$ satisfies
$$
\begin{align}
\tilde \xv'(t) &= \xv'(t + t_\diamond) \\[3pt]
&= \fv(\xv(t + t_\diamond)) \\[3pt]
&= \fv(\tilde \xv(t)).
\end{align}
$$

---

Analogously, $\tilde \yv$ satisfies
$$
\begin{align}
\tilde \yv'(t) &= \yv'(t + t_\triangleright) \\[3pt]
&= \fv(\yv(t + t_\triangleright)) \\[3pt]
&= \fv(\tilde \yv(t)).
\end{align}
$$

Finally,
$$
\begin{align}
\tilde \xv(0) &= \xv(t_\diamond) \\[3pt]
&= \yv(t_\triangleright) \\[3pt]
&= \tilde \yv(0).
\end{align}
$$
<br>

Uniqueness of solutions $\quad \Longrightarrow \quad \tilde \xv = \tilde \yv, \ {}$ so the trajectories coincide.


---

### It may *look* like trajectories intersect, but they don't!

![](/Images/saddle_node_example_trimmed.png){.mx-auto width=300}

---

Special solutions called *separatrices* divide phase space into regions with distinct qualitative behavior.

![](/Images/phasePortraitPendulum.png){.mx-auto width=300}

---

## Implications for computing solutions

Some solution methods involve *iterative approximations*. Those approximations can't converge if there's no solution to converge to.

Non-satisfaction of the hypotheses of the existence theorem doesn't guarantee that there's no solution, but that warns us to keep an eye open for trouble.
<br>

The uniqueness theorem tells us that two apparently different solutions of the same IVP must be equal if the hypotheses of the theorem are satisfied.

This is more powerful than it might initially seem to be!

---

## Application of the existence and uniqueness theorem: computing the matrix exponential

The matrix exponential $\ \exp: \R^{n \times n} \to \R^{n \times n} \ {}$ is given by the power series
$$
\exp(A) = {\textstyle \sum_{j = 0}^\infty \smallfrac 1 {j!} A^j,}\phantom{\int^x_x}
$$
where $\ A^0 = \idm n, \quad A^1 = A, \quad A^2 = AA, \quad A^3 = AAA, \quad{}$ and so on.

$\idm n$ denotes the $n \times n$ identity matrix.
<br>

$$U(t) = \exp(t \, A)$$ 
satisfies the matrix IVP
$$
U' = A \, U \sands U(0) = \idm n.
$$

---

*Verify*:

$$
\begin{align}
\ddt U(t) &= 
{\textstyle \ddt{\,}  \sum_{j = 0}^\infty \frac 1 {j!} (t A)^j} \\[3pt]
&= {\textstyle \sum_{j = 0}^\infty \ddt {\,} \! \!\lp\frac {t^j} {j!}  \rp A^j} \\[3pt]
&= {\textstyle \sum_{j = 1}^\infty \frac {t^{j - 1}} {(j - 1)!} A^j} \\[3pt]
&= {\textstyle A \sum_{j = 1}^\infty \frac {t^{j - 1}} {(j - 1)!} A^{j - 1}} \\[3pt]
&= {\textstyle A \sum_{k = 0}^\infty \frac {t^k} {k!} A^k} \qquad \qquad \text{for} \quad k = j - 1 \\[3pt]
&= A \, U(t)
\end{align}
$$

and
$$
U(0) =  {\textstyle \sum_{j = 0}^\infty \smallfrac 1 {j!} (0 A)^j = \smallfrac 1 {0!} \mathbb{0}_{\!n}^0 = \idm n.}
$$

---

The uniqueness theorem and our results for constant coefficient linear systems imply that for any $a, b \in \R$
$$
\exp \lp t \, \left [ \begin{matrix} a &  0  \\ 0 & b \end{matrix} \right ] \rp = 
\left [ \begin{matrix} e^{a \, t} &  0  \\ 0 & e^{b \, t} \end{matrix} \right ]
$$
and
$$
\exp \lp t \, \left [ \begin{matrix} a &  -b  \\ b & a \end{matrix} \right ] \rp 
= e^{a \, t} R(b \, t). 
$$
Here $R(\theta)$ is the matrix implementing counterclockwise rotation through the angle $\theta$.
<br>

We don't need to evaluate the power series directly!

*Why does this follow from our earlier results?!?*

---

For any $\ A \in \R^{n \times n}\ {}$ and any $\ \xv_0 \in \R^n$, 
$$\xv(t) = \exp(t \, A) \xv_0$$ 
satisfies 
$$
\begin{align}
\xv'(t) &= \ddt {\,}\exp(t \, A) \xv_0 \\[3pt]
&= A \exp(t \, A) \xv_0 \\[3pt]
&= A \xv(t).
\end{align}
$$
$\exp(0 \, A) = \idm n, \ {}$ so $\xv$ is the unique solution of the linear IVP
$$
\xv' = A \, \xv \sands \xv(0) = \xv_0.
$$
<br>

If $U(t)$ is a fundamental solution matrix for $\xv' = A \xv$ satisfying $U(0) = \idm n$, is $U(t) = \exp(t \, A)$?

---

The first column of $\exp(t \, A)$ is the solution of 
$$
\xv' = A \xv \sands \xv_0 = \matx{1 \\ 0}.
$$
So is the first column of $U(t)$. 

Uniqueness of solutions $\ \Longrightarrow \ {}$ $U(t)$ and $\exp(t \, A)$ have the same first column.
<br>

The second column of $\exp(t \, A)$ is the solution of 
$$
\xv' = A \xv \sands \xv_0 = \matx{0\\ 1}.
$$
So is the second column of $U(t)$. 

Uniqueness of solutions $\ \Longrightarrow \ {}$ $U(t)$ and $\exp(t \, A)$ have the same second column.

---

We know from our earlier work that 
$$
A = \matx{ a &  0  \\ 0 & b}
$$
has the associated fundamental solution matrix
$$
\matx{e^{a \, t} &  0  \\ 0 & e^{b \, t} },
$$
which equals $\idm 2$ when $t = 0$, so 
$$
\exp(t \, A) = \matx{e^{a \, t} &  0  \\ 0 & e^{b \, t} }.
$$ 

---

Analogously, our results for matrices with complex conjugate eigenvalues show that
$$
\exp \lp t \, \left [ \begin{matrix} a &  -b  \\ b & a \end{matrix} \right ] \rp 
= e^{a \, t} R(b \, t). 
$$

---

### The role of change of basis is easy to see using the matrix exponential

We showed earlier that if 
$$A = B \tilde A B^{-1}$$ 
for some invertible matrix $B$, then 
$$
\yv' = \tilde A \, \yv \qquad \Longleftrightarrow \qquad \xv := B \yv \quad \text{satisfies} \quad \xv' = A \xv.
$$
<br>

Using the matrix exponential, we can see why that's inevitable:

$$
\begin{align}
\lp B \, A \, B^{-1} \rp \lp B \, A \, B^{-1} \rp &= B \, A \, B^{-1} B \, A \, B^{-1} \\[3pt]
&= B \, A \, \idm n \, A \, B^{-1} \\[3pt]
&= B \, A^2 \, B^{-1} 
\end{align}
$$
and so on.

---

Each summand in the power series simplifies so as to have a single $B$ on the far left and a single $B^{-1}$ on the far right.

The "interior" terms $B^{-1} B$ all cancel. 

Hence
$$
\begin{align}
\exp \lp t \, A  \rp &= \exp \lp t \, B \, \tilde A \, B^{-1} \rp \\[1pt]
&= {\textstyle \sum_{j = 0}^\infty }\smallfrac {t^j} {j!} \lp B \, \tilde A \, B^{-1} \rp^j \\[3pt]
&= {\textstyle \sum_{j = 0}^\infty } \smallfrac {t^j} {j!} B \, \tilde A^j B^{-1} \\[3pt] 
&= B \lp {\textstyle \sum_{j = 0}^\infty } \smallfrac {t^j} {j!} \tilde A^j \rp B^{-1} \\[3pt] 
&= B \exp(t \, \tilde A) B^{-1}.
\end{align}
$$

---

### Example: an autonomous IVP with infinitely many solutions

$$
x' = x^{\frac 1 3} \sands x(0) = 0
$$

has the constant solution $\ x(t; 0) = 0 \ {}$ and infinitely many nonconstant solutions.

For any $c > 0$, 
$$
x(t; c) = \left \{ \begin{align} 0 \qquad \quad & \qquad t \leq c \\
\lp \textstyle{\frac 2 3} (t - c) \rp^{\frac 3 2} & \qquad t > c
\end{align} \right .
$$
is a solution of the IVP.

$f$ is continuous on $\R$, so solutions exist for any initial conditions, but
$$f'(x)  = \textstyle{\frac{1}{3}} x^{-2/3}
$$ 
is not defined at $x = 0$, so the uniqueness theorem doesn't apply at the origin.

***Heads up!*** $x(t; c)$ is defined and differentiable everywhere on $\R$.
