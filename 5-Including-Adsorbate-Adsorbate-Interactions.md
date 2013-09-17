In all of the previous tutorials we have made some assumptions about how the adsorbed species interact with the surface lattice and each other. Specifically, we assume that every species adsorbs at a single site and does not interact with its neighbors. In this tutorial we will examine these assumptions more closely and consider some strategies for making more advanced assumptions. Please note that while most of the other features of CatMAP are relatively well tested, the features outlined in this tutorial have had very little testing/error checking so please be careful if using them in your research (and naturally let the [developers list](mailto:mkm\-developers@stanford.edu) know about any issues). 

It is also worth mentioning that while "ideal" mean-field models like the ones shown previously are usually mathematically well-behaved and thus exhibit "existence and uniqueness" (there is one and only one steady-state solution), all bets are off once adsorbate interactions are included. Thus it is likely possible to construct models which have oscillating solutions or no solutions at all (within the physical bounds). Naturally a system with no solution at all is unphysical, so as long as you make good assumptions then you should be okay. However, oscillating solutions are slightly trickier and it can be very hard to determine if/when this is an issue since CatMAP uses root finding to get the steady-state solution. I have yet to come across an example where CatMAP cannot find a solution to a realistic model, but be aware that it could happen.

We will continue with the CO oxidation example to avoid having to create completely new files. The tutorials will seek to demonstrate the options available within CatMAP, even if these options are not physical for the CO oxidation system, so don't take the outputs too seriously. The tutorial is divided into 2 parts which do not necessarily need to be followed sequentially:

* [Multi-site adsorbates and maximum coverages](#multisite)
* [Coverage dependent adsorption energies](#interactions)

For both sections we will use a submission script (mkm_job.py) similar to [Tutorial 4](4 Using Thermodynamic Descriptors):

```python
from catmap import ReactionModel

mkm_file = 'CO_oxidation.mkm'
model = ReactionModel(setup_file=mkm_file)
model.output_variables += ['production_rate']
model.run()

from catmap import analyze
vm = analyze.VectorMap(model)
vm.plot_variable = 'production_rate' #tell the model which output to plot
vm.log_scale = True #rates should be plotted on a log-scale
vm.min = 1e-25 #minimum rate to plot
vm.max = 1e8 #maximum rate to plot
vm.threshold = 1e-25 #anything below this is considered to be 0
vm.subplots_adjust_kwargs = {'left':0.2,'right':0.8,'bottom':0.15}
vm.plot(save='production_rate.pdf')

vm.plot_variable = 'coverage' #tell the model which output to plot
vm.log_scale = False #coverage should not be plotted on a log-scale
vm.min = 0 #minimum coverage
vm.max = 1 #maximum coverage
vm.plot(save='coverage.pdf')
```
We use the same input file (energies.txt) and start with the same setup file (CO_oxidation.mkm) from [Tutorial 2](2 Creating a Microkinetic Model).

## Multi-site adsorbates and maximum coverages
<a id=multisite></a>

One very simple way of including adsorbate interactions is the "hard sphere exclusion" model. Actually, we have already assumed this (each site can have only 0 or 1 adsorbate), but we can also extend the assumption to allow adsorbates to occupy more than 1 site, or to set a "maximum coverage" for an adsorbate. Lets take a look at the multi-site adsorbates first:

### Multi-site adsorption
CatMAP includes the ability to allow and adsorbate to adsorb to multiple sites of the same type. For instance, lets say that we want to force CO to adsorb to 2 sites. This is achieved by editing the "rxn_expressions":

```python
rxn_expressions = [ 

               '2*_s + CO_g -> CO*', 
               '2*_s + O2_g <-> O-O* + *_s -> 2O*',
               'CO* +  O* <-> O-CO* + 2* -> CO2_g + 3*',

                   ]
```
Note that we had to edit the number of sites on the CO adsorption and desorption reactions in order to make everything consistent. The next thing we need to do is tell CatMAP that CO occupies 2 sites, so that it doesn't get confused about the site balance:

```python
species_definitions['CO_s'] = {'n_sites':2}
```

Now we can run the model and get the following coverages:

<img src="5_multisite_coverage.png" style="width: 500px;"/>
and rate:

<img src="5_multisite_rate.png" style="width: 500px;"/>



## Coverage dependent adsorption eneriges
<a id=interactions></a>