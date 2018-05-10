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

### Setting the run conditions

Run conditions (or inputs to the solver) are stored in a structure `runcon`. Multiple runs for the same rotor can be saved by increment the index of the array (i.e. `rt.runcon(3)` would be the 3rd saved set of run conditions).

To set run conditions, simply use the following:

`rt = rt.runsetup`

which will prompt you to overwrite or enter a new set of run conditions.

Alternatively, the user can enter run conditions directly via the following commands:

* `rt.runcon(X).pitch = 0` is the collective rotor pitch, defined as positive from the rotor plane into the flow.
* `rt.runcon.nb    = 0` is the number of blades of the rotor.
* `rt.runcon.T     = 0` is the air temperature during a run (in degrees Celsius).
* `rt.runcon.P     = 0` is the static pressure (in Pascals gage)
* `rt.runcon.TSR   = 0` is either a single value or array of desired Tip Speed Ratios for the run

**Note that except for `rt.TSR` all other adjustable variables must be single values!**
where the user may replace the `0` value with the desired run condition.

## Running _pbem_ and plotting the output

Once the `rt` object has been created, and run conditions have been defined as above, running a simulation can be accomplished via:

`rt = rt.run_pbem;`

The user is prompted to enter the index of the desired run conditions. The solver will run and output saved automatically to two new structures, `bemd` and `bld`. Both of these structures are tied via the index to the run conditions (i.e. `rt.bemd(3)` and `rt.bld(3)` are linked to `rt.runcon(3)`. 

`bemd` is a struct containing the global results of the simulation, things such as power coefficient and forces/moments.

`bld` is the blade-level results structure, where results can be plotted as a function of radius. Each column corresponds to the individual run condition (every entry in `bemd`). Each row is a radial section of the blade, with the first entry corresponding to the blade element specified nearest the hub, and increasing towards the tip.

### Miscellany

Other parameters in the `rt` object are have to do with file locations and various plot details. These are the name of the rotor in `rt.name`, the folder location of the rotor geometry file in `rotor_folder` and a structure of plot options `popt` with `rt.popt.lw` corresponding to the line-width and `rt.popt.fsize` the font size.

The loaded rotor geometry can be quickly checked by using the command `hp = rotor_plot(rt);` which generates a preview of the chord and twist schedule as a function of radius along with a uitable with the section details. `hp` is the handle of the newly created figure and may be left out if desired.

### Plotting the Results

Plotting the global results is performed via:

`hs = plot_g(bemd)`;

where `hs` is the corresponding figure handle.

Future updates will include plotting blade level results in `bld`.