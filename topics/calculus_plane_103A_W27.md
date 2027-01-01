### Some point set topology

Open, closed intervals 

Generalize...

---

### Domains in the plane

Nice sets in $\R^{2}$ for calculus.

Theorems relating integration over the boundary of a nice set to integration over the entire set.

Our "nice sets" will typically be Jordan domains (we'll define them!).

A point $z_{0}$ is an *interior point* of a set $\Omega$ in $\R^{2} \Longleftrightarrow \exists\ r>0$ such that

$$
D(z_{0}; r):=\left\{z \in \R^{2}:\left|z-z_{0}\right|<r\right\}
$$

is a subset of $\Omega$.

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-001.jpg?height=362&width=859&top_left_y=2340&top_left_x=1139)
-->

A set $\Omega$ is *open* $\Longleftrightarrow$ every point in $\Omega$ is an interior point.

---

**Examples:**

i) Open ball of radius < 1
$$
D(0 ; 1)
$$

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-002.jpg?height=443&width=484&top_left_y=942&top_left_x=1271)
-->

Know that $|z-0|<1,|z|=0$.

If we set $r:=1 -|z|$, then triangle inequality $\ \ \Longrightarrow \ \ D(z;r) \subseteq D(0 ; 1)$

An open set $\Omega$ in $\R^{2}$ is *disconnected* $\Longleftrightarrow \exists$ open sets
$\Omega_{1}$ and $\Omega_{2}$ such that
    (i) $\Omega_{1} \cup \Omega_{2}=\Omega$
    ii) $\Omega_{1} \cap \Omega_{2}=\phi=$ empty set

$\Omega$ is *connected* if it isn't disconnected.

**Example**

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-003.jpg?height=618&width=925&top_left_y=454&top_left_x=955)
-->

---

### Boundaries

If $S=\R^{2}, z_{0} \in \R^{2}$ is a *boundary point* of $S \ \ \Longleftrightarrow \ \ \exists \ r > 0$
$D(z_{i} ; r)$ is not a subset of $S$, but has nonempty intersection with $S$.

**Examples**

$11^{S}=D(z_{0} ; r)$
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-003.jpg?height=534&width=1043&top_left_y=2192&top_left_x=954)
-->

2) Upper half plane
$$
\mathbb{H}=\left\{z=(x, y) \in \R^{2}: y>0\right\}.
$$ 
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-004.jpg?height=460&width=851&top_left_y=283&top_left_x=1084)
-->
all boundary points of $\mathbb{H}$ have the form $(x, 0)$.

<Spacer />

The *boundary* of a set $S$ is the set of all boundary points of $S$.

---

### Bounded sets

Different use of "bound"

A set $S$ is *bounded* if $\exists$ disk $D(z_{0}, r)$, for pinite $r$, such that $S$ is o subset of $D\lp z_{i} ; r\rp$.

---

### Nice curves and Jordan domains

A *simple* curve doesn't self-intersect.

A *closed* curve forms a loop.

*Smooth* will mean $C^{1}$, i.e. having a continuous derivative.

A *Jordan curve* is a simple, closed pieceswise smooth curve, (finite number of smooth pieces).

A *Jordan domain* $\Omega$ is a bounded domain with boundary $\partial \Omega$ consisting of a finite number of disjoint Jordan curves. 

The boundary are positively oriented.
EXPLAIN

---

### The Laplacian

<!--
Let $\cC(\Omega)$ denote the set of continuous functions with domain $\Omega$.
-->

Let $\cC^k(\Omega)$ denote the set of functions with at least $k$ continuous derivatives, i.e. $f \in \cC^k(\Omega) \quad \Longleftrightarrow \quad f, f', \ldots, f^{(k)}$ are continuous functions on $\Omega$.
<Spacer/>

If $u \in \cC^2(\Omega)$, define the *Laplacian* of $u$ by
$$
\Delta u := u_{x x} + u_{y y}.
$$
<Spacer/>

***Examples:***

- $u(x, y) := a \, x^2 + b \, x \, y + c \, y^2 + d \, x + e \, y + f \phantom{\int_{\int_\int}}$ <br/>
$\quad{}$ has Laplacian $\ \ \Delta u(x, y) = 2 (a + c).$

- $v(x, y) := \cos x \, \sin y\phantom{\int_{\int_\int}}$ <br/> 
$\quad{}$ has Laplacian $\ \ \Delta v(x, y) = - 2 \, v(x, y).$

--- 

### Harmonic functions

$u \in \cC^2(\Omega)$ is *harmonic* $\quad \Longleftrightarrow \quad \Delta u \equiv 0$.
<Spacer/>

***Examples:***

---

### Green's identities and harmonic functions (examples)

"Recall" *Green's Theorem*: 
If $\Omega$ - $s^{k}$ is a $k$-connected Jordan domain, and $\Omega^{+}$ is a surrounding domam, so suas $\subseteq \Omega^{+}$, let p,g $\in \cC^1\lp \Omega^{+}\rp$, i.e. $p$ and $q$ have continuous $1^{\text {st }}$ derivatives on $\Omega^{+}$, then

$$
\eqa{
& \iint_{\Omega}(q x-p y) d x \, d y \\
& =\int_{\partial \Omega}(p \, d x + q \, d y) .
}
$$

Given a Jordan domain $\Omega$, the *outward normal vector* $N\lp z_{0}\rp$ at $z_{0} \in \partial \Omega$ (boundary of $\Omega$ ), is the unit vector  perpendicular to the tangent line to $\partial \Omega$ at $z_{0}$, pointing out of $\Omega$.

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-008.jpg?height=501&width=1125&top_left_y=564&top_left_x=870)
-->

If $u \in \cC^2\lp \Omega^{+}\rp$, then

$$
\frac{\partial u}{\partial n}\lp z_{0}\rp:=\nabla u\lp z_{0}\rp \cdot N\lp z_{0}\rp,
$$

the dot product of the gradient of $u$ with the outward normal vector.

---

"Recall":
$$
\int_{\partial \Omega} \frac{\partial u}{\partial n} d s 
 =\int_{\partial \Omega}\lp u_{x} d y-u_{y} d x\rp,
$$

so if $u \in \mathcal{C}^{2}\lp \Omega^{+}\rp$ and we set $p:=-u_{y}$ and $q:=u_{x}$, then 
$$
q_{x}-p_{y}=\lp u_{x}\rp_{x}-\lp -u_{y}\rp y
=u_{x x}+u_{y y}=\Delta u .
$$

In this situation, Greens Theorem $\ \ \Longrightarrow$

$$
\iint_{\Omega} \Delta u \, d x \, d  y= \int_{\partial \Omega} \frac{\partial u}{\partial r} d s .
$$

---

### "Inside-Outside Theorem". 

Green's Identity and $f, g \in C^{2}\lp \Omega^{+}\rp \ \ \Longrightarrow$

$$
\eqa{
\iint_{\Omega} \nabla f \cdot \nabla g &\, d x \, d y \\
& =\int_{\partial \Omega} f \frac{\partial g}{\partial n} d s 
 -\iint_{\Omega} f \Delta g \, d x \, d y
}
$$

Derive from Green's Theorem:
Starting point:

$$
\begin{array}{rl}
\int_{\partial n} & f \frac{\partial g}{\partial n} d s \\
= & \int_{\partial \Omega}\lp \lp -f g_{y}\rp d x\right. \\
& \left.+\lp f g_{x}\rp d y\rp
\end{array}
$$

---

Set $p:=-f g_{y}, q:=f g_{x}$.

Greens Theoren $\ \ \Longrightarrow$

$$
\eqa{
\int_{o \Omega} & (p d x+q d y) \\
& =\iint_{\Omega}(q x-p y) d x d y \\
& =\iint_{\Omega}(\underbrace{\lp f g_{x}\rp_{x}}_{f_{x} g_{x}}-(\underbrace{-f g_{y}}_{-f g_{x}}) g_{y}) d x g y \\
& =\int_{\Omega}^{n}\lp \nabla f \cdot \nabla_{g}+f \Delta g\rp d x d y
}
$$

---

#### Green's II

$$
\eqa{
& \int_{\partial \Omega}\lp f \frac{\partial g}{\partial n}-g \frac{\partial f}{\partial n}\rp d s \\
& =\iint_{\Omega}(f \Delta g-g \Delta f) d x d y
}
$$

***"symmetrized Green's I":***
Take the difference of the expression in Green's and that expression witn $f$ and $g$ exchanged.
$\nabla f \cdot \nabla g=\nabla g \cdot \nabla f$ iso those terms cancel.

For ***Green's III***, need logarithm of the distance from a specific point $n$;

$$
\text { define } r(z):=|z-\eta|.
$$
Given $q \in C^{2}\lp \Omega^{+}\rp, n \in \Omega$,

$$
\eqa{
& q(i)= \frac{1}{2 \pi} \iint_{\Omega} \ln r \Delta q(z) d x d y \\
&-\frac{1}{2 \pi} \int_{\partial \Omega}\lp \ln r-\frac{\partial z}{\partial K}(z)\right. \\
&\left.-q(z) \frac{\partial \ln r}{\partial r}\rp d s
}
$$

value of $q$ at $y$ is a linear combination, of weighted averages integrais) of $q$ and $\frac{\partial g}{\partial h}$.

---

Tricky bit: $r(\eta)=|\eta-\eta|=0$; hence in $r$ is underined at $y$. Polar coordinates will take care of this!

Strategy: "excise a small disk of radius $\varepsilon$ around $M$;

(i) apply Greens II to the new region.
(ii) show that the integral on the small disk $\rightarrow 0$ as $\varepsilon \rightarrow 0$.

Key analytic fact:

$$
\lim _{\varepsilon \rightarrow 0} \varepsilon \ln \varepsilon=0 .
$$

Why? Hint: L'H...

$$
\begin{gathered}
\frac{\ln (e)}{\frac{1}{e}} \quad \frac{\frac{1}{e}}{\frac{-1}{\cC^2}} \\
\Longrightarrow\ \ -e \\
\lim _{e \rightarrow 0}-e \rightarrow 0 .
\end{gathered}
$$

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-012.jpg?height=534&width=924&top_left_y=1925&top_left_x=290)
-->

Apply Green's II to $\Omega \backslash \bar{D}(\eta; \varepsilon)$
where $\bar{D}(\eta ; \varepsilon)$ is the closed disk of radius $\varepsilon$ centered at $y$.

Parametrize the boundary Chia; of the deleted disc using polar coordinates.

Outward normal on the circle points forwards on (away from $\Omega \bar{D}(z ; \varepsilon)$.

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-013.jpg?height=710&width=791&top_left_y=1086&top_left_x=1017)
-->

"$r$" in $r (z)$ and "$r$" in polar coords centered at $y$ are the same, so
" $r(r, \theta)=r$"; and hence If $p(r, \theta)=\ln r(r, \epsilon)$, then 
$$
\frac{\partial p}{\partial r}(r, \theta)=-\frac{\partial}{\partial r}(2 h r)=-\frac{1}{r}.
$$

Plug into Green's II.

$$
\eqa{
& \int_{\partial \Omega \cup C(q ; c)}\lp p \frac{\partial q}{\partial r}-q \frac{\partial p}{\partial r}\rp d s \\
& =\int_{\Omega \backslash \bar{D}(\eta, \varepsilon)}(p \Delta q-q \Delta p) d x \, d y
}
$$

---

Verify: $\Delta p \equiv 0$, i.e. Lhr is harmonic.
$$
$\Longrightarrow$
$$
\eqa{
&  \int_{\partial \Omega}\lp p \frac{\partial q}{\partial n}-q \frac{\partial p}{\partial n}\rp d s \\
& \quad+\int_{C(\eta, \varepsilon)}\lp \ln \varepsilon \frac{\partial q}{\partial n}+q \frac{1}{\varepsilon}\rp d s \\
& \quad=\int_{-2} P\lp \int_{p} q\rp\, d x \,d y
}
$$

For integral over $C(\eta, \varepsilon)$, use polar coords:

$$
\eqa{
& \left.\int_{C(\eta ; \varepsilon) C}\rp d s \\
& =\int_{0}^{2 \pi}\lp \ln \varepsilon \frac{\partial q}{\partial n}+\frac{1}{q \varepsilon}\rp \varepsilon d \theta \\
& =\varepsilon \ln \varepsilon \int_{0}^{2 \pi} \frac{\partial q}{\partial n}(\varepsilon, \theta) d \theta \\
& \quad+\int_{0}^{2 \pi} q(\varepsilon, \theta) d \theta \\
& \rightarrow 2 \pi q(\eta) \text { as } \varepsilon \rightarrow 0
}
$$

---

Remaining term from calculation:
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-015.jpg?height=429&width=1103&top_left_y=2212&top_left_x=611)
-->

We showed that

$$
r=|z-\eta|
$$

$$
\begin{gathered}
\int_{\partial \Omega}\lp \ln r \frac{\partial q}{\partial r}-q \frac{\partial \ln r}{\partial r}\rp d s+2 \pi q(\eta) \\
=\iint_{\Omega \backslash D(\eta ; \varepsilon)} \ln r \Delta g \, d x \, d g.
\end{gathered}
$$

We want the right hand side to be the integral over $\Omega$, not just $\Omega \backslash \bar{D}(\eta ; \varepsilon)$.

$$
\iint_{\Omega}=\iint_{\Omega} \backslash \bar{D}(\eta, \varepsilon)+\int \bar{b}(\eta, \varepsilon)
$$

---

Can we compute $\iint_{D(y, \Sigma)} \ln r \Delta q \, d x \, d y$? 
$\ln r$ is undefined at $\eta$, the center of disk.

Not really a problem.

