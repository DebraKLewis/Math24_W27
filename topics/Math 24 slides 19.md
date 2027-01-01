## Classifying 2D linear constant coefficient homogeneous ODEs

The typical situations, called *hyperbolic*, are 
- ***sink*** both eigenvalues are strictly negative
- ***source*** both eigenvalues are strictly positive
- ***saddle*** one eigenvalue is strictly negative and the other is strictly positive 
- ***spiral sink*** complex conjugate eigenvalues with strictly negative real part
- ***spiral source*** complex conjugate eigenvalues with strictly positive real part.

The *non-hyperbolic* (uncommon) situations are 
- ***trivial*** zero matrix
- ***nilpotent*** both eigenvalues are zero, but the matrix is nonzero
-  one zero eigenvalue, one nonzero eigenvalue 
- ***center*** purely imaginary eigenvalues.

---

## Phase portraits

Early in the course, you learned how to draw the phase line of a 1D autonomous ODE. We'll now see how to sketch the 2D analog of the phase line, which is called a 2D *phase portrait*. 

For 1D linear constant coefficient ODEs $x' = r \, x$, there are only three qualitatively distinct pigeonholes:
- $r < 0$ 

- $r = 0$

- $r > 0$.

We can regard $r$ as a 1 x 1 real matrix with eigenvalue $r$. 

2 x 2 matrices have two eigenvalues (or, in rare situations, a single repeated eigenvalue). 

----

## Sketching phase portraits for sinks and sources

$$
{\mathbf x}' = \matx{\lambda_1 & 0 \\
0 & \lambda_2 } \, {\mathbf x} 
 \sands {\mathbf x}(0) = \matx{x_0 \\ y_0}
$$
has solution
$${\mathbf x}(t)= \matx{x(t) \\ y(t)} = \matx{ e^{\lambda_1 t} x_0 \\ e^{\lambda_2 t} y_0}.\phantom{\frac \int {\int_\int}}$$

If $x_0 \neq 0 \neq \lambda_1$, we can solve for $t$ in terms of $x$, obtaining
$$
t = \frac 1 {\lambda_1} \ln \lp \frac {x}{x_0} \rp, \phantom{\frac \int \int}
%\frac {\ln x - \ln x_0}{\lambda_1},\vspace{0.5in}
$$

and then express $y$ as a function of $x$.

$$
y(x) = y_0 e^{\frac {\lambda_2}{\lambda_1} \ln \left (\frac {x}{x_0} \right )} 
=  K\, x^{\frac {\lambda_2}{\lambda_1}} \qquad \quad
{\rm for} \qquad K = y_0 \, x_0^{-\frac {\lambda_2}{\lambda_1}} .
$$

---

### Example

$$A = \left [ \begin{matrix}
1 & 0 \\
0 & 2
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{t} & 0 \\ 0 & e^{2t}}  \matx{x_0 \\ y_0}
= \matx{e^{t} x_0 \\ e^{2 t} y_0}. \phantom{\frac \int \int}
$$ 
Solving for $y$ in terms of $x$ gives
$$
y(x) = K \, x^2 \qquad {\rm if} \qquad x_0 \neq 0.
$$
![](/Images/sourceNoSideData.png){.mx-auto width=350}

---

### Another example

$$A = \left [ \begin{matrix}
-2 & 0 \\
0 & -1
\end{matrix} \right ] \qquad \Longrightarrow \qquad {\mathbf x}(t) = \matx{e^{-2t} & 0 \\ 0 &e^{-t}}  \matx{x_0 \\ y_0}
= \matx{e^{-2t} x_0 \\ e^{-t} y_0}. \phantom{\frac \int \int}
$$ 
&nbsp;
$$
y(x) = K \, x^{\frac 1 2} = K \sqrt{x} \qquad {\rm if} \qquad x_0 \neq 0.
$$

![](/Images/sinkNoSideData.png){.mx-auto width=350}

---

## Matrices typically aren't diagonal

If we change one of the off-diagonal entries in the previous example, say
$A = \left [ \begin{matrix}
-2 & 1 \\
0 & -1
\end{matrix} \right ] \ {}$,  the eigenvalues are still -2 and -1. 

