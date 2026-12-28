### LEJEND (LEnnard-Jones Engine for N-body Dynamics)
LEJEND is a desktop interface for running three-dimensional Lennard–Jones molecular dynamics simulations.

[![https://doi.org/10.5281/zenodo.25728460](https://doi.org/10.5281/zenodo.25728460.svg)](https://doi.org/10.5281/zenodo.25728460)

**Version:** 1.0.0  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** CC BY-ND 4.0 
***
**Simulation parameters:**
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
**Boundary conditions:**
- PBC: Periodic boundary conditions with the minimum-image convention.
- SBX: Reflective solid-box boundary conditions. For PBC, the cutoff must not exceed half the smallest box length. The simulation uses a shifted-force Lennard–Jones potential.
***
**Execution:**
- Select the simulation parameters.
- Select PBC or SBX.
- Select an installed Fortran compiler.
- Press Run. LEJEND compiles the MD and MSD programs, runs the simulation, and places the output files in the RESULTS directory.
***
**Output files:**
- pos.xyz: contains Cartesian atomic positions, readable by XMakemol visualizer.
- tpz.out: contains step, time, temperature, pressure and compressibility.
- kpe.out: contains step, time, kinetic, potential, and total energies.
- meanvals.out: Statistical averages after the equilibration interval.
- msd.out: Average mean-squared displacement of the whole system.
- tpz.out, kpe.out, and msd.out contain columns if data and can be plotted using plotter applications like Gnuplot.
***
**Requirements:**
- Linux
- Python 3
- gfortran or ifort
- XMakemol (only for visualization)
***
**How to run:**
Make the executable file runnable and launch the application:
```bash
chmod +x LEJEND.x
./LEJEND.x
```
Alternatively, right-click the `LEJEND.x` file and select **Execute** to launch the application.
***
**Units:**
LEJEND uses the reduced Lennard–Jones unit system. The computed quantities are expressed in terms of the characteristic length scale \(\sigma\), energy scale \(\varepsilon\), particle mass \(m\), and Boltzmann constant \(k_B\).

| Quantity | Reduced Unit | Physical Unit |
|---|---|---|
| Time | \(t^*\) | \(\tau = \sigma\sqrt{m/\varepsilon}\) |
| Energy | \(E^*\) | \(\varepsilon\) |
| Pressure | \(P^*\) | \(\varepsilon/\sigma^3\) |
| Mean Squared Displacement (MSD) | \(\mathrm{MSD}^*\) | \(\sigma^2\) |
| Position | \(r^*\) | \(\sigma\) |
| Temperature | \(T^*\) | \(\varepsilon/k_B\) |

The reduced quantities are defined as:

\[
t^* = \frac{t}{\tau}, \qquad
E^* = \frac{E}{\varepsilon}
\]

\[
P^* = \frac{P\sigma^3}{\varepsilon}, \qquad
\mathrm{MSD}^* = \frac{\mathrm{MSD}}{\sigma^2}
\]

\[
r^* = \frac{r}{\sigma}, \qquad
T^* = \frac{k_B T}{\varepsilon}
\]

where the characteristic time is:

\[
\tau = \sigma\sqrt{\frac{m}{\varepsilon}}
\]

For the standard reduced-unit convention, \(m^* = \sigma^* = \varepsilon^* = k_B^* = 1\).
***
**Theory, citation, and acknowledgement:**
In case you use LEJEND in your research, PLEASE cite the following
work:

A. Shekaari, M. Jafari, A concise introduction to molecular dynamics simulation: theory and programming, arXiv:2103.16944.

https://doi.org/10.48550/arXiv.2103.16944
***
**Video Tutorial:**
Watch the following video to learn how to use LEJEND.x:

[How_to_Run](https://github.com/ashkanshekaari/LEJEND-LEnnard-Jones-Engine-for-N-body-Dynamics/issues/2#issue-7341080697)
[How_to_Visualize](https://github.com/ashkanshekaari/LEJEND-LEnnard-Jones-Engine-for-N-body-Dynamics/issues/1#issue-7341005403)