Notation: $D\lp \eta_{i}, l_{1}=\right.$ closed disk of
radius $\varepsilon$ centered at $\eta$

$$
=\left\{z \in \R^{2}:|z-\eta| \leq \varepsilon\right\}
$$

Use polar coords: $d x \, d y=r \, d r \, d \theta$

$$
\eqa{
\iint_{D(j ; \varepsilon)} & \ln r \Delta g \, d x \, d y \\
& =\int_{0}^{2 \pi} \int_{0}^{\varepsilon} \ln r \Delta q(r, t) r \, d r \, d \theta \\
& =\int_{0}^{2 \pi} \int_{0}^{\varepsilon} \underbrace{r \ln r} \Delta q(r, \theta) \, d r \, d \theta
}
$$

not defined at $r=0$.

---

Introduce $a:[0, \infty) \rightarrow \R$

$$
a(r):= \begin{cases}0 & r=0 \\ r \ln r & r>0\end{cases}
$$

$a$ is continuous!

***Claim:*** 
$$
\int_{0}^{2 \pi} \int_{0}^{2 \pi} r \ln r \Delta q \, d r\,  d \theta
=\int_{0}^{2 \pi} \int_{0}^{\varepsilon} a(r) \operatorname{sg} d r d \theta
$$

Since $q \in \cC^2(\Omega), \Delta q$ is continuous. Hence

I "error bound" $E(\varepsilon)$ such that $|\Delta q(r, \theta)-\Delta q(q)|<E(\varepsilon)$ for $0 \leq r \leq \varepsilon$ and $0 \leq \theta \leq 2 \pi$
and $\lim _{\varepsilon \rightarrow 0} E(\varepsilon)=0$
Hence $\int_{0}^{2 \pi} \int_{0}^{\varepsilon} a(r) \Delta q d r d \theta$ $\rightarrow 0$ as $\varepsilon \rightarrow 0$, since $\Delta g(r, E)$ is approx equal to a constant and the anti-derivative of approaches $0$ as the argument approaches $0$.
Result is usefal if o 15n't known but $\Delta q$ is known, and $q$ and $\frac{\partial g}{\partial K}$ are known on $\partial \Omega$.

Very, very important special case: $D_{g} \equiv 0$ on $\Omega$, i.e. of is harmonic.

---

Blast from the past:
Find all solutions of $A x=k$.

Given some solution $x_{*}$, we know that any other solution has the
form $y=z+x_{*}$, where $z$ satisfies $A \underline{z}=0$,
since $A y=k$ and $A x=b$

$$
\Longrightarrow A(y-x)=A y-A x=k-k=0
$$

### Harmonic functions

Examples of harmonic functions:

1) constant functions

2) Linear functions,
e.g. $u(x, y)=x, v(x, y)=y$

3) $p(x, y)=x^{2}-y^{2} \quad q(x, y)=2 x y$

4) $f(x, y)=e^{x} \cos y \quad g(x y)=e^{x} \sin y$
$$
\frac{\partial^{2} f}{\partial x^{2}}=f \quad \frac{\partial^{2} f}{\partial y^{2}}=-f \Longrightarrow \Delta f=0
$$

---

***Observation:*** In polar coords, i.e. $x=r \cos \theta, y=r \sin \theta$
$$\Delta u=u_{r r}+\frac{1}{r} u_{r}+\frac{1}{r^{2}} u_{\theta G}
$$ 
when $r > 0$
In polar coords $p(x, y)=x^{2}-y^{2}$ takes the form

$$
\eqa{
p(r, \theta) & =(r \cos \theta)^{2}-(r \sin \theta)^{2} \\
& =r^{2}\lp \cos ^{2} \theta-\sin ^{2} \theta\rp \\
& =r^{2} \cos 2 \theta \\[8pt]
q(r, \theta)= & 2(r \cos \theta)(r \sin \theta) \\
= & r^{2}(2 \cos \theta \sin \theta)\\
=r^{2} \sin 2 \theta .
}
$$

If 
$$
u(r, \theta)=r^{k} \cos k \theta,
$$
then
$$
\eqa{
& \frac{d^{2}}{d r^{2}}\lp r^{k}\rp=k(k-1) r^{k-2} \\
& \frac{d}{d r}\lp r^{k}\rp=k r^{k-1}
}
$$

$\frac{d}{d \theta^{2}} \cos k \theta=-k^{2} \cos k \theta$

$$
\eqa{
\Longrightarrow \Delta u & =k(k-1) \frac{u}{r^{2}}+k \frac{u}{r^{2}}-k^{2} \frac{u}{r^{2}} \\
& =\lp k(k-1)+k-k^{2}\rp \frac{u}{r^{2}} \\
& =0
}
$$

---

If $\Omega$ is a Jordan domain and $u \in C^{2}\lp \Omega^{+}\rp, \Omega^{+}$surrounding domain , u harmonic, then
i, $\int_{\partial z} \frac{\partial u}{\partial n} d s=0$ (Inside- Outside Theorem ii, $\eta \in \Omega ; r=|z-\eta|$, then
$$
u(\eta)=-\frac{1}{2 \pi} \int_{\partial \Omega}\lp \ln r \frac{\partial u}{\partial r}-u \frac{\partial \ln r}{\partial r}\rp / d s
$$
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-022.jpg?height=623&width=1466&top_left_y=157&top_left_x=226)

If $\mathfrak{I}$ is a Jordan domain with $\Upsilon \subseteq \Omega$ and $\Gamma=\partial \Upsilon \subseteq \Omega$, then by restricting $u$ to $r$ we car see that Du on r, so'

$$
\int_{\Gamma} \frac{\partial u}{\partial h} d s=0
$$

If $u$ is harmonic and $\Gamma$ is a Jordan curve in $\Omega$, must have

$$
\int_{\Gamma} \frac{\partial u}{\partial n} d s,
$$

since $\Gamma$ determines a Jordan domain $N$.

---

***Claim:*** If $u \in C^{2}\lp \Omega^{+}\rp$, and for any Jordan curve $\Gamma$ in $\Omega$
$$
\int_{\Gamma} \frac{\partial u}{\partial n} d s=0,
$$
then $u$ is harmonic on $\Omega$.

*Proof by contradiction:*

Assume $\exists$ $\eta \in \Omega$ s.t. $\Delta u(g) \neq 0$.
( $W L O G$ can assume $\operatorname{Su}(\eta)>0$.,
$u \in \cC^2\lp \Omega^{+}\rp \Longrightarrow \Delta u$ is continuous
$\Longrightarrow \ \ \exists \delta, \varepsilon>0$ s.t. $D(\eta ; \varepsilon) \leq \Omega$
and $z \in D(\eta, \varepsilon) \Longrightarrow D u(z)>\delta$

$$
\eqa{
\Longrightarrow \iint_{D(\eta ; \varepsilon)} \Delta u(z) d x d y & \\
& >\delta \iint_{D(\eta ; \varepsilon)} d x d y \\
& =\delta \pi \varepsilon^{2} \\
& >0 .
}
$$

Inside-Outside Theorem $\ \ \Longrightarrow$

$$
\eqa{
\int_{C(y ; \varepsilon)} \frac{\partial u}{\partial h} d s & =\iint_{D(\eta ; \varepsilon)} \Delta u d x d y \\
& >0
}
$$

---

## Harmonic analysis 

---

### Temperature-motivated conjectures

(i) harmonic functions have the property that values on the interior of the domain are (appropriate) averages over the (nice) surrounding curves or regions.

ii) maxima and minima of nonconstant harmonic functions don't occur within the domains must of the functions occur on the boundary, if anywhere.

First mathematical "implementation" use circles and disks as our nice sets to average over. 

$u$ harmonic on $\Omega \Longrightarrow$ for any $\eta \in \Omega$, and ang $R>0$ s.t. $\bar{D}(\eta ; R) \subseteq \Omega$, we have
i) $u(\eta)=\frac{1}{2 \pi} \int_{0}^{2 \pi} u(R, \theta) d \theta$ where $u$ is expressed using polar coordinates centered at $\eta$ in the right hand integral.

Equivalently,

$$
u(\eta)=\frac{1}{2 \pi R} \int_{C(\eta ; R)} u(z) \, d s
$$

(ii) $u(\eta)=\frac{1}{\pi R^{2}} \iint_{D(\eta ; R)} u d x d y$.

---

*Proof:* i) Use Green's III and $D u \equiv 0$. 
$$
u(q)=-\frac{1}{2 \pi} \int_{C(\eta ; R)}\lp \ln r \frac{\partial u}{\partial n}-u \frac{\partial \ln r}{\partial n}\rp d s
$$

***Reminder:*** $r=|z-\eta|$ and $C(\eta ; R)=\{z \in \Omega:|z-\eta|=R\}$
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-027.jpg?height=534&width=1055&top_left_y=2000&top_left_x=174)
-->

On
$$
\eqa{
&C\lp n_{i} R i, r \equiv R,\right. \text { so } \\
& \ln r=\ln R \text { on } C\lp q_{i} R 1\right.
}
$$

$1^{\text {st }}$ term:

$$
\eqa{
& \int_{C(m ; R ;} \ln r \frac{\partial u}{\partial n} d s \\
& =\int_{C(\eta ; R)} \ln R \frac{\partial u}{\partial n} d s \\
& =(\ln R) \underbrace{\int_{C(q ; R)}}_{\begin{array}{c}
\frac{\partial u}{\partial n} d s \\
\text { since } u \text { is } \\
\text { harmonic }
\end{array}} \\
& =0 .
}
$$

---

$2^{nd}$ term: $O_{n} C(\eta ; R), \frac{\partial}{\partial n}$ coincides with $\frac{\partial}{\partial r}$ (in polar coords centered at $(\eta)$. Hence $\frac{\partial \ln r}{\partial n}=\frac{\partial(\ln r)}{\partial r}=\frac{1}{r} \ \ \Longrightarrow$.

$$
\eqa{
\int_{C(q ; R)} u \frac{\partial(\ln r)}{\partial n} d s 
&=\int_{C(\eta ; R)} u\lp \frac{1}{r}\rp d s \\
&=\int_{0}^{2 \pi} u\lp \frac{x}{r}\rp r \, d \theta \, dr =R \\
&=\int_{0}^{2 \pi} u(R, \theta) d \theta
}
$$

---

Combining $1^{\text {st }}$ and $2^{\text {nd }}$ terms,

$$
\eqa{
u(\eta) & =-\frac{1}{2 \pi} \int\lp \ln F \frac{\partial u}{\partial n}-u \frac{\partial \ln r}{\partial n}\rp d s \\
& =\frac{1}{2 \pi} \int_{0}^{2 \pi} u(R, \theta) d \theta
}
$$

ii) To show that
$$
u(\eta)=\frac{1}{\pi R^{2}} \iint_{D_{(\eta ; R)}} u\, d x \, d y
$$
use the identity we just proved.

If $0<r \leqslant R$, then

$$
\Longrightarrow u(q)=\frac{1}{2 \pi} \int_{0}^{2 \pi} u(r, \theta) d \theta
$$

Multiply both sides by $r\,dr$, then integrate $\lp u(m) \int_{0}^{R} r d r=\right.$

$$
\eqa{
u(\eta) \frac{R^{2}}{2}= & \sqrt{\int_{0}^{R} u(\eta) r d r} \\
& \left.=\frac{1}{2 \pi} \int_{0}^{R} \int_{0}^{2 \pi} u(r, \theta) d \theta\rp r d r \\
& =\frac{1}{2 \pi} \iint_{D(\eta ; R)} u d x d y \\
\Longrightarrow u(\eta)= & \frac{1}{\pi R^{2}} \iint_{D(\eta ; R)} u d x d y .
}
$$

Now we'll see that property i) determines the set of harmonic functions.

---

### Circumferential Mean Value Property (CMVP)

Def: ${\mathcal C}^2(\Omega)=$ functions on $\Omega$ with continuous $2^{\text{nd}}$ partial derivatives
has the CMVP $\ \ \Longrightarrow \ \ {}$ for each $\eta \in \Omega$ and $R>0$ such that $\bar{D}\lp \eta_{i} R\rp \leq \Omega$ we have

$$
u(\eta)=\frac{1}{2 \pi R} \int_{C(\eta ; R)} u \, d s .
$$

Claim: $u$ has the CMVP $\ \ \Longleftrightarrow \ \ u$ is harmonic.

---

*Proof:* We just showed that u harmonic $\ \ \Longleftrightarrow \ \ u$ harmonic CMVP.

Now assume that a has CMVP, show $u$ is harmonic.

Use Inside-Outside Theorem

$$
\begin{gathered}
\iint_{D(i ; r)} \Delta u \, d x\,d y=\int_{C(y ; r)} \frac{\partial u}{\partial r}(z) d s \\
=\int_{0}^{2 \pi} \frac{\partial u}{\partial r}(r, \theta) r d \theta \\
\binom{\text { change }}{\text { coords }}
\end{gathered}
$$

Since $r$ is constant on $C(\eta ; r)$, we have

$$
=r \int_{0}^{2 \pi} \frac{\partial u}{\partial r}(r, \theta) d \theta .
$$

---

How to use CMVP?

Idea :
Define 
$$
f(r)=\frac{1}{2 \pi} \int_{0}^{2 \pi} u(r, \theta) d \theta.
$$
CHVP $\Longrightarrow f(r) \equiv u(\eta)$
for $r$ s.t. $f(r)$ is defined.

$$
\Longrightarrow 0=f^{\prime}(r) 
=[\text { compute derivative of integral}].
$$

If a ${\mathcal}^2 f_{0 n}$ u on $\Omega$ nas the CMVP ⇒ $U$ is harmonic.
Left off detive 
$$
f(r):=\frac{1}{2 \pi} \int_{0}^{2 \pi} u(r, \theta) d \theta
$$ 
for $r$ s.t. $\overline{D(n, r)} \subseteq \Omega$; we working around a point $y \in \Omega$.

Since, by assumption, $f$ has the CMVP, $u\lp p_{j}\rp=f(r)$ for all sufficiently small $r$.

---

To bring $\frac{\partial u}{\partial n}$ into play, and from there, $\Delta u$, differentiate both sides with respect to $r$ :

$$
\eqa{
0=\frac{d}{d r} u(\eta) & =\frac{d f}{d r}(r) \\
& =\frac{1}{2 \pi} \int_{0}^{2\lp \pi \frac{\partial u}{\partial r}(r, \theta) d \theta\right.} \\
& =\frac{1}{2 \pi J_{0}} 2 \pi \frac{\partial u}{\partial r}(r, \theta) d \theta \\
& =\frac{1}{2 \pi r} \int_{C(\eta ; r)} \frac{\partial u}{\partial r} d s \\
\text { since } d s & =r d \theta \text { on }(\bar{r} ; r) \\
& =\frac{1}{2 \pi r} \iint_{D(q ; r)} \text { Sudxdy }
}
$$

by Inside-Outside Thm.

To summarize :

$$
\iint_{D(\eta ; r)} \Delta u\, d x\, d y=0
$$

for any $r>0$ s.t. $D(y ; r) \subseteq \Omega$.

Bump Principle $\ \ \Longrightarrow \ \  Du \equiv 0$ on $\Omega$, so $U$ is harmonic.

---

## Maximum Principles

"We" say that a function *attains its maximum in a domain* $\Omega \ \ \Longleftrightarrow \ \ \exists \ \eta \in \Omega$ s.t. 
$$
u(z) \leq u(\eta) \quad \forall z \in \R.
$$

Analogously, $u$ *attains its minimum in* $\Omega \Longleftrightarrow$ $\exists \ p \in \Omega$ such that
$$
u(z) \geq u(p) \quad \forall \ z \in \Omega.
$$

**Examples on $\R$ or $\R^{+}=$ positive reals:**

i) $\ln : \R^{+} \rightarrow \R$ no finite max or min

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-035.jpg?height=612&width=839&top_left_y=1174&top_left_x=1110)
-->

