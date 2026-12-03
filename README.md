# ZLEP

ZLEP is a desktop tool for estimating the shear viscosity of pure liquids and mixtures using periodic-perturbation nonequilibrium molecular dynamics and extrapolation to zero driving amplitude. The workflow takes molecular structures in SMILES, temperature, and composition as inputs. It organizes parameterization, equilibration, production runs at multiple driving amplitudes, and analysis of apparent viscosity.

## Windows distribution

The first public Windows release is in preparation. Published binaries and their checksums will appear on the [Releases](https://github.com/NemoZJU/ZLEP/releases) page.

Once available, extract the Windows x64 ZIP to a writable folder and run `ZLEP-1.4.40.exe`. Keep its `_internal` directory alongside the executable.

For an initial check, open the application and enter a pure-liquid test case such as cyclohexane (`C1CCCCC1`) at 298 K. Configure and validate your computational environment before submitting a simulation.

## Simulation dependencies

Cluster execution requires access to a compatible Linux/Slurm environment with GROMACS and PACKMOL. OPLS-AA topology generation uses LigParGen. Charge generation may require an appropriate quantum-chemistry installation and charge-fitting tools, depending on the selected workflow. Install and configure these external programs separately according to their respective license terms. Enter cluster settings for your own site.

## Licensing

ZLEP is licensed under the [MIT License](LICENSE). Bundled third-party components are governed by their own licenses and notices.
