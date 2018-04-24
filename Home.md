This is the Princeton Blade Element Momentum (or _pbem_) code documentation/wiki page. It has details on how the _pbem_ code works and how you can use it! This solver has the following features which make it attractive to those performing model-scale experiments on wind turbines:

* Incorporates Blade Reynolds number dependency of airfoil data via table lookup
* Corrections for both tip loss (Prandtl) and wake state (Glauert)
* Simple input geometry format
* Plotting and analysis tools for processing results

# The _pbem_ Basics

_Pbem_ is implemented in Matlab via a class environment. This allows for ease of use, quick manipulation of run parameters, and seamless updates. 

You can find out more about the features availble in _pbem_ [in this introduction here](https://github.com/millerma/princeton_bem/wiki/The-pbem-Basics).

The class description is available here

# Running a _pbem_ simulation
In [this introduction](https://github.com/millerma/princeton_bem/wiki/Running-a-Simulation) you can find out the basics of how to run a simulation with a few simple commands. 

## Simulate a single or range of fixed Tip Speed Ratios
Good for a quick simulation, the run parameters can be varied to include a single or a range of different operational tip speed ratios.

## Importing Experimental Run Conditions
Need to match some experimental data? This how-to explains the use of the import_exp function

# Batch running BEM simulations
Need to run a lot of different conditions? Well [now you can do it with ease](https://github.com/millerma/princeton_bem/wiki/Batch-Running)!

# Plotting and Interpreting Results
[This section](https://github.com/millerma/princeton_bem/wiki/How-To-Plot-Output) covers how to quickly plot and view output of the pbem code.

# Future Section
Updates to pbem include: support for wake models, unsteady generator coupling, and basic aero-elastic calculations.