(i) restrict $\ln$ to $[1, e]$
$\left.\max \ln \right|_{[1, e]}=\ln e=1$
$\left.\min \ln \right|_{[L, C]}=0$
$\left.\ln\right|_{[1, e]}$ attains its max $r \mathrm{~m} / \mathrm{n}$.
(ii) restruct $\ln$ to $[1, e)$ attains min, but not max.

iv) Let $p(x)=x^{2}$,
restrict $p$ to the interval $[-1,1]$
$\left.\max P\right|_{[-1, p]}=1$
$\left.\min p\right|_{[-1,1)}=0$.

---

### Strong Maximum Principle

A nonconstant harmonic function on a connected domain $\Omega$ doesn't assume its max or min on $\Omega$.

*Proof by contradiction:*
Assume that $u$ assumes its maximum, say $c$, at $\eta \in \Omega$.

$u$ is continuous, non-constant
$\Longrightarrow\{z \in \Omega: u(z)<c\}$ is open and non-empty.

$$
\Omega=\{z \in \Omega: u(z)<c\} \cup\{z \in \Omega: u(z)>c\}
$$

is open.

$\Omega$ connected $\ \ \Longrightarrow\ \ \{z \in \Omega: u(z)=c\}$ is not open. 

Hence $\exists \  p_{1}$ s.t. $U\lp y_{1}\rp=c$ and for every $r>0, \exists$ point $w \in \Omega$ s.t. $w \in D(q,-r)$ and $u(w)<c$.

Choose $\tilde{r}$ s.t. $w \in C\lp q_{1} ; \tilde{r}\rp$

Continuity of $u \Longrightarrow$ there is an are on $C\lp \alpha_{1} ; \tilde{r}\rp$ on which $u$ takes values $< c$.

---

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-037.jpg?height=487&width=620&top_left_y=442&top_left_x=1303)
-->

$$
\eqa{
\int_{C\lp \eta_{1} ; r^{r}\rp} u d s & =\tilde{r} \int_{0}^{2 \pi} u(\tilde{r} r \theta) d \theta \\
& =\tilde{r}\lp \int_{0}^{\theta_{0}} u d \theta+\int_{\theta_{0}}^{\theta_{1}} u d \theta+\int_{\theta_{1}}^{2 \pi} u d \theta\rp \\
& <\widetilde{r} 2 \pi c,
}
$$

since $u(\tilde{r}, \epsilon)<c$ if $\theta_{0}<\theta<\theta_{1}$ and $u(\tilde{r}, \epsilon) \leq c \quad \forall \theta$. 

??? CMVP, so $u$ can't attain its maximum.

**Quick topology concept: compactness.**
A subset of $\R^{n}$ is compact $\ \ \Longleftrightarrow\ \ {}$ it is closed and bounded.

---

### Weak Maximum Principle

If 
- $\Omega$ is a bounded domain, 
- $u$ is nonconstant and continuous on $\bar{\Omega}$, the closure of $\Omega$, $\bar{\Omega}=\Omega \cup \partial \Omega$, and $u$ is harmonic on $\Omega$, 

then $u$ assumes its max and min on $\partial \Omega$, i.e.
$$
\min _{z \in \partial\Omega} u(z)<u(\eta)<\max _{z=\partial \Omega} u(z)
$$

**Consequences:**

1) If $f$ is 
    - harmonic on $\Omega$, 
    - continuous on $\bar{\Omega}$, and
    - equal to zero on $\partial \Omega$, 

$\quad{}$ then $f$ equals zero on all of $\Omega$.

2) If $f$ and $g$ are both harmonic on $\Omega$ and continuous on $\bar{\Omega}$, then 
$$
f|_{\Omega} = g|_{\Omega}
\quad \Longleftrightarrow \quad
f|_{\partial \Omega} = g|_{\partial \Omega}.
$$

---

### Harnack's Inequality 

Harnack's Inequalityand Liouville's Theorem are two nice applications of our Mean Value results. How rapidly can harmonic functions grow; how much must they grow?

***Scenario for Harnack's Inequality:***
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-039.jpg?height=679&width=712&top_left_y=1317&top_left_x=1062)
-->

$$
r=R-\left|z-z_{0}\right|
$$

Applying the Solid Mean Value Theoren on both the large and small disk to a non-negative harmonic fanction will give a bound on the growth of that function:

***Harnack's Inequality***
Let $D:=\bar{D}\lp z_{0} ; R\rp$ let $u$ be harmonic and non-negative on $D$, then 
$$
z \in D \ \ \Longrightarrow \ \ 0 \leq u(z) \leq\lp \frac{R}{r}\rp^{2} u\lp z_{0}\rp.
$$

---

*Proof:* Solid INV $\ \ \Longrightarrow$

$$
\pi R^{2} u\lp z_{0}\rp=\iint_{D} u\, dx \, dy .
$$

Analogously, 
$$\tilde{D}:=D(z ; r), r=R-\left|z-z_{0}\right|$$ 
$\Longrightarrow$
$$
\pi \, r^{2} u(z)=\iint_{\tilde{D}} u \, d x \, d y,
$$
since $u$ is harmonic on $D$, and $\tilde{D} \subseteq D$.

$$
\iint_{D} u \, dx \, dy=\iint_{\tilde{D}} u \, dx \, dy+\iint_{D-\tilde{D}} u \, dx \, dy.
$$

Since $u \geq 0$ on $D$, this $\ \ \Longrightarrow$

$$
\iint_{D} u \, dx \, dy \geq \iint_{\tilde{n}} u \, dx \, dy .
$$

Hence 
$$
\pi r^{2} u(z)=\iint_{\tilde{D}} u \, dx \, dy \leq \iint_{b} u \, dx \, dy=\pi R^{2} u\lp z_{0}\rp.
$$

---

Divide by $\pi r^{2}$ to obtain $\eqa{ & \text { obtain } \\ & u(z) \leq R^{2}} \quad$ ourzin
What, if $\exists a \in \R$ s.t. $u(z) \geq a \quad \forall z \in D(z ; \R)$, but $u$ isn't necessarily ron-negative?

Define 
$$
p(z):=u(z)-a.
$$
Then $p(z) \geq 0$, so $p$ is non-neg. 
If $u$ is harmonic on $D, s c$ is $p$, sc $a \leq p(z) \leq\lp \frac{R}{r}\rp^{2} p\lp z_{0}\rp$ which implies $+a \leq u(z)^{-a} \leq\lp \frac{R}{r}\rp^{2}\lp u\lp z_{0}\rp a^{-b a}\rp^{-}$

---

## Entire functions

A harmonic function $u: \R^{2} \rightarrow \R$ is *entire* if the domain is the plane $\R^{2}$.

$$
\eqa{
\Longrightarrow a \leq u(z) & \leq\lp \frac{R}{r}\rp^{2}\lp u\lp z_{0}\rp-a\rp+a \\
& =a\lp 1-\lp \frac{R}{r}\rp^{2}\rp+\lp \frac{R}{r}\rp^{2} u\lp z_{0}\rp
}
$$

Liouville's Theorem states that if $u$ is entire harmonic, then range $u=\left\{u(z): z \in \R^{2}\right\}$ is either a single number (u constant) or all of $\R$.

---

### Strong Liouville's Theorem

If $u$ is an entire harmonic function and is bounded either above or below then $u$ is a constant.

Pfillse Harnack's Inequality.

If $u$ is bounded below by $a$, define $p(z):=u(z)-a$ (as above), $p$ is entire harmonic.

Since $P^{\prime}$ is defined on all of $\R^{2}$ we can let the radii $R$ and $r$ be as large as we like $-D\lp z_{0} ; R\rp$ will be in the domain of $p$ for any $z_{0}$ and $R>0$.

Given $z, w \in \R^{2}$, for ans $R>|z-w|$ set 
$$
r:=R-|z-w|>0
$$.

Harnack's Inequality $\ \ \Longrightarrow$
$$
\eqa{
0 \leq p(z) \leq & \lp \frac{R}{r}\rp^{2} p(w) \\
& =\lp \frac{R}{R-|z-w|}\rp^{2}(w) \\
&=\lp \frac{1}{1-\frac{(z-w)}{R}}\rp^{2} p(w) .
}
$$

$$$$

$\lim _{R \rightarrow \infty} \frac{1}{1-\frac{(z-W)}{R}}=1$
Taking limit in Harnack, find that

$$
p(z) \leq p(w)^{\prime} .
$$

Exchange roles of $z$ and $w$, repeat argument, ser that $p(w) \subseteq p(z)$
$\Longrightarrow p(z)=p(w)$.
$\Longrightarrow p$ is constant $\Longrightarrow u$ is constant.

---

### Applications of Harnack's Inequality and Liouville's Theorem

- Is 
$$
u(x, y)=\sin \lp x^{2}+y^{2}+\cos \lp x^{2}-y^{2}\rp+37\rp
$$
harmonic? Why or why not?

- Is
$$
w(x, y) := \ln \lp x^{3}+y^{2}-54\rp
$$
harmonic? What's the domain of $w$?

---

## Complex arithmetic and functions

---

### Complex numbers

Move from $\R^{2}$ to $\C$ :
$(x, y) \mapsto x+y \, i$

$$
i^{2}=-1
$$

#### Real and imaginary parts of a complex number


#### Complex conjugation

If $z=x+y i$, then the complex conjugate $\bar{z}$ of $z$ is $\bar{z}=x-y$. (Same real part, but negate imaginary ports) conjugation is related to reflection across the $x$-axis in the $x$-$y$ plane.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-044.jpg?height=545&width=989&top_left_y=2187&top_left_x=840)


#### Why introduce complex numbers?

Recall: The roots of 
$$
a \, x^{2}+b \, x+c=0
$$
are 
$$
\frac{-b \pm \sqrt{b^{2}-4 \, a \, c}}{2\, a}.
$$
If $4\, a \, c>b^{2}$, the roots are a pair of complex conjugate numbers:

$$
-\frac{b}{2 a}+\frac{\sqrt{4 a c-b^{2}}}{2 a} i,-\frac{b}{2 a}-\frac{\sqrt{4 a c-b^{2}}}{2 a} i .
$$

### Arithmetic operations

#### Addition

$$
z=x+y \, i \qquad \text{and} \qquad w = p + q \, i,
$$
$x, y, p, q \in \R, \quad \Longrightarrow$

$$
z+w = (x+y \, i)+(p+q \, i) =(x+p)+(y+q) i
$$

Addition is *commutative*: 
$$
z + w = w + z.
$$ 

#### Multiplication

$$
\eqa{
z w & =(x+y \, i)(p+q \, i) \\
& =x \, p+y \, i\, p +x \,q \, i + y \, q \, i^2 \\
& =(x \, p - y \, q) + (y \, p + x \, q) i.
}
$$

Multiplication is *commutative*: 
$$
z \, w = w \, z.
$$ 

#### Norm

$$
\eqa{
z \bar{z} & =(x+y\, i)(x-y \,i) \\
& =x^{2}+y\, i \,x-x\, y\, i-y^{2} i \\
& =x^{2}+y^{2} \\
& =\|(x, y)\|^{2} ,
}
$$
the square of the Euclidean norm of $(x, y) \in \R^2$.

Define the *norm* $|z|$ of $z$ by
$$
|z|:=\sqrt{z \, \bar{z}}.
$$

$$
|x + y \, i | = \| (x, y) \|
$$
and 
$$
|z w| = |z||w|.
$$

