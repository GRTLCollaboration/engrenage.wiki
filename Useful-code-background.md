## Data structure

The data for the variable values at any timestep is stored in a *state*. The structure of the state is that is has all the data for the first variable (u) from the inner ghost cell to the outer ghost cell, the all the data for the second variable (v), and so on.

The ordering of the variables is specified in uservariables. Note that spherical symmetry implies that the only non zero values for the rank 2 tensors are the diagonal elements, and for vectors only the r component.

As a simple example, if our grid only had N=4 points at [-r/2, r/2, 3r/2, 5r/2] then the state would be a long vector like:

$$[u(-r/2), u(r/2), u(3r/2), u(5r/2), v(-r/2), v(r/2), v(3r/2), v(5r/2), \phi(-r/2).... \alpha(3r/2), \alpha(5r/2)]$$

We will pack and unpack this state vector to assist in making the code more readable, but we can always just index into the variable we want at some position.

When we obtain a *solution*, this contains a series of states, one for each timestep that we requested in setting up the example. The diagnostics for the Hamiltonian constraint is a good example of how to index into this solution.

## Grid structure

### Grid points and ghost cells

*Linear grid (default)*

In the linear case the grid points are evenly spaced by $dx$ with the lowest true (evolved) point in the grid being placed at $dx/2$. 

There are 3 *ghost cells* at each end of the grid, which are not evolved but are filled according to some user specified rule. 

For the points at the inner boundary $(-5dx/2, -3dx/2, -dx/2)$ the values can be directly copied from the corresponding evolved points in the positive $r>0$ part of the grid (but taking into account their parity change under $r$ -> $-r$, as specified in uservariables). 

The outer boundary cells are filled by assuming some predefined fall off in the values with $r$, again specified in uservariables.

*Logarithmic grid - set 'r_is_logarithmic=True'*

In the logarithmic case things are a bit more complicated.  The grid points have a spacing that varies with position, with $dx$ being the spacing at the lowest true (evolved) point in the grid, which is placed at $dx/2$. 

Subsequent points are located at $dr/2 + c ~ dr$, $dr/2 + c^2 ~ dr$ etc, with $c$ a user defined constant in gridfunctions.
For consistency the inner ghost cells then fall at $-dr/2$, $-dr/2 - dr/c$, $-dr/2 - dr/c^2$.

There are 3 *ghost cells* at each end of the grid, which are not evolved but are filled according to some user specified rule. 

For the points at the inner boundary the values are interpolated using a Taylor expansion from the values in the positive $r>0$ part of the grid (but taking into account their parity change under $r$ -> $-r$, as specified in uservariables). This function is provided in gridfunctions.

The outer boundary cells are filled by just assuming that the function becomes spatially constant (so copying the value of the last valid grid point). It would be better to implement a fall of as in the linear case, but since logarithmic coordinates allow us to place the boundary far away, in practise it isn't necessary.

### Spatial derivatives - finite differencing

We calculate derivatives on the grid using *finite difference methods*. This simply means that for the first derivative with respect to r, we do something like:

$$\frac{\partial \phi}{\partial r} \approx \frac{(\phi(r+dr) - \phi(r-dr))}{2dr} $$

For this the "stencil" is $[-1/2dr, 0, 1/2dr]$, where the central value is the weighting of the current grid point, and the other two are those applied to the values of the variable either side.

By including more surrounding points (by increasing the complexity of the "stencil") we can get higher accuracy and the cost of greater complexity and a need for more ghost cells. The coefficients of the stencil can be obtained from a Taylor expansion.

See the fourthorderderivatives and logderivatives for examples. 

## Time integration of "RHS" calculation

We make use of the highly optimised python 'ivp_solver' to perform the time integration of our solution. This essentially just takes the initial state, and given a function which computes the right hand side (the "rhs", which is $\partial_t \phi$) does something like:

$$\phi(t + dt) = \phi(t) + \partial_t \phi ~ dt$$

Again in practise it uses a higher order method (RK45), but you probably don't need to worry too much about the detail of that. The time stepping is adaptive so sometimes you may seem the time increase and then decrease again, as the method aims to maintain a certain error. Once the solution is obtained it is interpolated onto the points that you asked for in setting up the time vector (note therefore that the $dt$ you ask for does not determine the time stepping frequency).

