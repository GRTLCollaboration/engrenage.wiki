Working in spherical symmetry is nice, since it reduces the simulation time drastically. But it does also introduce coordinate divergencies like $\frac{1}{r^2}$ and $\frac{1}{r^2\sin^2\theta}$ which will appear when evolving objects like the metric and the Trace Free extrinsic curvature on the grid. This may seem vague at first (and it is), but the concept is actually remarkably easy. Note that these 'coordinate divergencies' are only a problem numerically and not analytically (why this is the case will be explained on this page).

The idea of 'scaling' is to factor out these coordinate divergencies out of the object we want to evolve on the grid. This way we are left with a scaled object, which is the actual object we evolve on the grid (since it is numerically more robust). To regain the actual physical information, we can undo the scaling (factor back in these coordinate divergencies).


## Why is scaling even needed ? 
Before talking about why it is needed, we should know quickly revise the formalism that is used in the code.
The engrenage code uses the reference metric approach given by

$$ \bar{\gamma}_{ij} = \hat{\gamma}_{ij} + \epsilon_{ij} $$

$$P \left( A=2 \, \middle| \, \dfrac{A^2}{B}>4 \right)$$




## Where do these divergencies come from ? 