#### Division

What does division mean? 

If $a$ and $b \neq 0$ are real numbers, $\frac a b$ is the unique real number such that 
$$
b \, \frac a b = a.
$$

Given real numbers $x, y$, and $b \neq 0$, 
$$
\frac {x + y \, i} b = \frac x b + \frac y b \, i.
$$

What happens if we divide a complex number by a nonzero complex number?


We first develop the reciprocal, and then define 
$$
\frac{w}{z} : =\lp \frac{1}{z}\rp w.
$$

This gives us
$$
z \, \frac w z = z \, \left (\frac 1 z \, w \right ) = \left (z \, \frac 1 z \right ) w  = w.
$$

#### Reciprocals

Given $z \neq 0$, $\displaystyle{\frac{1}{z}}$ is the complex number such that
$$
z\lp \frac{1}{z}\rp = 1 = \lp \frac{1}{z}\rp z.
$$
How can we find a number whose product with $z$ equals $1$?

$z \bar{z}=|z|^{2} \ \ \Longrightarrow$
$$
\eqa{
z\lp \frac{\bar{z}}{|z|^{2}}\rp & =\frac{z \bar{z}}{|z|^{2}} \\
& =\frac{|z|^{2}}{|z|^{2}} \\
& =1 .
}
$$

$$
\Longrightarrow \frac{1}{z}=\frac{\bar{z}}{|z|^{2}}
$$

Define 
$$
\frac{w}{z}:=\frac{1}{z} w=\frac{\bar{z} w}{|z|^{2}}.
$$

---

### Functions

To develop our understanding of complex-valued functions, we'll split them up into their real and imaginary parts.

Given $f: \C \rightarrow \C$, let $u: \C \rightarrow \R$ and $v: \C \rightarrow \R$ denote the real and imaginary parts of $f$, so that

$$
f(z)=u(z)+v(z) i \qquad \qquad \forall \ z \in \C .
$$

---

#### Examples of real and imaginary parts of functions

1. Given a fixed $w \in \C$, $w=p+q\,  i$, define 
$$
f(z):=w \, z.
$$ 
If $x, y \in \R$, 
$$
f(x + y \, i) := (p+q \, i)(x+y \, i)
=(p \, x - q\, y) + (p \, y + q \, x) i 
$$
$\Longrightarrow$
$$
u(x + y \, i)= p \, x - q\, y \qquad \qquad
v(x + y \, i) = p \, y + q \, x .
$$

32. $f(z) =z^2$
$$
u(x + y \, i)  =x^{2}-y^{2} \qquad \qquad 
v(x + y \, i)  = 2 \, x \, y.
$$

<!--
What about $f(z) =e^{i z}$?
More later!
-->

---

### Limits of real-valued functions of real variables

The *limit* of $f: \R \rightarrow \R$ as $x \rightarrow x_0$ exists if $\ \exists \ y_0 \in \R$ such that given $\varepsilon > 0, \ \exists \ \delta > 0$ satisfying
$$
|x-x_0| < \delta \qquad \Longrightarrow \qquad
|f(x)-y_0|<\varepsilon. 
$$
<img alt="real epsilon-delta diagram" src="/Images/real_epsilon_delta.png" class="mx-auto max-h-96 object-contain" width="530" >


---

### Limits in multiple dimensions

To extend the definition to functions $\fv: \R^n \to \R^k$, note that
$$
D(x_0; \delta) = \{ x \in \R \ : \ |x-x_0| < \delta \}
$$
is the open ball of radius $\delta$ centered at $x_0$ in the domain of $f$.

That geometric phrasing makes sense in any dimensions!

The *limit* of $\fv: \R^n \rightarrow \R^k$ as $\xv \rightarrow \xv_0$ exists if $\ \exists \ \yv_0 \in \R$ such that given $\varepsilon > 0, \ \exists \ \delta > 0$ satisfying
$$
\xv \in D\lp \xv_0; \delta\rp \quad \Longrightarrow \quad f(\xv) \in D\lp \yv_0; \varepsilon\rp.
$$

If the limit $\yv_0$ of $f$ at $\xv_0$ exists, we write
$$
\lim _{x \rightarrow x_0} f(x) = y_0.
$$

---

### Limits of complex functions

Given $f: \C \rightarrow \C, z_{0} \in \C$, want an " $\varepsilon-\delta$ " definition of the limit of $f$ as $z \rightarrow z_{0}$, i.e. $\lim _{z \rightarrow z} f(z)=w_{0}$.

$\lim _{z \rightarrow z} f(z)$ exists and equals $w_{0}$ if given $\varepsilon>0, \exists \ \delta>0$ s.t.
$$
|z-z_{0}| < \delta \qquad\Longrightarrow \qquad
|f(z)-w_{0}|<\varepsilon,
$$

**Equivalent statement:**

$$
z \in D\lp z_{0} ; \delta\rp \quad \Longrightarrow \quad f(z) \in D\lp w_{0} ; \varepsilon\rp.
$$

For a complex-valued function of a single complex variable, we'll show two copies of $\C$ side-by-side:
![](/Images/complex_epsilon_delta.png)
<!--
<p align="center">
  <img alt="real epsilon-delta diagram" src="/Images/classicalDynkinDiagrams.png" width="250" >
</p>
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-047.jpg?height=684&width=1462&top_left_y=2025&top_left_x=396)
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-048.jpg?height=927&width=1936&top_left_y=209&top_left_x=81)
-->

---

### Continuity

Given a set $\Omega \subseteq \C, f: \Omega \rightarrow \C$, $z_{0} \in \Omega$, say $f$ is *continuous* at $z_{0}$

$$
\Longrightarrow \lim _{z \rightarrow z_{0}} f(z)=f\lp z_{0}\rp .
$$

Two things happening here: $\lim _{z \rightarrow z} f(z)$ must exist and it must equal $f(z)$.

***Note:*** continuity of functions $f: \R^n \to \R^k$ is defied analogously.

#### Examples

$f(z) = w \, z$ for constant $w \in \C$.

$$
\eqa{
\left|f(z)-f\lp z_{0}\rp\right| & =\left|w z-w z_{0}\right| \\
& =\left|w\lp z-z_{0}\rp\right| \\
& =|w|\left|z-z_{0}\right|
}
$$

If $w \neq 0$, given $\varepsilon>0$, let $\delta=$ ?
Want $\delta$ such that $\ |z-z|<\delta \quad \Longrightarrow$ 

$$
\left|f(z)-f\lp z_{z}\rp\right|<\varepsilon .
$$

Guided by, choose $\delta=\frac{\varepsilon}{|w|}$. then $\left|z-z_{0}\right|<\frac{\varepsilon}{I_{M}} \Longrightarrow|f(z)-f(z)|$

$$
\eqa{
& =|w|\left|z-z_{0}\right| \\
& \langle | w \left\lvert\, \frac{\varepsilon}{|w|}=\varepsilon .\right.
}
$$

$\Longrightarrow f$ is continuous at $z_{0}$.
Nothing special about $z$, so $f_{i}$ continuous on all of $\C_{i}$; just say " $f$ is continuous".

---

#### Properties of continuous functions

Continuity "respects" arithmetic on functions.

---

### Differentiation

Real context. approximate targent line by line passing through two nearby pts on graph of $f$.
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-049.jpg?height=866&width=1215&top_left_y=1683&top_left_x=815)
-->
zoom in:
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-050.jpg?height=741&width=1068&top_left_y=15&top_left_x=678)
-->
slope of $L$ is 
$$
\frac{f\lp x^{\prime \prime}\rp-f\lp x^{i}\rp}{x^{\prime \prime}-x^{\prime}}
$$ 
as $x^{\prime}$ and $x^{\prime \prime}$ approach $x$, slope of associated line approaches $f'(x_{0})$, the slope of the tangent line.
Def: $f^{\prime}\lp x_{0}\rp=\lim _{h \rightarrow 0} \frac{f\lp x_{0}+h\rp-f\lp x_{0}\rp}{h}$ equiv. $f^{\prime \prime}\lp x_{0}\rp=\lim _{x \rightarrow x_{0}} \frac{f(x)-f\lp x_{0}\rp}{x-x_{0}}$.

Analogous definition in complex case:

$$
f^{\prime}\lp z_{0}\rp=\lim _{z \rightarrow z_{0}} \frac{f(z)-f\lp z_{0}\rp}{z-z_{0}}
$$

if that limit exists.

$f$ isn't differentiable at $z$ if the limit isn't defined.

Key distinction between complex and real cases: can approach to from it finitely many different directions!

---

#### Examples 

1. $f(z)=w\, z$.

$$
\eqa{
& \frac{f(z)-f\lp z_{0}\rp}{z-z_{0}}=\frac{w z-w z_{0}}{z-z_{0}}=\frac{w\lp z-z_{0}\rp}{z-z_{0}}=w . \\
& \Longrightarrow \lim _{z \rightarrow z_{0}} \frac{f(z)-f\lp z_{0}\rp}{z-z_{0}}=\lim _{z \rightarrow z_{0}} w=w .
}
$$

$\Longrightarrow f$ is differentiable everywhere, with derivative $w$.

2. $f(z)=\bar{z}$.

First take limit as real part of $z$ varies:
<!--
If $z_0 = x + y \, i$, 
-->
Consider nonzero $h \in \R$, and set 
$$
z = z_0 + h.
$$
$\bar z = \overline{z_0 + h} = \bar{z_0} + h \quad \Longrightarrow$
$$
\eqa{
\frac{f(z) - f(z_0)}{z - z_0} 
& =\frac{\bar z_0 + h - \bar z_0}{h} \\
& =\frac{h}{h} \\
& = 1.
%\frac{f(x+y i+p)-f(x+y i)}{(x+y i+p)-(x+y i)} 
%& =\frac{x+p-y i-(x-y i)}{p} \\
%& =\frac{p}{p}=1
}
$$

---

Now approach along the imaginary axis:  
$$
z = z_0 + h \, i \quad \Longrightarrow \quad \bar z = \overline{z_0 + h \, i} = \bar{z_0} - h \, i
$$
$\Longrightarrow$
$${1|1-2|2-3|all}
\eqa{
\frac{f(z) - f(z_0)}{z - z_0} 
& =\frac{\bar z_0 - h \, i - \bar z_0}{h \, i} \\
& =\frac{- h\, i}{\ h\, i} \\
& = - 1.
}
$$

Hence
$$
\lim _{z \rightarrow z_0} \frac{f(z)-f(z_0)}{z-z_0}
$$ 
is not defined, and $f$ is not differentiable.

<!-- 
Team mini-project: in class ~ 15-20 minuter Use fuct that conjugate is all equivalence relation and "d. vicle + conguer" strategy to show that of $A$ and $B$ buth have only non-zero eigenvalues, that they share a "signature", i.e. they have the same number of positive and negative eigenvalues, and they are buth diagonalizable, then the systems

$\dot{X}=A X$ and $X=B X$ are conjugate.

## Linear algebra "review" and Jordan normal form intro (digona!)

A matrix is called a block matrix is it has the forn

$$
A=\left[\begin{array}{ccc}
\frac{1}{2} & & 0 \\
0 & &
\end{array}\right]
$$

i.e. if it can be "clumped" into a collection of nonzero smaller matruces (blocks) straddling the diagonal, with $O$ everywhere else. More generally, can "block" a motrix as sag. $A=\left[\begin{array}{c|c}B & C \\ \hline D & E\end{array}\right]$ or $\left[\begin{array}{cc|c}B & C \\ \hline D & E\end{array}\right]$
Excuple, i) $A=\operatorname{drag}\left[a_{1}, \ldots, a_{2}\right]$ $A$ is block diagonal with $n$ 1×1 blocks.
ii)

$$
A=\left[\begin{array}{cc:c}
1 & 2 & 0 \\
3 & 4 & 0 \\
0 & 0 & 5
\end{array}\right]
$$

2×2 block and $1 \times 1$ block
(ii)

$$
A=\left[\begin{array}{lcl}
0 & -2: & \\
2 & 0 & \vdots \\
& & 1 \\
& & 3 \\
& & \vdots \\
& & 15
\end{array}\right]
$$

2 2×2 blooks and one $1 \times 1$ blook
If $A$ doesn't have on eigenbasis, $A$ can't be diagonalized, but we can still seek a change oh basis so that the represenshent of $\widetilde{A}$ of $A$ in the new basis is block diagonalized with theomallest possible blocks.
First (important) special case:
A has unique ergenvalue $O$, but $A \neq 0$. Let $e_{1}=\left[\begin{array}{c}1 \\ 0 \\ 0\end{array}\right], e_{2}=\left[\begin{array}{c}0 \\ 1 \\ 0 \\ c\end{array}\right], \ldots, e_{n}=\left[\begin{array}{l}0 \\ \vdots \\ 1 \\ 1\end{array}\right]$.
Define $N_{n}:=\left[\begin{array}{llll}Q & e_{1} & \cdots & e_{n-1}\end{array}\right]$

$$
=\left[\begin{array}{cccc}
0 & 1 & 0 & 0 \\
1 & 0 & 1 & \\
1 & \vdots & 0 & -i \\
1 & \vdots & \vdots & 0 \\
0 & 0 & 0 & 0
\end{array}\right]
$$

1's on first "superdragenal", O's else where.
Characteristic polgnomiel of $N_{n}$ is

$$
\eqa{
x(\lambda) & =\operatorname{det}\lp N_{n}-\lambda \Z_{n}\rp \\
& =\operatorname{det}\left[\begin{array}{cc}
-\lambda & \ddots \\
\ddots & \ddots \\
0 & \ddots \\
-\lambda
\end{array}\right] \\
& =(-\lambda)^{n}
}
$$

