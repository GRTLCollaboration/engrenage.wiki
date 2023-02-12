## Data structure

The data for the variable values at any timestep is stored in a *state*. The structure of the state is that is has all the data for the first variable (u) from the inner ghost cell to the outer ghost cell, the all the data for the second variable (v), and so on.

The ordering of the variables is specified in uservariables. Note that spherical symmetry implies that the only non zero values for the rank 2 tensors are the diagonal elements, and for vectors only the r component.

As a simple example, if our grid only had 4 points at [-r/2, r/2, 3r/2, 5r/2] then the state would be a long vector like:

[u(-r/2), u(r/2), u(3r/2), u(5r/2), v(-r/2), v(r/2), v(3r/2), v(5r/2), phi(-r/2).... lapse(-r/2), lapse(r/2), lapse(3r/2), lapse(5r/2)]

## Grid structure

### Grid points and ghost cells

Linear and log...

### Spatial derivatives - finite differencing

Log versus linear

## Time integration of "RHS" calculation

RK45 
dissipation
enforcing geometric constraints



