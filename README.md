### LEJEND (LEnnard-Jones Engine for N-body Dynamics)
LEJEND is a desktop interface for running three-dimensional Lennard–Jones molecular dynamics simulations.


***
# OVERVIEW:

LEJEND is a desktop interface for running a three-dimensional Lennard–Jones molecular-dynamics simulation.

- Version: 1.0.0

Developed by Ashkan Shekaari
ORCID: https://orcid.org/0000-0002-7434-467X
***
# SIMULATION PARAMETERS:
- num. of steps: Total number of integration steps.
- num. of atoms: Number of particles in the system.
- timestep: Integration timestep in reduced Lennard–Jones units.
- equilibration steps: Number of initial steps excluded from statistical averages to allow the system to reach equilibrium.
- target temperature: Target system temperature maintained by the thermostat (NVT ensemble).
- sigma: Lennard–Jones characteristic length scale.
- epsilon: Lennard–Jones characteristic energy scale.
- cutoff radius: Interaction cutoff distance used to limit the computational cost of pairwise interactions.
- cubic box size: Length of the simulation box along each Cartesian direction (x, y, and z).
***
# BOUNDARY CONDITIONS:

- PBC: Periodic boundary conditions with the minimum-image convention.
- SBX: Reflective solid-box boundary conditions. For PBC, the cutoff must not exceed half the smallest box length. The simulation uses a shifted-force Lennard–Jones potential.
***
# EXECUTION:
- Select the simulation parameters.
- Select PBC or SBX.
- Select an installed Fortran compiler.
- Press Run. LEJEND compiles the MD and MSD programs, runs the simulation, and places the output files in the RESULTS directory.
***
# OUTPUT FILES:
- pos.xyz: contains Cartesian atomic positions, readable by XMakemol visualizer.
- tpz.out: contains step, time, temperature, pressure and compressibility.
- kpe.out: contains step, time, kinetic, potential, and total energies.
- meanvals.out: Statistical averages after the equilibration interval.
- msd.out: Average mean-squared displacement of the whole system.
- tpz.out, kpe.out, and msd.out contain columns if data and can be plotted using plotter applications like Gnuplot.
***
# REQUIREMENTS:

- Linux
- Python 3
- gfortran or ifort
***
# UNITS:

The code uses reduced Lennard–Jones units. The characteristic time scale is tau = sigma * sqrt(mass/epsilon). The implementation sets the particle mass to one. The reported time is therefore expressed in the corresponding reduced time unit.
***
# CITATION AND ACKNOWLEDGEMENT:

In case you use LEJEND in your research, PLEASE cite the following
work:

A. Shekaari, M. Jafari, A concise introduction to molecular dynamics simulation: theory and programming, arXiv:2103.16944.

https://doi.org/10.48550/arXiv.2103.16944
