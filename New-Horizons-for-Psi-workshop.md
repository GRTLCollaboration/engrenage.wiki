[This set of notes](https://github.com/user-attachments/files/15972248/NewHorizonsPsiNotes.pdf) was designed to accompany two hours of lectures and practical exercises at the [New Horizons for Psi workshop](https://strong-gr.com/new-horizons-for-psi), entitled "Studying fundamental fields with numerical relativity". The slides for the lectures are [here](https://github.com/user-attachments/files/16046298/LisbonJuly2024.pdf).

Numerical relativity has been used to study a range of situations involving fundamental fields, including superradiance, modified gravity, dynamical friction, dark matter accretion and early universe cosmology. The purpose of this course was to provide some background and hands on experience in numerical relativity that would help students and researchers to better understand the possibilities and limitations provided by this tool.

The version of the code used for the exercises can be found in the branch [NewHorizonsForPsi](https://github.com/GRTLCollaboration/engrenage/tree/NewHorizonsForPsi), which I will retain as it is for reference, although in general you should use the most up to date version of the code. 

## Solutions

The full solutions can be found in the branch [NewHorizonsForPsi_Solutions](https://github.com/GRTLCollaboration/engrenage/tree/NewHorizonsForPsi_Solutions).

For the first exercise see [this commit](https://github.com/GRTLCollaboration/engrenage/commit/d7d427c57aeebe5921b56acf30a1736c2fe08562).
Note that I first copied the existing initial condition file for BHs and then made these amendments.

For the second exercise see [this commit](https://github.com/GRTLCollaboration/engrenage/commit/d3be88c6e4b491030caaee42bebfd51412145f92)

For the third exercise see [this commit](https://github.com/GRTLCollaboration/engrenage/commit/2758b49d784a2d6800b6ef4198c48fc1baff659e)

For the fourth exercise see [this commit](https://github.com/GRTLCollaboration/engrenage/commit/0428caed832483dcc03efdfea59f72aa0e6c38f0)
Note that I first copied the existing `hamdiagnostic.py` file and then made these amendments to change it for fluxes.

Note that in each case you will need to update the ipynb (e.g. to change the variable, or the range of the plots) to be able to view the results. This isn't easy to view in the commit interface but you can see an example [here](https://github.com/GRTLCollaboration/engrenage/blob/NewHorizonsForPsi_Solutions/examples/BHEvolutionWithSF.ipynb)

