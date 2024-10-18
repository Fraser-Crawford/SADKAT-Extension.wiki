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

These likewise need to be defined to add your own solution. For the fitting functions, its recommended to use a density vs square root of mass fraction of the solute function (polynomial fit coefficients can be entered into "fit.py" [DensityVsMassFractionFit] function for this).

