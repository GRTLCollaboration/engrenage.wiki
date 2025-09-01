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














Using this approach, only the correction to the flat background needs to be evolved. Plotting out $\epsilon^ {\theta \theta}$ over the radius 

<p align="center">
  <img width="400" height="300" alt="upper" src="https://github.com/user-attachments/assets/fa4b64c2-7d67-4568-bb32-5a5c0d3a8de4" />
</p>

Note that as $\epsilon^ {\theta \theta}$ gets close to $r=0$, it seems to have divergent behavior. This Behavior is due to the coordinate divergencies hidden inside $\epsilon^ {ij}$, purely due to the fact that we are working in spherical coordinates. It would be nice if these divergencies could be factored out, this is exactly the procedure of 'tensor scaling'. One could argue that analytically this is not a problem, and one would be right. But if finite differences are calculated (as is done in this code) close to $r=0$, these divergencies will lead to numerical instabilities when evolving these objects over the grid.

## Where do these divergencies come from and how are they dealt with ? 
To have a better idea where these divergencies come from we can rewrite $\epsilon_ {ij}$ by using $\epsilon_ {ij} = s_ {ij} h_ {ij}$

$$
\epsilon_ {ij}= \begin{pmatrix}
\epsilon_{rr} & \epsilon_{r\theta} &  \epsilon_{r\phi} \\
\epsilon_{r\theta} & \epsilon_{\theta\theta} &  \epsilon_{\theta\phi} \\
\ \epsilon_{r\phi} &  \epsilon_{\theta\phi} &  \epsilon_{\phi\phi}
\end{pmatrix}
=\begin{pmatrix}
h_{rr} & r h_{r\theta} & r \sin\theta h_{r\phi} \\
r h_{r\theta} & r^2 h_{\theta\theta} & r^2 \sin\theta h_{\theta\phi} \\
r \sin\theta  h_{r\phi} & r^2 \sin\theta  h_{\theta\phi} & r^2 \sin^2\theta  h_{\phi\phi}
\end{pmatrix}
$$

Let's say we are working with the inverse metric $\gamma^ {ij}$, then the correction term also has upper indices $\epsilon^ {ij}$, which in turn can be rewritten as

$$
\epsilon^ {ij}=\begin{pmatrix}
\frac{1}{h_{rr}} & \frac{1}{r h_{r\theta}} & \frac{1}{r \sin\theta h_{r\phi}} \\
\frac{1}{r h_{r\theta}} & \frac{1}{r^2 h_{\theta\theta}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} \\
\frac{1}{r \sin\theta h_{r\phi}} & \frac{1}{r^2 \sin\theta h_{\theta\phi}} & \frac{1}{r^2 \sin^2\theta  h_{\phi\phi}}
\end{pmatrix}
$$

Where we used $\epsilon_{ij} = s_{ij} h_{ij}$ and $s_{ij}$ is the 'scaling matrix'. The different factors of $\frac{1}{r^2}$ in $\epsilon^ {\theta \theta}$ and $\frac{1}{r^2 \sin^2\theta}$ in $\epsilon^ {\phi \phi}$ are causing the divergent behavior close to $r=0$. The trick is to just factor these 'prefactors' and be left with the 'scaled' object $h^ {ij}$. Afterwards, only $h^ {ij}$ needs to be evolved on the grid. Numerically this will be much more robust. 

$$
\epsilon^ {ij}=\begin{pmatrix}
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

Note that the * between the two matrices denotes an element wise multiplication of two arrays and not matrix multiplication. The object that will be evolved on the grid is $h^ {ij}$, this will behave much smoother because we have factored out these coordinate divergencies coming from our spherical coordinates. To convince us even more, $h^ {\theta \theta}$ is plotted

<p align="center">
  <img width="400" height="300" alt="lower" src="https://github.com/user-attachments/assets/5ac79c77-2ad0-493e-8fdb-258fc6129bff" />
</p>


## Same philosophy for other objects

Up until now, we have only discussed that in order to evolve the metric $\bar{\gamma}_ {ij}$ on the grid (over time), we only need to evolve the 'scaled' object $h_ {ij}$ on the grid. And to get back the physical metric, we multiply $h_ {ij}$ by the scaling matrix $s_{ij}$ and add back the background metric $\hat{\gamma}_ {ij}$.

The same philosophy can be applied to other objects evolved over the grid

$$ \bar{A}_ {ij} = s_{ij} a_{ij}$$
$$ \bar{\Lambda}_i = s_i \lambda_i$$

Note that in the second example, we don't have a scaling matrix but a scaling vector. These are all defined nicely in the code so you don't have to worry about it, this is just to get the idea.

## Scaling in practice

In practice the object that you will come across the most is the scaled version of $a_{ij}$.
You should know that 

$$\bar{A}_ {ij} = s_{ij} a_{ij}$$

Is written in the code as `bar_A_LL = background.scaling_matrix * bssn_vars.a_LL`.

In the case you have an object $M_ {ij}$ that you would want to convert in a 'scaled' form, you multiply it by the inverse of the scaling matrix $s_ {ij}^ {-1}$

$$ m_ {ij} = s_ {ij}^ {-1} M_{ij}  $$

Which in the code translates to `rescaled_m_LL = background.inverse_scaling_matrix * M_LL`.

On a final note, in the case you are working with upper index objects, the scaling matrix operates in an inverted way:

$$ \Lambda^ i = s^ i \lambda^ i = \Lambda^ i = (s_ i)^ {-1} \lambda^ i$$ 

Which in the code translates to `Lambda_U = background.inverse_scaling_vector * lambda_U.

$$ M^ {ij} = s^ {ij} m^ {ij} = (s_ {ij})^ {-1} m^ {ij}$$

Which in the code translates to `M_UU = background.inverse_scaling_matrix * m_UU.

