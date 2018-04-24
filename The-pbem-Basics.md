_Pbem_ was created as a straightforward `Matlab`-based tool for predicting wind turbine model performance under a variety of inflow conditions. The code was primarily developed for running experiments in a pressurized, dry-air environment. Simple modification of the code allows one to use a variety of working fluids (i.e. water or SF6). However, this tutorial and the code it references will primarily deal with atmospheric or compressed air. 

In an effort to reduce code complexity, the current version of pbem uses the most simple implementation of the Blade Element Momentum (BEM) which gave reasonable results. For a complete overview of the inner-workings of BEM, the reader is referred to the numerous excellent texts available on wind turbine aerodynamics. 

The main benefits of _pbem_ revolve around inclusion of Reynolds number or scale effects on sectional airfoil performance. This is absolutely essential for experiments performed in a pressurized environment where the chord Reynolds number of a model can easily vary across an entire decade, depending on the specific run conditions. 

Currently the BEM solver is implemented via that outlined in _The Aerodynamics of Wind Turbines_ (Hansen, 2015), this being a very straightforward method. However, it has been shown that convergence is not always guaranteed for this method, and future updates may include more robust solvers such as that proposed by _Ning_ _(2013)_. The consequence of this is that _pbem_ may not converge for certain rotor geometries (although experience has shown that this is a rare case, typically brought on by to few blade elements or elements which are very close to the blade tip). This point is discussed in more detail later.

***

## Setting up a _pbem_ run

The first step to run _pbem_ is downloading the repository, which may be found here: [_pbem_ repository](https://github.com/millerma/princeton_bem). It is suggested to add the entire repository to the `Matlab` path or else the user will need to edit the individual folder and file locations within `pbem_cls.m` and `pbem_solver.m`.

As downloaded, the repository includes various example rotor geometries as well as some sample airfoil data. The setup of the rotor geometry file follows a convention given by column number (the first row is always a header):

1. The first column is the radial locations of blade elements on the rotor, in meters. Two notes here:
* The solver will find the blade loads at each radial station given. The exception is at the final radial station (i.e. bottom-most row) which is considered to be the geometrical end of the rotor. At this single station, the loads are set to 0. This means that if more resolution is desired near the tip, additional radial stations should be added before the final point. The purpose of this methodology is to keep any confusion about element vs geometrical stations to a minimum, as more elements can always be added to the rotor file and solved over. 
* It is recommended that 15+ elements be used for an individual rotor. Solutions of the normal and tangential blade loads have been seen to converge when using 15 elements or above (conversely, running a 50 element simulation can be done but generally will not improve the accuracy of the integrated load by a significant amount).

2. Column 2 contains the chord length (in meters) for each blade element at the locations in (1)

3. Column 3 is the local twist angle (in degrees) relative to the rotor blade of each blade element at the locations in (1)

4. Finally, column 4 is the corresponding airfoil for each element. Note that a folder containing the lift and drag polars for each airfoil section must be created in the proper directory before running a simulation.

Once the rotor geometry file is set-up and saved in the _\BEM Models_ folder, loading into the `Matlab` workspace is easily accomplished with the following commands:

`rt = pbem_cls`

At which point the user will be prompted to choose one of the available rotor geometry files from the directory by entering the index of the displayed file. Once an index is entered, the class file automagically loads in the rotor geometry to the `rt` object. From this point on, all associated run conditions and results will be tied to this class object.

Run conditions can easily be specified by using the following commands:

* `rt.pitch = 0` is the collective rotor pitch, defined as positive from the rotor plane into the flow.
* `rt.nb    = 0` is the number of blades of the rotor.
* `rt.T     = 0` is the air temperature during a run (in degrees Celsius).
* `rt.P     = 0` is the static pressure (in Pascals gage)
* `rt.TSR   = 0` is either a single value or array of desired Tip Speed Ratios for the run

**Note that except for `rt.TSR` all other adjustable variables must be single values!**
where the user may replace the `0` value with the desired run condition.

The other parameters in the `rt` object are the name of the rotor in `rt.name`, the folder location of the rotor geometry file in `rotor_folder` and a structure of plot options `popt` with `rt.popt.lw` corresponding to the line-width and `rt.popt.fsize` the font size.

The loaded rotor geometry can be quickly checked by using the command `hp = rotor_plot(rt);` which generates a preview of the chord and twist schedule as a function of radius along with a uitable with the section details. `hp` is the handle of the newly created figure and may be left out if desired.

## Running _pbem_ and plotting the output

Once the `rt` object has been created, running a simulation can be accomplished via:

`[bemd, bld] = run_pbem(rt);`

where `bemd` is a data structure containing the global performance of the wind turbine simulation and `bld` is a multi-dimensional struct with the blade-level results. 

Plotting the global results is performed via:

`hs = plot_g(bemd)`;

where `hs` is the corresponding figure handle.

Future updates will include plotting blade level results in `bld`.