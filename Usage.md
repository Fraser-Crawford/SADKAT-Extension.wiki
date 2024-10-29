# Solutions
Already defined solutions can be accessed from the "solution_definitions.py" file. These have defined values for:

* Their solvent. For current solutions, they use water, though ethanol, propanol and butanol are currently defined solvents. 
* Molar mass of solute (g/mol)
* Number of ions released on solvation (legacy)
* Solubility limit of solute in terms of kg of solute per kg of solvent
* The density of the solid solute (kg/m3)
* A fitting function of the solution density vs the mass fraction of solute in the solution
* A fitting function for finding the solution activity from the mass fraction of solute in the solution
* The real refractive index of the solid solute

These likewise need to be defined to add your own solution. For the fitting functions, its recommended to use a density vs square root of mass fraction of the solute function (polynomial fit coefficients can be entered into "fit.py" `DensityVsMassFractionFit()` function for this). The page on best practise for adding solution definitions provides a method for using E-Aim to retrieve these fits.

# Suspensions (TBI)

Suspensions represent insoluble particles suspended in a solution. Definitions for these are supplied as functions that need to be given a **particle radius**. The specific definition is then returned that can be passed into the `SuspensionDroplet` class to make your droplet. 

Information required for a suspension creating function:

* Solvent definition
* Specific heat capacity of the suspension as a function of temperature and mass fraction of particles
* Critical volume fraction (above which a shell forms), defaults to theoretical minimum of pi/6.
* Solvent viscosity vs. temperature fit

# Uniform Droplets (traditional SADKAT)

To access old SADKAT functionality, use the `UniformDroplet.from_mfs()` function.
The below example creates a 50 um radius droplet of aqueous NaCl at a mass fraction of solute of 0.1. The initial droplet temperature is 293 K and the droplet rests in 0 % humidity air at 293 K. The droplet experiences no net acceleration and has an initial position and velocity of the zero vector. 

`droplet = UniformDroplet.from_mfs(aqueous_NaCl, Atmosphere(293), np.array([0,0,0]), 50e-6, 0.1, 293)`

To evolve this droplet, use the `integrate` method on it. The below example evolves the droplet over 2 seconds:

`trajectory = droplet.integrate(2)`

'droplet' will now be in the final state of the evolution. To extract the state over time, use `complete_tracjectory`:

`dataframe = droplet.complete_trajectory()`

This dataframe will now contain an extensive list of parameters about the droplet at a large number of timesteps.

# Radial Droplets

For viscous solutions, high concentrations or fast evaporation rates, modelling internal droplet diffusion is important. Under these conditions, a concentration gradient can form internally, giving an enhanced mass fraction of solute at the surface (slowing evaporation) and thus also lowering the efflorescence time.

These droplets share an interface with uniform droplets so possess near identical usage. Again, use 'RadialDroplet.from_mfs()' now with the optional argument of "layers". Note that the solution in these droplets must be of type `ViscousSolution`.

`droplet = RadialDroplet.from_mfs(viscous_aqueous_NaCl,Atmosphere(293),np.array([0,0,0]),50e-6,0.1,293,layers=10)`

I recommend trying different numbers of layers. Too few and the behaviour will act identical to a uniform droplet. Too many and the numerical instability will be too great, causing early termination of the simulation. 

These droplets are evolved and recorded in the same way:

`trajectory = droplet.integrate(2)`

`dataframe = droplet.complete_trajectory()`

# Suspension Droplets
These are similar to `RadialDroplets` but the added material is insoluble. This means that these materials are effectively evaporating as pure water droplets (they have slightly different specific heat capacities so different wet bulb temperature). At a certain size, the insoluble material will be packed to a critical volume fraction (taken as pi/6 for a theoretical minimum) at which point a solid, immovable shell would form at the droplet surface. At this point the simulation quits, similar to the efflorescence termination. 

These droplets are defined using a `Suspension` a solvent with a viscosity fit + some information on the solid component such as density, critical volume fraction, radius and specific heat capacity. 