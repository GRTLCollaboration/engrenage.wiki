Working in spherical symmetry is computationally efficient, as it drastically reduces simulation time. However, it also introduces **coordinate singularities** such as $\frac{1}{r^2}$ and $\frac{1}{r^2\sin^2\theta}$ which appear when evolving objects like the metric or the trace-free extrinsic curvature on a numerical grid. Analytically, these divergences are harmless because the full tensors are smooth geometric objects, but numerically they can cause instabilities near $r=0$, where finite differences amplify errors.

The key idea of **tensor scaling** is to explicitly factor out these known coordinate singularities, leaving behind a smooth **scaled tensor** that is numerically stable to evolve. The physical tensor can always be recovered by multiplying back the scaling factors.


## Why is scaling needed ? 
The Engrenage code uses a **reference metric formulation**:

$$ \bar{\gamma}_ {ij}  = \hat{\gamma}_ {ij}   + \epsilon_{ij} $$

Where $\hat{\gamma}_ {ij}$ is the flat spherical metric:

$$
\hat{\gamma}_ {ij}= \begin{pmatrix}
1 & 0  & 0 \\
0  & r^2  & 0  \\
0  & 0  & r^2 \sin^2 \theta 
\end{pmatrix}
$$

and $\epsilon_{ij}$ is a correction term which does not need to be small:

$$
\epsilon_ {ij}= \begin{pmatrix}
\epsilon_{rr} & \epsilon_{r\theta} &  \epsilon_{r\phi} \\
\epsilon_{r\theta} & \epsilon_{\theta\theta} &  \epsilon_{\theta\phi} \\
\ \epsilon_{r\phi} &  \epsilon_{\theta\phi} &  \epsilon_{\phi\phi}
\end{pmatrix}
$$

When plotting components like $\epsilon^ {\theta \theta}$ (note the upper indices)  near $r=0$, the component appears to diverge, not due to a physical singularity, but because raising the indices with $\bar{\gamma}^ {ij}$ introduces explicit coordinate factors of $\frac{1}{r^2}$ and $\frac{1}{r^2\sin^2\theta}$. While this is fine analytically, numerically it can destabilize evolution near coordinate singularities.

## Factoring Out Divergences
We rewrite

$$ \epsilon_ {ij} = s_ {ij} h_ {ij}$$

