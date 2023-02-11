Having learned the [[ADM decomposition|The ADM decomposition]], you could be forgiven for thinking you are now ready to code up the equations and evolve them. However, in their current form they are not suitable for evolving numerically and will lead to unstable simulations in which the constraints quickly diverge.

The equations are recast into a form suitable for numerical evolution by way of several numerical tricks:

1. Multiples of the constraints (which are equal to zero, so can always be freely added) are added to the evolution equation for the extrinsic curvature in order to make it well posed. Being well-posed means that deviations in the constraints remain bounded in an evolution, which is a minimum for the system to be solvable numerically.

2. Another change required for well-posedness is to promote a quantity related to the first spatial derivative of the metric to a new evolution variable $\sqrt{3x-1}+(1+x)^2$.

 

## Technical Notes

* This code uses the BSSN formulation of NR, which is not the only option, but is arguable one of the most common. Alternatives include General Harmonic Coordinates (GHC) and null coordinate methods. 

* The code uses a dynamical gauge, which is not essential for spherically symmetric problems (one can use semi constrained methods to fix a gauge), but is more similar to the evolution methods used in larger 3+1D codes. 

* Due to [Birkhoff's theorem](https://en.wikipedia.org/wiki/Birkhoff%27s_theorem_(relativity)) the code does not simulate situations with gravitational waves, which may make it seem rather pointless! However, I believe the code provides the best compromise, allowing you to learn the basics of NR for several non-trivial problems, whilst keeping the methods and coding aspects as simple as possible.