with unigue root 0 .
Algebrare multiplicity of eigenvalue

$$
\eqa{
\operatorname{ker}\left[N_{n}-O \Z_{n}\right] & =\operatorname{ker}\left[N_{n}\right] \\
& =?
}
$$

$$
\eqa{
N_{n}\left[\begin{array}{c}
x_{1} \\
\vdots \\
x_{h}
\end{array}\right] & =x_{1} 0+x_{2} e_{1}+\cdots+x_{h} e_{n-1} \\
& =\left[\begin{array}{c}
x_{2} \\
\vdots \\
x_{n} \\
0
\end{array}\right]
}
$$

$$
=\left[\begin{array}{c}
x_{2} \\
\vdots \\
x_{n} \\
0
\end{array}\right] .
$$

$x_{1}$ is destroyed / discanded.

$$
\operatorname{ker}\left[N_{h}\right]=\operatorname{spar}\left\{e_{1}\right\} .
$$

⇒ geometric nutfiplicity of eigenvalue 0 is 1.

-->

---

## Elementary functions

- Exponential 

- Logarithm

- Trigonometric functions

---

### The exponential

Define the complex exponential  $\exp: \C \to \C$ by
$$
\exp (x + y \,i) := e^{x}(\cos y + i \sin y)
$$

and let $e^{z} := \exp z$.
<Spacer />

We'll see that the complex exponential shares many important properties with the real exponential, but there are crucial differences.
<Spacer />

***The complex exponential is not injective***:

$k \in \Z \quad \Longrightarrow$
$$
e^{2 \pi k i}
= \cos (2 \pi k) + i \, \sin (2 \pi k) 
= 1.
$$
In particular, $e^0 = 1$.



---

#### Exponential of a sum

$$
a, b \in \R \qquad \Longrightarrow \qquad e^{a + b} = e^a e^b.
$$

Does the analogous relationship hold for exponentials of complex numbers?

$$
z = x + y \, i \sands w = p + q \, i
$$
$\Longrightarrow$
$${|1|2|3|4|all}
\eqa{
e^{z} e^{w} &=
\lp e^x (\cos y + i \, \sin y)\rp 
\lp e^p (\cos q + i \, \sin q) \rp \\
&= e^x e^p (\cos y \cos q - \sin y \sin q)
+ i (\sin y \cos q + \cos y \sin q) \\
&= e^{x + p}(\cos (y + q) + i \sin (y + q))\\
&= e^{z + w}.
}
$$

*Special case:* $k \in \Z \quad \Longrightarrow$
$$
e^{z + 2 \pi k i} = e^{z} e^{2 \pi k i} 
=  e^{z}.
$$

---

#### The exponential is differentiable, and is its own derivative

$\frac{d}{d z} e^{z}=e^{z}$

Use the Cauchy-Riemann equations.



---

### Polar coordinates

Polar coordinates for $\R^2$ are given by

$$
(r, \theta) \mapsto(r \cos \theta, r \sin \theta) .
$$

If we identify $(x, y) \in \R^2$ with $x + y \, i \in \C$,
we obtain the complex polar coordinates 
$$
(r, \theta) \mapsto r(\cos \theta + i \, \sin \theta)
= r \, e^{i \theta}.
$$
<Spacer />

We can use polar coords to conveniently compute powers of $z$: $\ \ k \in \Z \quad \Longrightarrow$

$$
\lp r e^{i \, \theta}\rp^k = r^k \lp e^{i \,\theta}\rp^k 
= r^k e^{i \, k \,  \theta}.
$$

---

### The unit circle

Recall that $z=x+y \, i\quad \Longrightarrow$

$$
|z|^2=z \bar{z}=(x+y i)(x-y i)=x^2+y^2.
$$

In particular, 

$$
\left|e^{i \theta}\right|^2 = (\cos \theta)^2 + (\sin \theta)^2
=1.
$$

$\Longrightarrow \quad e^{i \theta}$ is on the "unit circle".

On the other hand, $|x + y \, i| = 1 \quad
\Longrightarrow \quad x=\cos \theta$ and $y=\sin \theta$
for some $\theta \in \R$.

<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-061.jpg?height=442&width=605&top_left_y=809&top_left_x=1454)
-->

---

### Recap: roots of non-negative real numbers

Before we define roots of complex numbers, let's revisit roots of real numbers.

What is "the" square root of a real number?

Given a non-negative real number $x$, $\ \sqrt{x}\ {}$ is the non-negative number satisfying
$\ \lp \sqrt{x} \rp^2 = x.$

*But*... $\ \lp -\sqrt{x} \rp^2 = x\ {}$ too.
<Spacer />

***Domains (and codomains) matter!***

$f: \R \to [0, \infty)\qquad\quad {}$ given by $\ f(x) := x^2\ {}$ is not invertible.

$g: [0, \infty) \to [0, \infty)\quad \ {}$ given by $\ g(x) := x^2\ {}$ is invertible.

$h: (-\infty, 0] \to [0, \infty)\ \,{}$ given by $\ h(x) := x^2\ {}$ is invertible.

Same algebraic expression for evaluation of all three, but they are different functions!

<!--
Cube roots? $(\sqrt[3]{x})^{3}=x$ for $x \geq 0$.

Note: $(-\sqrt[3]{x})^{3}=-x$, so $-\sqrt[3]{x}$ is not
a real number whose cube is $x$ if $x>0$. $\sqrt[n]{x}$ is the positive real number such that $(\sqrt[n]{x})^{n}=x$.
In the complex setting, we'll still require that $(\sqrt[n]{z})^{n}=z$, but we won't restrict our attention to a single such number - we'll be interested in all numbers $w$ such that $w^{n}=z$.
-->

---

### Roots of complex numbers

We can use polar coordinates to define roots of complex numbers, but before we do, let's revisit roots of real numbers.



We have $\lp r e^{i \theta}\rp^{n}=r^{n} e^{\text {in } \theta}$
so if we want $\lp r e^{i \theta}\rp^{n}=\lp \rho e^{i \psi}\rp$, we must have $r^{n}=\rho$ and $n \theta=\psi$
modulo $2 \pi$, in other words $\psi-n \theta=2 \pi k$ for $k \in \Z$.

"Hint": If $w^{2}=z$, then $(-w)^{2}=z$ as well. $e^{\pi i}=\cos \pi+i \sin \pi=-1$
and $\pi=\frac{2 \pi}{2}$.

Consider 
$$
\eqa{
\lp e^{\frac{2 \pi}{n} i}\rp^{n} & =e^{n\lp \frac{2 \pi}{n} i\rp} \\ 
&= e^{2 \pi i} \\
&= 1.
}
$$

---

Hence $\lp \lp e^{\frac{2 \pi}{n} i}\rp^{n}\rp^{k}=1^{k}=1$,
hat

$$
\eqa{
\lp \lp e^{\frac{2 \pi}{n} i}\rp^{n}\rp^{k} & =\lp \lp e^{\frac{2 \pi}{n} i}\rp^{k}\rp^{n} \\
& =\lp e^{\frac{2 \pi k i}{n}}\rp^{n}
}
$$

for any $k \in \Z$.
⇒ for any integer $k \quad e^{\frac{2 \pi k i}{n}}$ $n$-th root of 1 , which means: its $n$-th power equals 1 .

$$
n=2:\lp \begin{array}{ll}
k=1: & e^{\frac{2 \pi i}{2}}=e^{\pi i}=-1 \\
k=0: & e^{\frac{2 \pi 0 i}{2}}=e^{0}=1 . \\
k=2: & e^{\frac{2 \pi 2 i}{2}}=e^{2 \pi i}=1
\end{array}\right.
$$

repeats ...
just two square roots of 1 .

---

$$
\begin{array}{ll}
n=3: & k=0: e^{0}=1 \\
& k=1: e^{\frac{2 \pi}{3} i}=\cos \lp \frac{2 \pi}{3}\rp+i \sin \lp \frac{2 \pi}{3}\rp \\
& k=2: e^{\frac{4 \pi}{3} i}=\cos \lp \frac{4 \pi}{3}\rp+i \sin \lp \frac{4 \pi}{3}\rp \\
& k=3: e^{2 \pi r}=1 \text { repeat. }
\end{array}
$$

three distinct cube roots of 1
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-064.jpg?height=772&width=888&top_left_y=33&top_left_x=886)
-->

Guess the analogous picture for $4{ }^{\text {th }}$ roots:
<!--
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-064.jpg?height=799&width=1058&top_left_y=1025&top_left_x=878)
$5^{\text {th }}$ reats?
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-064.jpg?height=868&width=1541&top_left_y=1870&top_left_x=511)
-->

---

### Logarithms and branches

What should the logarithm of a complex  number be?

Claim: $\log z$ "should" a complex number such that 
$$
e^{(\log z)} = z.
$$

In other words, log should behave like "the" inverse of the exponential function.
Hence, we should also want that $\log \lp e^{z}\rp=z$.
Is there a natural choice of log?

There are many!

Positive real numbers $x$ and $y$ satisfy
$$
\ln (x \, y)= \ln x + \ln y),
$$
so if $z=r e^{i \theta}, r \in \R^{+}, z \neq 0$,
we might want 
$$
\log z=(\log r)+\lp \log \lp e^{i \, \theta}\rp\rp
=\log r + i \, \theta .
$$

Any problem with that?

---

Derivation is fine, but the starting point: $z=r e^{i \theta}$ isn't unique.

We can write $z=r e^{i(\theta+2 \pi)}$ or $z=r e^{i(\theta+2 \pi k)}$

Repeating our reasoning, we should set $\log z=\log r+i(2 \pi k+\theta)$.

We can construct "a" logarithn function by choosing an admissible range of angles, but ignoring the possibility of other choices of angle ranges would cause trouble later.

Different chaices of angle ranges determine different functions, all of which serve as good logarithms. These functions are called *branches* of the logarithm.

The *principal branch* (default choice)
takes values in the infinite half open strip 
$$
\{x+y i:-\pi<y \leq \pi\}
$$

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-067.jpg?height=389&width=1573&top_left_y=386&top_left_x=225)

Each distinct branch takes values in a distinct horizoontal strip of width $2 \pi$.

Note: The exponential maps the
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-067.jpg?height=749&width=1758&top_left_y=1300&top_left_x=62)

onto $D(0 ; 1) \backslash(-1,0]$
the unit disk with the negative horizontal ray deleted. 

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-067.jpg?height=509&width=643&top_left_y=2217&top_left_x=1303)

We can show that any branch of log is analytic - "easy" to show using the polar coordinate form of the Cauchy-Riemann equations:

If $u$ and $v$ are the real and imaginary parts of $f$, then $f$ is analytic at $z \Longleftrightarrow$

$$
\eqa{
r u_{r} &=v_{\theta} \quad r v_{r}=-u_{\theta} \\
\log \lp r e^{i \theta}\rp&= \ln r+i \theta
}
$$

for appropriate range of values. Here

$$
u(r, \theta) = \ln r \sands v(r, \theta)=\theta
$$
$\Longrightarrow$
\eqa{
r u_{r}=r \frac{1}{r}=1=v_{\theta} \\
& r v_{r}=0=-0=-u_{\theta}
}
$$

$\Longrightarrow\quad {}$ log is analytic.

---

### Complex trigonometric functions

By definition, we have

$$
e^{i \theta}=\cos \theta + i \, \sin \theta \qquad \qquad \forall \ \theta \in \R.
$$

Can we manipulate this expression range of
to get expressions that 

- are already defined for complex input, with known behavior,and 

- have some key properties of the real trigonometric functions cosine and sine?

We have the complex exponential, so LHS $e^{i 0}$ makes sense if we replace $\theta$ with $z \in \C$.

Temporarily regarding $\cos z$ and $\sin z as symbols, not function evaluations, we can regard

$$
e^{i \, z} = \cos z + i \, \sin z
$$

as an equation involving $\cos z$ and $\sin z$.

---

#### Require that cosine be an even function and sine be odd

Find a companion equation involving $\cos z$ and $\sin z$ if we assume 

$$
\cos (-z) = \cos z \sands \sin (-z )= -\sin z 
$$

then solve that pair of equations for $\cos z$ and $\sin z$.

We have

$$
\eqa{
e^{i z} & =\cos z+i \sin z \\
e^{-i z} & =\cos (-z)+i \sin (-z) \\
& =\cos z-i \sin z
}
$$

add:

$$
\eqa{
e^{i z} + e^{-i z} & =2 \cos z \\
\Longrightarrow \cos z & =\frac{e^{i z}+e^{-i z}}{2}
}
$$

subtract:

$$
\eqa{
& e^{i z}-e^{-i z}=2 i \sin z \\
& \Longrightarrow \sin z=\frac{e^{i z}-e^{-i z}}{2 i} .
}
$$

---

Do these expressions actually satisfy our even/odd assumption?

$$
\eqa{
\cos (-z) & =\frac{e^{i(-z)}+e^{-i(-z)}}{2}=\frac{e^{-i z}+e^{i z}}{2} \\
\sin (-z) & =\frac{e^{i(-z)}-e^{-i(-z)}}{2 i}=\cos z \\
& =\frac{e^{-i z}-e^{i z}}{2 i}=-\sin z
}
$$
*Yes!*
<Spacer />

What about $\cos^{2} z + \sin^{2} z$?

$$
\eqa{
\cos^{2} z+\sin^{2} z & =\lp \frac{e^{i t}+e^{-i t}}{2}\rp^{2}+\lp \frac{e^{i t}-e^{-i z}}{2 t^{i}}\rp^{2}\\
&= \frac{\lp e^{i z}+e^{-i z}\rp^{2}-\lp e^{i z}-e^{-i z}\rp^{2}}{4} \\
&=e^{2 i z t}+2 e^{i z} e^{-i z}+e^{2 i z t} \\
& \quad \frac{-\lp e^{2 i z t}-2 e^{i z} e^{-i z}+e^{-3 i z}\rp}{4} \\
& =e^{i z} e^{-i z} \\
&=1.
}
$$

