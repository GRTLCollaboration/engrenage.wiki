Working in spherical symmetry is nice, since it reduces the simulation time drastically. But it does also introduce coordinate divergencies like $\frac{1}{r^2}$ and $\frac{1}{r^2\sin^2\theta}$ which will appear when evolving objects like the metric and the Trace Free extrinsic curvature on the grid. This may seem vague at first (and it is), but the concept is actually remarkably easy. Note that these 'coordinate divergencies' are only a problem numerically and not analytically (why this is the case will be explained on this page).

The idea of 'scaling' is to factor out these coordinate divergencies out of the object we want to evolve on the grid. This way we are left with a scaled object, which is the actual object we evolve on the grid (since it is numerically more robust). To regain the actual physical information, we can undo the scaling (factor back in these coordinate divergencies).


## Why is scaling even needed ? 
Before talking about why it is needed, we should know quickly revise the formalism that is used in the code.
The engrenage code uses the reference metric approach given by

$$ \bar{\gamma}_ {ij}  = \hat{\gamma}_ {ij}   + \epsilon_{ij} $$

Here $\hat{\gamma}_ {ij}$ is the flat metric in spherical coordinates 

$$
\hat{\gamma}_ {ij}= \begin{pmatrix}
1 & 0  & 0 \\
0  & r^2  & 0  \\
0  & 0  & r^2 \sin^2 \theta 
\end{pmatrix}
$$

and $\epsilon_{ij}$ is a correction term which does not need to be small.

$$
\epsilon_ {ij}= \begin{pmatrix}
\epsilon_{rr} & \epsilon_{r\theta} &  \epsilon_{r\phi} \\
\epsilon_{r\theta} & \epsilon_{\theta\theta} &  \epsilon_{\theta\phi} \\
\ \epsilon_{r\phi} &  \epsilon_{\theta\phi} &  \epsilon_{\phi\phi}
\end{pmatrix}
$$

Using this approach, we only need to evolve the correction to the flat background. Plotting out $\epsilon^ {\theta \theta}$ over the radius 

<p align="center">
  <img width="400" height="300" alt="upper" src="https://github.com/user-attachments/assets/fa4b64c2-7d67-4568-bb32-5a5c0d3a8de4" />
</p>

Note that as $\epsilon^ {\theta \theta}$ gets close to $r=0$, it seems to have divergent behavior. This Behavior is due to the coordinate divergencies hidden inside $\epsilon^ {ij}$, purely due to the fact that we are working in spherically symmetric coordinates. It would be nice if these divergencies could be factored out, this is exactly the procedure of 'tensor scaling'

## Where do these divergencies come from ? 
To have a better idea where these divergencies come from we can rewrite $\epsilon_ {ij}$ by using $\epsilon_ {ij} = s_ {ij} h_ {ij}$

$$
\epsilon_ {ij}= \begin{pmatrix}
\epsilon_{rr} & \epsilon_{r\theta} &  \epsilon_{r\phi} \\
\epsilon_{r\theta} & \epsilon_{\theta\theta} &  \epsilon_{\theta\phi} \\
\ \epsilon_{r\phi} &  \epsilon_{\theta\phi} &  \epsilon_{\phi\phi}
\end{pmatrix}
=\begin{pmatrix}
h_{rr} & r h_{r\theta} & r \sin\theta \, h_{r\phi} \\
r h_{r\theta} & r^2 h_{\theta\theta} & r^2 \sin\theta \, h_{\theta\phi} \\
r \sin\theta \, h_{r\phi} & r^2 \sin\theta \, h_{\theta\phi} & r^2 \sin^2\theta \, h_{\phi\phi}
\end{pmatrix}
$$