where $(s_ {ij}$ is the **scaling matrix** containing the known $r$- and $\theta$-dependent prefactors, and $h_{ij}$ is the smooth (scaled) tensor to evolve:

$$
\epsilon_ {ij}=\begin{pmatrix}
h_{rr} & r h_{r\theta} & r \sin\theta h_{r\phi} \\
r h_{r\theta} & r^2 h_{\theta\theta} & r^2 \sin\theta h_{\theta\phi} \\
r \sin\theta  h_{r\phi} & r^2 \sin\theta  h_{\theta\phi} & r^2 \sin^2\theta  h_{\phi\phi}
\end{pmatrix}
$$

Raising indices introduces inverse powers of $r$ and $\sin \theta$

$$
\epsilon^ {ij}=\begin{pmatrix}
\frac{1}{h_{rr}} & \frac{1}{r h_{r\theta}} & \frac{1}{r \sin\theta h_{r\phi}} \\
\frac{1}{r h_{r\theta}} & \frac{1}{r^2 h_{\theta\theta}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} \\
\frac{1}{r \sin\theta h_{r\phi}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} & \frac{1}{r^2 \sin^2\theta  h_{\phi\phi}}
\end{pmatrix}
$$

We can rewrite this elementwise as

$$\epsilon^ {ij} = s^ {ij} * h^ {ij}$$

$$
\begin{pmatrix}
\frac{1}{h_{rr}} & \frac{1}{r h_{r\theta}} & \frac{1}{r \sin\theta h_{r\phi}} \\
\frac{1}{r h_{r\theta}} & \frac{1}{r^2 h_{\theta\theta}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} \\
\frac{1}{r \sin\theta h_{r\phi}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} & \frac{1}{r^2 \sin^2\theta  h_{\phi\phi}}
\end{pmatrix}=\begin{pmatrix}
1 & \frac{1}{r} & \frac{1}{r \sin\theta} \\
\frac{1}{r } & \frac{1}{r^2 } & \frac{1}{r^2 \sin\theta } \\
\frac{1}{r \sin\theta } & \frac{1}{r^2 \sin\theta } & \frac{1}{r^2 \sin^2\theta }
\end{pmatrix}*
\begin{pmatrix}
\frac{1}{h_ {rr}} & \frac{1}{h_{r\theta}} & \frac{1}{h_{r\phi}} \\
\frac{1}{h_{r\theta}} & \frac{1}{h_{\theta\theta}} & \frac{1}{h_{\theta\phi}} \\
\frac{1}{h_{r\phi}} & \frac{1}{h_{\theta\phi}} & \frac{1}{h_{\phi\phi}}
\end{pmatrix}
$$

Where $s^ {ij}$ collects all coordinate prefactors and $h^ {ij}$ is smooth. We evolve $h^ {ij}$ numerically, and reconstruct $\epsilon^ {ij}$ by multiplying back by the scaling matrix. Here `*` denotes **elementwise multiplication**, not matrix multiplication.

By evolving $h^ {ij}$ numerically, we avoid divergencies near coordinate singularities. The physical tensor is reconstructed by multiplying by the scaling matrix $s_ {ij}$.


### Visual Comparison
- **Unscaled $\epsilon^ {\theta\theta}$**: Diverges near $r=0$.  
- **Scaled $h^ {ij}$**: Smooth and numerically stable near $r=0$.

<p align="center">
  <img width="400" height="300" alt="unscaled" src="https://github.com/user-attachments/assets/fa4b64c2-7d67-4568-bb32-5a5c0d3a8de4" />
  <img width="400" height="300" alt="scaled" src="https://github.com/user-attachments/assets/5ac79c77-2ad0-493e-8fdb-258fc6129bff" />
</p>

## Scaling Other Tensors
The same idea applies to other evolved quantities:

$$ \bar{A}_ {ij} = s_{ij} a_{ij}, \quad \bar{\Lambda}_i = s_i \lambda_i$$

In general:
- To **obtain a scaled object**: multiply by the inverse scaling matrix:
  $$m_ {ij} = (s_ {ij})^ {-1} M_ {ij}$$
  ```python
  rescaled_m_LL = background.inverse_scaling_matrix * M_LL

- To **recover** the physical object: multiply by $s_ {ij}$
  ```python
  bar_A_LL = background.scaling_matrix * bssn_vars.a_LL

For upper indices, **scaling is inverted**:

- $$\Lambda^ i = s^ i \lambda^ i = (s_ i)^ {-1} \lambda^ i$$
  ```python
  Lambda_U = background.inverse_scaling_vector * lambda_U

- $$M^ {ij} = s^ {ij} m^ {ij} = (s_ {ij})^ {-1} m^ {ij}$$
  ```python
  M_UU = background.inverse_scaling_matrix * m_UU

Finally and most importantly, while taking ****derivatives****. You have to take the scaling matrix into account

- While taking the derivative of $\bar{A}_ {ij}$, you are actually taking the derivative of the product $s_ {ij} a_ {ij}$. Hence you have to use the product rule!!! $\partial_i\bar{A}_ {ij} = \partial_i (s_ {ij} a_ {ij})= \partial_i (s_ {ij}) a_ {ij} + s_ {ij} \partial_i (a_ {ij})$ 
  ```python
   d1_bar_A_LL = background.d1_scaling_matrix * bssn_vars.a_LL[:,:,:,np.newaxis] + background.scaling_matrix[:,:,:,np.newaxis] * d1.a_LL


### Summary of Conventions Table 

| Object Type                | Symbol                  | Scaling Relation                                                                 | Code Example                                      |
|----------------------------|------------------------|----------------------------------------------------------------------------------|--------------------------------------------------|
| Covariant Tensor (2-index) | $M_ {ij}$             | $m_ {ij} = s^ {-1}_ {ij} M_ {ij}$                                                  | `rescaled_m_LL = background.inverse_scaling_matrix * M_LL` |
| Contravariant Tensor (2-index) | $M^ {ij}$         | $m^ {ij} = s_ {ij} M^ {ij}$                                                       | `m_UU = background.scaling_matrix * M_UU`         |
| Covariant Vector (1-index) | $\Lambda_i$          | $\lambda_i = s^{-1}_i \Lambda_i$                                               | `lambda_L = background.inverse_scaling_vector * Lambda_L` |
| Contravariant Vector (1-index) | $\Lambda^i$     | $\lambda^i = s_i \Lambda^i$                                                    | `lambda_U = background.scaling_vector * Lambda_U` |
| Metric (full)              | $\bar{\gamma}_ {ij}$  | $\bar{\gamma}_ {ij} = \hat{\gamma}_ {ij} + s_ {ij} h_ {ij}$                        | `metric_LL = background.metric + background.scaling_matrix * h_LL` |
| Trace-Free Extrinsic Curv. | $\bar{A}_ {ij}$       | $\bar{A}_ {ij} = s_ {ij} a_ {ij}$                                                 | `bar_A_LL = background.scaling_matrix * a_LL`     |
| Derivative Trace-Free Extrinsic Curv. | $\partial_i \bar{A}_ {ij}$       | $\partial_i\bar{A}_ {ij} = \partial_i (s_ {ij}) a_ {ij} + s_ {ij} \partial_i (a_ {ij})$                                                 | `d1_bar_A_LL = background.d1_scaling_matrix * bssn_vars.a_LL[:,:,:,np.newaxis] + background.scaling_matrix[:,:,:,np.newaxis] * d1.a_LL `     |

---

- `LL` = Lower-Lower (covariant indices)  
- `UU` = Upper-Upper (contravariant indices)  
- `L` = Lower (covariant) vector  
- `U` = Upper (contravariant) vector  