---

### Harmonic conjugates

Construct harmonic conjugate of a given harmonic function $u$ on a simply connected (no holes) domain $\Omega$. Need harmonic function $v$ on $\Omega$ s.t.

$$
v_{x}=-u_{y} \quad \text { and } \quad v_{y}=u_{x}
$$

Variant of Fundamental Theorem of Calculus, given $C^{1}$ function $V$, precewise smooth carve $r$, with endpoints $Z_{0}$ and $Z$, then $v(z)-v\lp z_{\alpha}\rp=\int_{\gamma} d v$

$$
=\int_{\gamma}\lp v_{x} d x+v_{y} d y\rp
$$

We don't know $v$ yet, but can use this result as a guide to constructing a function $v$, replacing $v_{x}$ with $-u_{y}$ and $v_{y}$ with $u_{x}$, since we want those derivatives to be equal so that $u + i \, v$ satisfies the Caucy-Riemann equations.

---

Pretend for now that we have a "black box" path generator $\Gamma$, in other words
a map $\Gamma$ that assigns to any pair of points $z_{0}$ and $z, z_{0}, z \in \Omega$, a piecewise smooth curve $\Gamma\lp z_{0}, z\rp$ in $\Omega$ with endpoints $z_{0}$ and $z$.

Choose a starting point $z_{0} \in \Omega$, define

$$
v(z):=\int_{\Gamma\lp  z_{0}, z\rp}\lp -u_{y} d x+u_{x} d y\rp .
$$

Note: $-u_{y} d x+u_{x} d y=? ?$
Recall: the vector ( $u_{x}, u_{y}$ ) is called the gradient of U.
The vector $\lp -u_{y}, u_{x}\rp$ is perpendicular to the gradient.
What, if we consider (- $u_{y}, u_{x}$ ) evaluated on the boundary of a domain?

If $\sigma:[a, b] \rightarrow \R^{2}$ parametrizes the boundary of a domain $\widetilde{\Omega} \leq \Omega$, then the vector $\dot{\sigma}(k)$ is tangent to' $\partial \widetilde{\Omega}$ at $\sigma(t)$ and $\lp u_{x}(\sigma(A)), U_{y}(\sigma(r))\rp \cdot \dot{J}(t)$

$$
\begin{gathered}
=\frac{d}{d t} u(\sigma(t)) \\
-u_{y} d x+u_{x} d y=\frac{\partial u}{\partial n} d s
\end{gathered}
$$

$$
\Longrightarrow v(z)=\int_{\Gamma\lp z_{0}, z\rp} \frac{\partial u}{\partial n} d s .
$$

$$
\frac{\partial u}{\partial r}=\nabla u \cdot v .
$$

---

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-074.jpg?height=579&width=993&top_left_y=361&top_left_x=1094)

Since we don't usually have a nice black box curve generator 
That isn't actually an obstacte, since we can show that the integral is path independent if $u$ is harmonic. 
Given two curves $\gamma$ and $\tilde{f}$ with end points $z_{0}$ and $\tilde{\gamma} z_{1}$ Let $\gamma-\gamma$ denote the concatenation of $\gamma$ and the reversal of $\tilde{\gamma}$.

This gives a closed piecewise smooth curve.

Note:

$$
\int_{\gamma-\tilde{\gamma}} \text{anything}
=\int_{\gamma} \text{anything}
- \int_{\tilde{\gamma}} \text{anything}.
$$

---

Since $\gamma-\tilde{\gamma}$ is closed, we can apply the
Inside-Outside Theorem to $\int_{j-\delta} \frac{\partial u}{\partial n} d s$ to.... show that 
$$
\int_{\gamma i \hat{r}} \frac{\partial u}{\partial n} d s=0
$$ 
and hence

$$
\int_{\gamma} \frac{\partial u}{\partial n} d s=\int_{\gamma} \frac{\partial u}{\partial k} d s
$$

Inside-Outside Theorem says that

$$
\int_{\partial \widetilde{\Omega}} \frac{\partial u}{\partial n} d s=\iint_{\widetilde{\Omega}} \Delta u \, dx \, dy .
$$

Since $u$ is harmonic, $s_{u} \equiv 0$, so

---

$$
\int_{\partial \tilde{\Omega}} \frac{\partial u}{\partial n} d s=\iint_{\widetilde{\Omega}} O d x d y=0 .
$$

$\Longrightarrow \int_{j} \frac{\partial u}{\partial n} d s=\int_{\delta} \frac{\partial u}{\partial k} d s$, so we get
the same function $v$ for any choice of $\Gamma\lp z_{0}, z\rp$.

Changing $z_{0}$ changes $v$, but just by a constant.

If $v$ is a harmonic conjugate of $u$, so is $v+c$ for any $c \in \R$.

We now have a well-defined $v$, but is it a harmonic conjugate of $u$?

Need to check that $v$ is harmonic and $u, v$ satisfy the Cauchy-Riemann equations.

Partial derivatives of $v$?

$$
\eqa{
& V_{x}(x, y)=\left.\frac{d}{d \varepsilon} V(x+\varepsilon, y)\right|_{\varepsilon=0} \quad \Omega \\
& \text { Take stanting point }(x, y), \quad\binom{\Omega}{\vec{x}, y)}
}
$$

given $\varepsilon>$ sut. $(x+t y) \in \Omega$ if $|t|<\varepsilon$, need curve $\sigma_{t}$ with end points $(x, y)$ and $(x+t, y) . \quad \sigma_{t}:[0, t] \rightarrow \Omega$,

$$
\sigma_{t}(s):=(x+s, y)
$$

$$
v(x+t, y)=\int_{0}^{t}\lp -u_{y}\lp \sigma_{t}(s)\rp, u_{x}\lp \sigma_{F}(s)\rp\rp
$$

$$
\eqa{
& \dot{\sigma_{t}}(s)=\frac{d}{d s}(x+s, y)=(1,0) \\
\Longrightarrow & \lp -u_{y}, u_{x}\rp \cdot \dot{\sigma}_{t}=\lp -u_{y}, u_{x}\rp \cdot(1,0)=-u_{y} \\
\Longrightarrow & v(x+t, y)=-\int_{0}^{t} u_{y}\lp \sigma_{t}\lp w^{\prime}\rp\rp d s
}
$$

setting $t=\varepsilon$ and differentiating, w- have $\left.\frac{d}{d \varepsilon} V(x+\varepsilon, y) /_{\varepsilon=0}=-U_{y}(x+\varepsilon, y)\rp$

$$
=-u_{y}(x, y) \quad \varepsilon=0
$$

by FTC.
To compute $V_{y}$, use vertical curves
Given $(x, y), t$, define $\tau_{t}:[0, t] \rightarrow \R^{2}$

$$
T_{t}(s):=(x, y+s),
$$

Let $\tau_{t}$ be our parametrization of the line segment from $(x, y)$ to $(x, y+t)$.
Analogelar cale $\Longrightarrow v_{y}=u_{x}$.
$\Longrightarrow C-R$ egas are satistivel.
Is $v$ harmonve?

$$
\eqa{
\Delta v & =v_{x x}+v_{y y} \\
& =\lp v_{x}\rp_{x}+\lp v_{y}\rp_{y} \\
& =\lp -u_{y}\rp_{x}+\lp u_{x}\rp_{y} \\
& =-u_{y x}+u_{x y} \\
& =0
}
$$

Since mixed portials commute so Av is harmonic.
$\Longrightarrow V$ is a harmonic conjugate of $U$.
If $\Omega$ is not simply cornecter, di-fferent poths will give different results if their difference encloses missing "territory"
$\gamma$ and $\gamma$
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-078.jpg?height=404&width=1116&top_left_y=2123&top_left_x=766)
give samo result
$\tilde{\eta}$ gives a dilf (fypiza/S)

---

## Complex line integrals

### Complex line integrals

Given a curve $\Gamma \subseteq \Omega, \Omega$ a domain $\mathbb{P}$, and a continuous furction fors, "'ll define the complex line integnal $\Gamma f(z) d z$.
or strop from familiar case of real ine integrals in $\R^{2}$ :
et $u$ and $v$ denote the real and imaginary parts of $f$ so that $f=u+i v$.

$$
=x+i y \Longrightarrow d z=d x+i d y
$$

$$
\eqa{
\Longrightarrow f(z) d z= & u(z)+i v(z))(d x+i d y) \\
= & (u d x-v d y) \\
& +i(v d x+u d y)
}
$$

Hence if we regard $\Gamma$ both as a curve in $\C$ and a curve in $\R$, and treat $u$ and $v$ as functions on $\R^{2}$, then we can define

$$
\eqa{
\int_{\Gamma} f(z) d z= & \int_{\Gamma}(u d x-v d y) \\
& +i \int_{\Gamma}(v d x+u d y)
}
$$

LHS is in the complex selting (new RIHS is in the $\R^{2}$ setting (17ath 23B material
"Rich" structure of analghe functions will simplify calculations when integrating analytic fors or their derivatives.
Line integral analog of the Fundamente Theorem of Calcular,

Recall from $1^{5 t}$ year colculus that the FTC relates differentiation and integration.
If $f: \R \rightarrow \R$ is cont. differentiable then $\int_{a}^{b} f^{\prime}(x) d x=f(b)-f(a)$.
Alternative phrssing; if $g$ is cont, and $G$ is an anti-derivanive of $g$, then

$$
\int_{a}^{b} g(x) d x=G(b)-G(a) .
$$

In the complex setting, need to consider the possibility of path dependence, but aralyticity will be strong enough to guarantee path-independence.
Given $\Gamma$ in $\Omega \subseteq \C$ with endpoints $z_{0}$ and $z_{1}$ (start at $z_{1}$, end a $+z_{1}$ ). and an analytic function $F$ on $\Omega$, claim that

$$
\int_{\Gamma} F^{\prime}(z) d z=F\lp z_{1}\rp-F\lp z_{0}\rp
$$

Pfr let U and V denote the real \& iniginary parts of $F$.
$F$ analgtic $\Longrightarrow U$ and $V$ satis fo the Cauchy-Riemann equs:

$$
U_{x}=V_{y}
$$

$$
U_{y}=-V_{x} .
$$

Let $f:=F^{\prime}$ and $u, v$ be the read timaginary parts of $f$, so that

$$
\eqa{
\int_{\Gamma} F^{\prime}(z) d z= & \int_{\Gamma} f(z) d z \\
= & \int_{\Gamma}(u d x-v d y) \\
& +i \int_{\Gamma}(v d x+u d y) .
}
$$

Expres $u$ and $v$ in terms of partials of $U$ and $V$

$$
\eqa{
u & =U_{x} \\
& =V_{y}
}
$$

$$
\eqa{
v & =V_{x} \\
& =-U_{y}
}
$$

Choose expressions for $u$ and $v$ to use above so as to get "exact" differentials.

$$
\eqa{
\int_{\Gamma}(u d x-v d y) & \\
& =\int_{\Gamma}\lp U_{x} d x-\lp -U_{y}\rp d y\rp \\
& =\int_{\Gamma}\lp U_{x} d x+U_{y} d y\rp \\
& =\int_{\Gamma} d U .
}
$$

Analogausly, $\int_{p}(V d x+u d y)$

$$
\eqa{
& =\int_{\Gamma}\lp V_{x} d x+V_{y} d y\rp \\
& =\int_{\Gamma} d V
}
$$

50
Why is this helpful?
In vector calculus, see that line integrals of exact differentials are "part independent", in other and

$$
\eqa{
& \int_{\Gamma} d U=U\lp z_{1}\rp-U\lp z_{0}\rp \\
& \int_{\Gamma} d V=r\lp z_{1}\rp-V\lp z_{0}\rp,
}
$$

so $\int_{\Gamma} F^{\prime}(z) d z=U\lp z_{1}\rp-U\lp z_{0}\rp$

$$
\eqa{
& +i\lp V\lp z_{1}\rp-V\lp z_{d}\rp\right. \\
= & F\lp z_{1}\rp-F\lp z_{0}\rp .
}
$$

Revisit exact differtials:
If $\sigma:[a, b] \rightarrow \R^{2}$ is a parametrization of $\Gamma$, with $z_{0}=\sigma(a)$ and $z_{1}=\sigma(b)$, then

$$
\eqa{
\int_{\Gamma} d U & =\int_{\Gamma}\lp U_{x} d x+U_{y} d g\rp \\
& =\int_{a}^{b}\lp U_{x}(\sigma(s)) \sigma_{1}^{\prime}(s)\right. \\
& \left.+U_{y}(\sigma(s)) \sigma_{2}^{\prime}(s)\rp d s
}
$$

where $\sigma$, is the 1 st component of $\sigma$,

$$
\eqa{
& \sigma_{2} \\
& =\int_{a}^{b}\left\langle\nabla U(\sigma(s)), \sigma^{\prime}(s)\right\rangle d s \\
& =\int_{a}^{b}(U \cdot \sigma)^{\prime}(s) d s
}
$$

$$
\eqa{
& U(\sigma \sigma:[a, b] \rightarrow \R \\
& \eqa{
F T C \Longrightarrow \int_{\sigma}^{b} & (U \cdot \sigma)(s) d s \\
& =(U \sigma)(b)-(U \cdot \sigma)(a) \\
& =U(\sigma(b))-U(\sigma(a)) \\
& =U\lp z_{1}\rp-U\lp z_{0}\rp .
}
}
$$

Note: $\left\langle\nabla U(\sigma(s)), \sigma^{\prime}(s)\right\rangle$

$$
\eqa{
& =\text { directional derivative of } \\
& U \text { at } \sigma(s) \text { in the } \\
& \text { direction of } \sigma^{1}(s)
}
$$

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-085.jpg?height=810&width=803&top_left_y=688&top_left_x=208)

$$
\eqa{
& \left\langle\nabla U(\sigma), \sigma^{\prime}(s)\right\rangle \\
& \text { gives infiniterimal } \\
& \text { change in } U \text { as } \\
& \text { we move along } \Gamma
}
$$

Strategy :
Given a line integral $\int_{p} f(z) d z$, seek an analytic function $F$ such that $f=F^{\prime}$, then we FTC.
Example $f(z)=\sin 2 z$.

$$
\Gamma=\text { graph of } \eqa{
g(x)=x^{4} & +5 x^{3}-6 x^{2} \\
& -2 x+8
}
$$

over the interval $[-2,2]$
where we regard 17 as a curve on $\R^{2}$. in $\C: \Gamma^{2}\{x+i g(x):-2 \leq x \leq 2\}$
$C_{a n}$ we avoid parametrizing $\Pi$ and conputing the integral "bare hands"?
If $f$ is the derivative of an aralytic function, ges.
'Recall that $\sin z=\frac{e^{i z}-e^{-i z}}{2 i}$
which is araigation.
Does sin2z have an analyto anti-derivative?

$$
f(z)=\frac{l}{17}\lp -\frac{1}{2} \cos 2 z\rp,
$$

and $F(z)=-\frac{1}{2} \cos 2 z$ is also analytit.
Hence our theorem ⇒

$$
\eqa{
\int_{\Gamma} \sin 2 z d z & =\int_{\Gamma} F^{\prime}(z) d z \\
& =F\lp z_{1}\rp-F\lp z_{0}\rp,
}
$$

where $z_{a}$ and $z_{i}$ are the endptr of $l$

Find $z_{0}$ and $z_{1}$ :

$$
\begin{gathered}
z_{0}=-2+i g(-2) \quad z_{1}=2+i g(2) \\
g(-2)=16+(-40)-24-(-4)+8=-36 \\
g(2)=16+40-24-4+8=36 \\
\Longrightarrow z_{0}=-2-3 \sigma_{i} \quad z_{1}=2+3 \sigma_{i} \\
\Longrightarrow \int_{p} \sin 27 d z=-\frac{1}{2} \cos 2\lp -2-3 \sigma_{i}\rp \\
=\lp -\frac{1}{2} \cos 2\lp 2+3 \sigma_{i}\rp\rp \\
=1(-1(3)-F(3) 1)
\end{gathered}
$$

$\cos z$ even $\Longrightarrow F(z)$ is also even Since $z_{0}=-z_{L}$

$$
\begin{gathered}
\Longrightarrow F\lp z_{0}\rp=F\lp z_{0}\rp=F\lp z_{1}\rp \\
\Longrightarrow F\lp z_{1}\rp-F\lp z_{0}\rp=0 \\
\Longrightarrow \int_{p} \sin 2 z d z=0 .
\end{gathered}
$$

Need to do bare haves.

$$
\int_{C(0 ; R)} \frac{1}{z} d z
$$

why?
"Wanna be anti-derivative" is log z, which isn't defined at 0 .

## Latro to the Cauchy Integral Theorem

Result that lets as see that on integral over a clased curve equals $O$.
Termindogy: the interior of a Dordon curve $\Gamma$, denoted int $\Gamma$, is the bounded domain with boundary $\Gamma$.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-088.jpg?height=395&width=825&top_left_y=956&top_left_x=1135)

Cauchy Integral Theomen
II $f$ is analytic on a domain $\Omega$ and $\Gamma$ is a Jordan curve contained in $\Omega$ with int $T$ also contained in $\Omega$, then

$$
\int_{\Gamma} f(z) d z=0 .
$$

When can't we apply the CIT? II int $\Gamma$ isn't contained in $\Omega$

For example.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-089.jpg?height=717&width=1442&top_left_y=48&top_left_x=591)
int $\Gamma$ is not a subset of $\Omega$ in this case - $\Gamma$ wraps areund a "hole" in $\Omega$, so CIT can't be used.
Pf: We've alreadly shown that if $f=u r i v$ for real-valued functions $u$ and $V$, then

