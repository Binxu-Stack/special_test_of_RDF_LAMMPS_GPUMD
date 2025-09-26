# Special test for LAMMPS and GPUMD

There should a little differece between the definition for RDF in GPUMD and LAMMPS.

The difference is for all-all RDF. 

From my previous code review,
differece should be correlated with number of atoms in system. Delta is $1/N$.

The intrinsic reason should be the defintion of RDF. RDF is defined to be the number density
at certain radius over the average number density. When you calculate the average number 
density, one may include or exclude the center atoms.

I consider exluding the center atoms is better.
