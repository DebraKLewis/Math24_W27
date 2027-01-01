### Cauchy's Theorem via Green's Theorem
*(Uses `v-switch` to update rendered KaTeX equations in place)*

<v-switch>
  <template #0>

  **Step 1: Expand the complex contour integral**

  $$\oint_C f(z)\,dz = \oint_C (u + iv)(dx + i\,dy)$$

  </template>
  <template #1>

  **Step 2: Separate into real and imaginary line integrals**

  $$\oint_C f(z)\,dz = \oint_C (u\,dx - v\,dy) + i\oint_C (v\,dx + u\,dy)$$

  </template>
  <template #2>

  **Step 3: Apply Green's Theorem on the interior $D$**

  $$\oint_C f(z)\,dz = \iint_D \left(-\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y}\right) dA + i\iint_D \left(\frac{\partial u}{\partial x} - \frac{\partial v}{\partial y}\right) dA$$

  </template>
  <template #3>

  **Step 4: Apply the Cauchy–Riemann equations ($u_x = v_y,\; u_y = -v_x$)**

  $$\oint_C f(z)\,dz = \iint_D 0\,dA + i\iint_D 0\,dA = 0$$

  </template>
</v-switch>

<!-- 
Speaker Notes:
Remind students that Green's Theorem requires u and v to have continuous partial derivatives, which is why this quick proof assumes f'(z) is continuous. Mention Goursat's theorem briefly without proving it.
-->

---

# Proving Liouville's Theorem
*(Demo of `v-clicks` for pacing an inequality proof)*

**Theorem:** If $f$ is entire and bounded ($|f(z)| \le M$ for all $z \in \mathbb{C}$), then $f$ is constant.

<v-clicks>

1. Fix an arbitrary point $z_0 \in \mathbb{C}$ and let $C_R$ be the circle $|z - z_0| = R$.
2. By **Cauchy's Integral Formula** for the first derivative:
   $$f'(z_0) = \frac{1}{2\pi i} \oint_{C_R} \frac{f(z)}{(z - z_0)^2}\,dz$$
3. Apply the **$ML$-inequality** on $C_R$ (where length $L = 2\pi R$ and $|z - z_0| = R$):
   $$|f'(z_0)| \le \frac{1}{2\pi} \cdot \frac{M}{R^2} \cdot (2\pi R) = \frac{M}{R}$$
4. Since $R > 0$ can be made arbitrarily large, let $R \to \infty$ to conclude $f'(z_0) = 0$.
5. Since $z_0$ was arbitrary and $\mathbb{C}$ is connected, $f$ is constant. $\blacksquare$

</v-clicks>