$$
\eqa{
\int_{\Gamma} f(z) d z=\int_{\Gamma}(u d x & -v d y) \\
& +i \int_{\Gamma}(v d x+u d y)
}
$$

where $u$ and $v$ are interpreted as frus on subsets of $\R^{2}$.
Green's Theorem ⇒

$$
\eqa{
\int_{\Gamma}(u d x-v d y) & =\int_{\text {int }}\lp -v_{x}-u_{g}\rp d x d y \\
= & -\int_{\text {int }}(\underbrace{v_{x}+u_{y}}_{\equiv 0}) d x d y
}
$$

## since $u$ and $v$. satisfy Caueby-Riemann eqns

$$
=0
$$

Analogeusly, $\int_{\Gamma}(v d x+u d y)$

$$
\eqa{
& =\int_{\text {intr }}(\underbrace{u_{x}-v_{y}}_{\equiv 0}) d x d y \\
& =0 .
}
$$

Very, very helpful result if $f$ is messy, for example, if $f$ is a composition of messy analgtic functions.
Let $g(x+y i):=e^{x}(\cos y+i \sin y)$
and $h()=\sin ^{3} z$,
then $g$ and $h$ are both anolstie, buth are dehned on all of $\mathbb{T}$, so $f:=$ goh and $\tilde{f}:=$ hog are both arralgtic or $\C$.
⇒ For ang Jordan curve $\Gamma$,

$$
\begin{array}{r}
\int_{r} g(h(z)) d z=0 \text { and } \int_{r} \underbrace{h(g(z))}_{=\sin ^{3}\lp e^{x}(\cos y\right.}(z=0, \\
r(n \sin y))
\end{array}
$$

If you're given a non-closed curve $\tilde{\Gamma}$, and integrating a given aralstic for f along $\bar{P}$ would be unpleasant,
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-091.jpg?height=794&width=941&top_left_y=1001&top_left_x=1099)
you can c onstruct a Jordan curve $\Gamma=\tilde{\Gamma}+\tilde{\Gamma}$, invace the CIT to show that

$$
\eqa{
0 & =\int_{\Gamma} f(z) d z \\
& =\int_{\tilde{\Gamma}_{+}} \approx f(z) d z \\
& =\int_{\tilde{\Gamma}} f(z) d z+\int_{\widetilde{\Gamma}} f(z) d z,
}
$$

so

$$
\int_{\tilde{\Gamma}} f(z) d z=-\int_{\tilde{\Gamma}} f(z) d z .
$$

Useful technical result:

## ML - inequality

This result assumes much less than CIT, so gives less sharp information, but more widely applicable
Let $\Gamma$ be a curve of length $L$.
If $f$ is continueus on a domain containing $\Gamma$ and $f$ is bounded on $\Gamma$, so that $\exists M>0$ s.t.

$$
|f(z)| \leq M \quad \forall z \in \Gamma .
$$

Then $\left|\int_{\Gamma} f(z) d z\right| \leq \int_{\Gamma}|f(z)||d z|$

$$
\leq M L,
$$

where $|d z|=|\dot{z}(t)| d t$ for some parametrization of $\Gamma$.
Real anolog: $\left|\int_{a}^{b} f(x) d x\right| \leq \int_{a}^{b}|f(x)| d x$ if $a \leq b$
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-093.jpg?height=458&width=909&top_left_y=96&top_left_x=143)
carcellation
occurs if $f$
changer sigh or $[a, b]$
inequality striet in this cose
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-093.jpg?height=1168&width=1168&top_left_y=760&top_left_x=179)
no cancellation
if $f$ is
always non -
negative or
always nonpositive on
$[a, b]$
equality in tho case.

Pf: Key trick : wse the polar coordinate representation $\circ \mathcal{L} \quad I:=\int_{\Gamma} f(z) d z$.
"Rotate" the integral to get a real expression equal to III.

If $I=|I| e^{i \theta}$, then

$$
e^{-i \theta} I=e^{-i \theta}|I| e^{i \theta}=|I| .
$$

Chocse a parametrization $z:[a, b] \rightarrow \C$ of $\Gamma$.
Let $U_{(t)}$ and $V(t)$ dencte the real and imaginary parts of

$$
e^{-i \theta} f(z(t)) \dot{z}(t) .
$$

Then, since $|I| \in \R$ and

$$
\eqa{
& \int_{a}^{b} U(t) d t+\tau \int_{a}^{b} V(t) d t \\
& =\int_{a}^{b}\lp e^{-i \theta} f(z(t)) \dot{z}(t)\rp d t \\
& =e^{-i \theta} \underbrace{\int_{\Gamma} f(z) d z}_{I} \\
& =|I| .
}
$$

$$
\eqa{
& \Longrightarrow \int_{a}^{b} V(t) d t=0 . \\
& \Longrightarrow|I|=\int_{a}^{b} U(t) d t \text { and } O=\int_{a}^{b} V(t) d t .
}
$$

We've now just working with the integral of the real-valued function $U=[a, b] \to \R$.
Know that $\left|\int_{a}^{b} U(t) d t\right| \leq \int_{a}^{b}|U(t)| d t$
On the other hand,

$$
U(t)+i V(t)=e^{-i \theta} f(z(t)) \dot{z}(t)
$$

$$
\eqa{
\Longrightarrow U(t)^{2}+V(t)^{2} & =|U(t)+i V(t)|^{2} \\
& =\left|e^{-i \theta} f(z(t)) \dot{z}(t)\right|^{2} \\
& =\underbrace{\left|e^{-i \theta}\right|^{2}}_{=1} \mid f\lp \left.z(t)\right|^{2}|\dot{z}(t)|^{2}\right.
}
$$

$$
\eqa{
& \Longrightarrow|U(t)+i V(t)|=|f(z(t))||\dot{z}(t)| \\
& \Longrightarrow|U(t)| \leq \sqrt{U(t)^{2}+V(t)^{2}} \\
& =|U(t)+i V(t)| \\
& =|f(z(t))| \dot{z}(t) \mid
}
$$

$$
\Longrightarrow|I| \leq \int_{a}^{b}|U(t)| d t
$$

$$
\eqa{
& \leq \int_{a}^{b}|f(z(t))||\hat{z}(t)| d t \\
& =\int_{\Gamma}|f(z)||d z|
}
$$

which proves the $1^{\text {st }}$ part of theorem.
Now use the bound $|f(z)| \leq M$ Ser $z \in \Gamma$.

$$
\eqa{
\Longrightarrow|I| & \leq \int_{\Gamma} M|d z| \\
& =M \underbrace{\int_{\Gamma}|d z|}_{\Gamma \mid \text { ength of } \Gamma} \\
& =M L .
}
$$

## Cauchy Integral Theorem + Formula

From Friday:
Cauchy Integral Theorem
If $f$ is analghc on a domain $R$ and $\Gamma, i s$ a closed Jordan curve in $\Omega$ with int $\Gamma$ also in $\Omega$, then

$$
\int_{\Gamma} f(z) d z=0 .
$$

Generalize by relaxing our assumptions about $\Gamma$ and $\Omega$ :
Key result we'll ase but not prove:
Strong Cauchy Integral Theorem Let $\mathcal{f}$ be analytic on $\Omega$ and $\Gamma$ by a closed curve contained in $\Omega$ which can be "shrunk" to a point without ever leaving $\Omega$. Then $\int_{p} f(z) d z=0$. What is meant by "shrinking"?

Consider a family $\gamma_{s}, 0 \leq s \leq 1$, of closed curres in $\Omega$, with $\Gamma=\gamma_{0}$ and $\gamma_{1} \equiv$ constant in $\Omega$; if that family changer "nicelg'' as 5 varies, that family is a "shrinking ${ }^{2}$ of $\Gamma$ to a point.
Rough sketch.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-098.jpg?height=1129&width=1550&top_left_y=994&top_left_x=104)

No curve can leave 2 !
Case of a curve that can't be shrunk to a point:
$\Omega=$ oper annaks $\{z \in \C:|<|z|<2\}$
$\Gamma$ can't be shrouk
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-099.jpg?height=624&width=896&top_left_y=294&top_left_x=1075)
to a point without leaving $\Omega$
Can shrink $\Gamma$ onto the inner boundar mer
If $\Omega$ is simply connected, that means that every closed curve in $\Omega$ can be shnank to a point.
Examples: Disks are both connecter and simply connected.
Annuli are connected, but not simply connected
How about
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-099.jpg?height=339&width=1245&top_left_y=2350&top_left_x=607)
where $\Omega$, s shaded.

Neither connected nor simply connected. What about non-Jordan curves?
Decompose into a "sum" of Jordan curves, where the "sum" is the union of the curves. The name sum comes from integration,

$$
\int_{\Gamma_{1}+\Gamma_{2}} f(z) d z=\int_{\Gamma_{1}} f(z) d z+\int_{\Gamma_{2}} f(z) d z .
$$

Sketch of example (tidred up):
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-100.jpg?height=469&width=1518&top_left_y=988&top_left_x=386)

$$
\Gamma=\Gamma_{1}+\Gamma_{2}+\Gamma_{3}
$$

Compare to Figure $4.5(p / 60)$ in Flanrgan: $\Gamma_{1}+\Gamma_{3}$ is equivalent to a figure 8 . One lobe is large + jagged, but it's still tepologicalls the same.
$\Gamma_{1}+\Gamma_{2}$ is equivalent to the right haned picture in Figure 4.5

