Having learned the ADM decomposition, you could be forgiven for thinking you are now ready to code up the equations and evolve them. However, in their current form they are not suitable for evolving numerically and will lead to unstable simulations in which the constraints quickly diverge.

The equations are recast into a form suitable for numerical evolution by way of several numerical tricks. 

 

This code uses the BSSN formulation of NR, which is not the only option, but is arguable one of the most common. Alternatives include General Harmonic Coordinates (GHC) and null coordinate methods. The code uses a dynamical gauge, which is not essential for spherically symmetric problems (one can use semi constrained methods to fix a gauge), but is more similar to the evolution methods used in larger 3+1D codes. Due to [Birkhoff's theorem](https://en.wikipedia.org/wiki/Birkhoff%27s_theorem_(relativity)) the code does not simulate situations with gravitational waves, which may make it seem rather pointless! However, I believe the code provides the best compromise, allowing you to learn the basics of NR for several non-trivial problems, whilst keeping the methods and coding aspects as simple as possible.


There are some features of BabyGRChombo that differ from standard 3+1D BSSN codes in order to get an acceptable runtime on a laptop - in particular the formulation uses the reference metric approach and spherical symmetry is assumed. There is also an option to use logarithmic radial coordinates. 