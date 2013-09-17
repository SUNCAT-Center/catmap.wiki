In all of the previous tutorials we have made some assumptions about how the adsorbed species interact with the surface lattice and each other. Specifically, we assume that every species adsorbs at a single site and does not interact with its neighbors. In this tutorial we will examine these assumptions more closely and consider some strategies for making more advanced assumptions. Please note that while most of the other features of CatMAP are relatively well tested, the features outlined in this tutorial have had very little testing/error checking so please be careful if using them in your research (and naturally let the [developers list](mailto:mkm\-developers@stanford.edu) know about any issues). 

It is also worth mentioning that while "ideal" mean-field models like the ones shown previously are usually mathematically well-behaved and thus exhibit "existence and uniqueness" (there is one and only one steady-state solution), all bets are off once adsorbate interactions are included. Thus it is likely possible to construct models which have oscillating solutions or no solutions at all (within the physical bounds). Naturally a system with no solution at all is unphysical, so as long as you make good assumptions then you should be okay. However, oscillating solutions are slightly trickier and it can be very hard to determine if/when this is an issue since CatMAP uses root finding to get the steady-state solution. I have yet to come across an example where CatMAP cannot find a solution, but be aware that it could happen.

We will continue with the CO oxidation example to avoid having to create completely new files. The tutorials will seek to demonstrate the options available within CatMAP, even if these options are not physical for the CO oxidation system, so don't take the outputs too seriously. The tutorial is divided into 2 parts which do not necessarily need to be followed sequentially:

* [Multi-site adsorbates and maximum coverages](#multisite)
* [Coverage dependent adsorption energies](#interactions)

## Multi-site adsorbates and maximum coverages
<a id=multisite></a>

One very simple way of including adsorbate interactions is the "hard sphere exclusion" model. Actually, we have already assumed this (each site can have only 0 or 1 adsorbate), but we can also extend the assumption to allow adsorbates to occupy more than 1 site, or to set a "maximum coverage" for an adsorbate. The d

## Coverage dependent adsorption eneriges
<a id=interactions></a>