If $f$ is anobitic on $\Omega$ and $\Gamma_{1}, \Gamma_{2}$ are piecewse-smooth curves connecting $z_{0}$ and $z_{1}$, all lying in $\Omega$, and such that all points contained in the domain bounded by $\Gamma_{1}-\Gamma_{2}$ lie in $\Omega$, then $\int_{\Gamma_{1}} f(z) d z=\int_{\Gamma_{2}} f(z) d z$.
Why? Above arguments show that

$$
\eqa{
0 & =\int_{\Gamma_{1}-\Gamma_{2}} f(z) d z \\
& =\int_{\Gamma_{1}} f(z) d z-\int_{\Gamma_{2}} f(z) d z
}
$$

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-101.jpg?height=440&width=744&top_left_y=1804&top_left_x=384)
To get a closeo curve, need to "subtract" $P_{2}$ fron $\Gamma_{1}$, i.e. reverse orientation.

Consequence:
If $\Omega$ is simply connected (no holes)
and $z_{0}$ and $z$ are points of $\Omega$. Given anolstio $f$ on $\Omega$, we can dietm a furction $F(z):=\int_{z_{0}}^{z} f(z) d z$,
where $\int_{z}^{z} f(z) d z$ means the integral along any piecewise shooth curve connecting $Z_{0}$ and $Z_{0}$
The function $F$ is continueus.
Why is F well-defined?
Appls previum result dillference of integrals along different curves is 0, so all paths staging in $\Omega$ give same result.
Why is $F$ continuous?
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-102.jpg?height=516&width=668&top_left_y=1972&top_left_x=486)

$$
F(w)-F(z)=?
$$

Recall $F$ is continuew at $z \Longleftrightarrow$
$F(w)$ is defined and equals $F(z)$.
Choose a "good" curve for evaluating F(w).
If $\Gamma_{1}$ joins zo to $z$, then let $\Gamma_{2}$ be a straight line from $z$ to $W$ and take $\Gamma_{1}+\Gamma_{2}$ as the curve from $z_{0}$ to $n$
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-103.jpg?height=463&width=648&top_left_y=851&top_left_x=278)
Why is this possible?? What do we need to know about $w^{2}$
If $W$ is an anbitrary point in $\Omega$, this may not worle.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-103.jpg?height=357&width=374&top_left_y=1778&top_left_x=1057)
not contained in $\Omega$ !

Key thing: $w$ can be assumed to bo very, very close to $Z$, since we're corrouting the limit $\lim _{n \rightarrow 2} F(w)$.
Why does this work if $w$ is very close to $z^{2}$

Domains are open sets, so... $\exists r>0$ s.t. the disk $D(z ; r) \subseteq \Omega$. Only considen I writhin that disk.
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-104.jpg?height=734&width=851&top_left_y=570&top_left_x=310)

Let $\Gamma_{2}$ be the radial vector from $z$ to $w$.

$$
\eqa{
F(w) & =\int_{z_{0}}^{w} f(z) d z \\
& =\int_{\Gamma_{1}+\Gamma_{2}} f(z) d z \\
& =\int_{\Gamma_{1}} f(z) d z+\int_{\Gamma_{2}} f(z) d z \\
& =F(z)+\int_{\Gamma_{2}} f(z) d z \\
\Longrightarrow \mid F(w) & \left.-F(z)|=| \int_{\Gamma_{2}} f(z) d z\rp
}
$$

To show $\lim _{w \rightarrow z} F(\omega)=F(z)$, NTS that given $\varepsilon>0$, $\exists \delta>0$ s.t.

$$
|w-z|<\delta \Longrightarrow|F(w)-F(z)|<\varepsilon .
$$

Can use ML inequality.
If $|f(p)| \leq M$ for $p \in D(z, r)$ ie. $p$ s.t. $|p-z|<r$,
then the ML inequality ⇒

$$
\eqa{
\left|\int_{\Gamma_{2}} f(\eta) d z\right| & \leq M \text { length } \Gamma_{2} \\
& =M|w-z|
}
$$

since $T_{2}$ is assumed to be the straight I ine segment from $z$ to 10
So, given a bound $M$, we can take

$$
\delta=\frac{\varepsilon}{M},
$$

since $|F(w)-F(z)|=\left|\int_{F_{2}} f(z) d z\right|$

$$
\leq M|w-z| .
$$

Why is there a bound M for saff. small r?
Continuity of $f \Longrightarrow$

## Cauchy Integral Formula

Consider an analytic function $f$ on a domoin $\Omega$, a Oordan curve $\Gamma$ contained in $\Omega$ and with int $\Gamma$ containal in $\Omega$
If $z_{0} \in$ int $\Gamma$, then

$$
f\lp z_{0}\rp=\frac{1}{2 \pi i} \int_{\Gamma} \frac{f(z)}{z-z_{0}} d z
$$

![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-106.jpg?height=925&width=978&top_left_y=854&top_left_x=1044)

Pf: Step I: massage curve.
Replace $\Gamma$ with a cincle $C\lp t_{0} ; r\rp$ centered at $z_{0}$, with r suthorently small that $\overline{D\lp z_{0} ; r\rp} \leq$ int $\Gamma$
Previous stated, but not proved, result

$$
\Longrightarrow \int_{\Gamma} \frac{f(z)}{z-z_{0}} d z=\int_{C\lp z_{0} ; r\rp}^{0} \frac{f(z)}{z-z_{0}} d z
$$

since $f$ aralytic and $\frac{1}{z-z_{0}}$
analgtic except at $z_{0}$.
Since we can deform $\Gamma$ ante $C\lp z_{0}, p\rp$ with passing through Zo, all's OK.
Note: We can shrink the radius $r$ of $C\lp Z_{0} ; r\rp$ as much as we lik without changing the value of the integrate
Step 2: Massage function.

$$
f(z)=f\lp z_{0}\rp+(\underbrace{f(z)-f\lp z_{0}\rp}_{\text {numerafor }})
$$

a difference quotient

$$
\Longrightarrow \frac{f(z)}{z-z_{0}}=f\lp z_{0}\rp \frac{1}{z-z_{0}}+\frac{\frac{f(z)-f\lp z_{0}\rp}{z-z_{0}}}{d f f-q u 0}
$$

Integrate first term:

$$
\int_{C\lp z_{0} ; r\rp}\lp f\lp z_{0}\rp \frac{1}{z-z_{0}}\rp d z=f\lp z_{0}\rp \int_{C\lp z_{0} ; r-1\right.} \frac{d z}{z-z_{0}}
$$

Use polar coards centered at Zor

$$
\eqa{
& z=z_{0}+r e^{i \theta} \Longrightarrow d z=r i e^{i \theta} d \theta \\
& \text { and } z-z_{0}=r e^{i \theta}, s c \frac{d z}{z-z_{0}}=\frac{p i e^{i \theta} d \theta}{p e^{i \theta}} \\
& \eqa{
\Longrightarrow \int_{C\lp z_{0} ; r\rp} \frac{d z}{z-z_{0}} & =\int_{0}^{2 \pi} i d \theta \\
& =2 \pi i \cdot f\lp z_{0}\rp
} \\
& \Longrightarrow \text { first term }=2 \pi i \cdot d \theta
}
$$

We s now have

$$
\eqa{
\frac{1}{2 \pi r} \int_{\Gamma} & \frac{f(z)}{z-z_{0}} d z \\
& =\frac{1}{2 \pi r}(\text { first term +second term }) \\
& =f\lp z_{0}\rp+\frac{\text { second term }}{2 \pi r}
}
$$

⇒ need to show that second term $=0$.

$$
\eqa{
& C \text { lain: } \int_{C\lp z_{i} ; r\rp} \frac{f(z)-f(z)}{z-z_{e}} d z \rightarrow 0 \\
& \text { as } r \rightarrow 0 \text {. }
}
$$

$f$ is analstie, and hence continuous, so, given $\varepsilon>0 \quad \exists \delta>0$ s.t.

$$
\left|z-z_{d}\right|<\delta \Longrightarrow\left|f(z)-f\lp z_{0}\rp\right|<\varepsilon .
$$

Hence $r<\delta \Longrightarrow$ if $z \in C\lp z_{0}, r\rp$, then

$$
\eqa{
& \left|z-z_{0}\right|=r<\delta \text {, so }\left|f(z)-f\lp z_{0}\rp\right|<\varepsilon \\
& \Longrightarrow\left|\int_{C\lp z_{0} ; r\rp} \frac{f(z)-f\lp z_{0}\rp}{\left.z-z_{0}\rp} d z\right| \\
& \leq \int_{C\lp z_{0} ; r\rp}\left|\frac{f(z)-f\lp z_{0}\rp}{z-z_{0}}\right||d z| \\
& <\varepsilon \int_{C\lp z_{0} ; r\rp} \frac{|d z|}{\left|z-z_{0}\right|} \\
& \quad=2 \pi \varepsilon .
}
$$

Since $\varepsilon$ is arbitrary, ⇒

$$
\left|\int_{C\lp z_{0} ; r\rp} \frac{f(z)-f(z)}{z-z_{0}} d z\right|=0 .
$$

Example 1 Compute $\int_{\Gamma} \frac{z^{3}}{(z-c)} d z$
If we want to
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-109.jpg?height=608&width=959&top_left_y=1932&top_left_x=1060)
use CIF, take $f(z)=z^{3}$ which is analytic on $\C$ ✓ ie int $\Gamma$, so OK

⇒ CIF can be used, and

$$
f(i)=\frac{1}{2 \pi i} \int_{\Gamma} \frac{f(z)}{z-i} d z .
$$

Equivalently,

$$
\eqa{
\int_{\Gamma} \frac{f(z)}{z-i} d z & =2 \pi i f(i) \\
& =2 \pi i\lp i^{3}\rp \\
& =2 \pi
}
$$

Example 2 Compute $\int_{C(i j 3)} \frac{z^{2}}{(z-1)(z-2)} d z$
$1^{\text {st }}$ step: Rewrite $\frac{1}{(z-1)(z-2)}$ as

$$
\eqa{
& \frac{c_{1}}{z-1}+\frac{c_{2}}{z-2} \text { for seme } \\
& =\frac{c_{1}(z-2)+c_{2}(z-1)}{(z-1)(z-2)}
}
$$

⇒ need $1=\lp c_{1}+c_{2}\rp z 2 c_{1}-c_{2}$.

$$
\eqa{
& \Longrightarrow c_{1}+c_{2}=0 \quad \Longrightarrow c_{2}=-c_{1} \\
& \Longrightarrow 1=-2 c_{1}-c_{2}=-2 c_{1}+c_{1}=-c_{1} \\
& \Longrightarrow c_{1}=-1, c_{2}=-(-1)=1 \\
\Longrightarrow & \frac{-1}{z-1}+\frac{1}{z-2}=\frac{1}{(z-1)(z-2)}
}
$$

$$
\eqa{
& =\int_{C(i ; 3)} \frac{z^{2}}{(z-1)(z-2)} d z \\
& \quad=-\int_{C(i, 3)} \frac{z^{2}}{z-1} d z \\
& \quad+\int_{C(i ; 3)} \frac{z^{2}}{z-2} d z
}
$$

Now apply CIF twice:
![](https://cdn.mathpix.com/cropped/fc9dcbec-a20b-4540-8812-7862c45c8fe0-111.jpg?height=562&width=606&top_left_y=803&top_left_x=1489)
$f(z)=z^{2}$. aralgitic
La $1^{5 t}$ integral, $z_{0}=2$
Eid $2^{n-4}$ integul, $t=2$ ?
I stode D(i;3)??

$$
\eqa{
& |1-i|^{2}=1^{2}-(-i)^{2}=2<3^{2} \\
& \Longrightarrow(\in D(i-3) \\
& |2-i|^{2}=2^{2}-(-i)^{2}=5<3^{2} \\
& \Longrightarrow 2 \in D(i ; 3)
}
$$

Hence CIF is applicable and

$$
\int_{C(i, 3)} \frac{z^{2}}{z-1} d z=2 \pi i f(1)=2 \pi i
$$

$$
\eqa{
& \int_{C(i ; 3)} \frac{z^{2}}{z-2} d z=2 \pi i f(z)=8 \pi i . \\
& \Longrightarrow \ \ \int_{C(i ; 3)} \frac{z^{2}}{(z-1)(z-2)} d z=-2 \pi i+8 \pi i=6 \pi i .
}
$$

### Integral formulas for derivatives

We showed that 
$$
f(w)=\frac{1}{2 \pi i} \int_{\Gamma} \frac{f(z)}{z-w} d z
$$ 
for appropriate $f$ and $\Gamma$.

Claim (see text for proof): under these conditions, OK to "differentiate under the integral sign"; in other words:

$$
\eqa{
f^{\prime}(w) & =\frac{1}{2 \pi} \int_{\pi} \frac{d}{d w}\lp \frac{f(z)}{z-w}\rp d z \\
& =\frac{1}{2 \pi c} \int_{\Gamma} \frac{f(z)}{(z-w)^{2}} d z
}
$$

Analogously,
$$
\eqa{
f^{\prime \prime}(w) & =\frac{1}{2 \pi i} \int_{\Gamma} \frac{d^{2}}{d w^{2}}\lp \frac{f(z)}{z-w}\rp d z \\
& =\frac{1}{z \pi c} \int_{\Gamma} \frac{\chi f(z)}{(z-w)^{3}} d z \\
\cdots \quad f^{(n)}(w) & =\frac{n!}{2 \pi i} \int_{\Gamma} \frac{f(z)}{(z-w)^{n+1}} d z .
}
$$