The eigenvectors of $A$ with eigenvalue -2 are still nonzero multiples of (1, 0), 
but the eigenvectors of $A$ with eigenvalue -1 are now multiples of (1, 1). 

![](/Images/tiltedSinkNSD.png){.mx-auto width=350}

---

## Saddles

$A = \left [ \begin{matrix}
5 & -4 \\
4 & -5
\end{matrix} \right ] \ {}$ has eigenvalues -3 and 3. 

The eigenvectors of $A$ with eigenvalue -3 are nonzero multiples of (1, 2).
The eigenvectors of $A$ with eigenvalue 3 are nonzero multiples of (2, 1). 

$${\mathbf x}(t) = c_1 e^{-3  t}(1, 2) + c_2 e^{3 t} (2, 1)$$

![](/Images/tiltedSaddleBNSD.png){.mx-auto width=350}


---

### Centers

$A = \left [ \begin{matrix}
0 & -1 \\
1 & 0
\end{matrix} \right ] \ {}$ has purely imaginary eigenvalues -i and i. 

$${\mathbf x}(t) = R(t){\mathbf x}_0, \qquad {\rm where} \qquad
R(t) = \left [
\begin{array}{cc}
 \cos t & -\sin t \\
 \sin t & \cos t 
% \cos \theta & -\sin \theta \\
%\sin \theta & \cos \theta \\
 \end{array}
\right].
$$

![](/Images/centerNSD.png){.mx-auto width=350}

---

$A = \left [ \begin{matrix}
0 & 1 \\
-1 & 0
\end{matrix} \right ] \ {}$ also has purely imaginary eigenvalues -i and i,  
but it's the negative of the previous example, so

$${\mathbf x}(t) = R(-t){\mathbf x}_0.$$

![](/Images/centerBNSD.png){.mx-auto width=350}

The solutions travel clockwise.

---

### Which way does it go?

 We can determine the direction of travel using sample points.
 
 ${\mathbf e}_1 = (1, 0)$ and ${\mathbf e}_2 = (0, 1)$ are convenient points to use, since $A {\mathbf e}_j$ equals the $j$-th column of $A$.
 &nbsp; 

 If, for example, both entries of the first column of $A$ are positive, then trajectories must be moving upward and to the right as they cross the positive x-axis. 
 
 If the first entry of the first column of $A$ is positive and the second entry is negative, then trajectories must be moving downward and to the right as they cross the positive x-axis, and so on. 
&nbsp;
This strategy can be used to determine the handedness (clockwise or counter-clockwise rotation) of centers and spiral sinks and sources. 

---

## Centers with nonstandard bases

$A = \left [ \begin{matrix}
-1 & -2 \\
2 & 1
\end{matrix} \right ] \ {}$ has purely imaginary eigenvalues $\pm \sqrt{3}\, i$. 

$$
A = B \left [ \begin{matrix}
0 & - \sqrt{3} \\
\sqrt{3} & 0
\end{matrix} \right ]B^{-1} \qquad {\rm for} \qquad
B = \left [
\begin{array}{cc}
 \sqrt{3} & -1 \\
 0 & 2 \\
\end{array}
\right]
$$
and 
$$
{\mathbf x}(t) = B R \lp \sqrt{3} \, t \rp B^{-1} {\mathbf x}_0.
$$ 

![](/Images/tiltedCenterNSD.png){.mx-auto width=350}

---

## Spiral sinks and sources

$A = \left [ \begin{matrix}
2 & -2 \\
2 & 0
\end{matrix} \right ] \ {}$ has complex conjugate eigenvalues $1 \pm \sqrt 3 \, i$. 

$${\mathbf x}(t) = e^t \, B R \left (\sqrt 3 \, t \right ) B^{-1} {\mathbf x}_0, \qquad {\rm where} \qquad
B = \left [
\begin{array}{cc}
\sqrt 3 & 1 \\
0 & 2 
 \end{array}
\right].
$$

![](/Images/spiralSourceNSD.png){.mx-auto width=350}
