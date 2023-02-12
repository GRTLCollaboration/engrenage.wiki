## Data structure

The data for the variable values at any timestep is stored in a *state*. The structure of the state is that is has all the data for the first variable (u) from the inner ghost cell to the outer ghost cell, the all the data for the second variable (v), and so on.

The ordering of the variables is specified in uservariables. Note that spherical symmetry implies that the only non zero values for the rank 2 tensors are the diagonal elements, and for vectors only the r component.

As a simple example, if our grid only had N=4 points at [-r/2, r/2, 3r/2, 5r/2] then the state would be a long vector like:

$$[u(-r/2), u(r/2), u(3r/2), u(5r/2), v(-r/2), v(r/2), v(3r/2), v(5r/2), \phi(-r/2).... \alpha(3r/2), \alpha(5r/2)]$$

We will pack and unpack this state vector to assist in making the code more readable, but we can always just index into the variable we want at some position.

## Grid structure

### Grid points and ghost cells

*Linear*

In the linear case the grid points are evenly spaced by $dx$ with the lowest true (evolved) point in the grid being placed at $dx/2$. 

There are 3 *ghost cells* at each end of the grid, which are not evolved but are filled according to some user specified rule. 

For the points at the inner boundary $(-5dx/2, -3dx/2, -dx/2)$ the values can be directly copied from the corresponding evolved points in the positive $r>0$ part of the grid (but taking into account their parity change under $r\rarrow-r$, as specified in uservariables). 

The outer boundary cells are filled by assuming some predefined fall off in the values with $r$, again specified in uservariables.

*Logarithmic*

In the logarithmic case things are a bit more complicated.  case the grid points are evenly spaced by $dx$ with the lowest true (evolved) point in the grid being placed at $dx/2$. 

There are 3 *ghost cells* at each end of the grid, which are not evolved but are filled according to some user specified rule. 

For the points at the inner boundary $(-5dx/2, -3dx/2, -dx/2)$ the values can be directly copied from the corresponding evolved points in the positive $r>0$ part of the grid (but taking into account their parity change under $r\rarrow-r$, as specified in uservariables). 

The outer boundary cells are filled by assuming some predefined fall off in the values with $r$, again specified in uservariables.


### Spatial derivatives - finite differencing

Log versus linear

## Time integration of "RHS" calculation

RK45 
dissipation
enforcing geometric constraints



