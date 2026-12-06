# ZLEP

ZLEP estimates the shear viscosity of pure liquids and mixtures using periodic-perturbation nonequilibrium molecular dynamics and extrapolation to zero driving amplitude. The Windows application takes molecular structures in SMILES, temperature, and composition, and uses a Linux Slurm cluster to run the calculations.

## Video guides

- [Configure a Slurm cluster connection](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-slurm-connection.mp4) (1:19). Covers the v1.4.40 site file, SSH key, Slurm partition, tool paths, and environment checks.
- [Run and inspect a water–ethanol mixture](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-water-ethanol-workflow.mp4) (1:10). The development interface shows 50:50 mol% composition, six-amplitude monitoring, and how to read diagnostic results when the fit fails its check.

## Complete example: cyclohexane at 298 K

[Watch the complete results walkthrough](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-cyclohexane-298k-results.mp4) · [Open the MP4 on GitHub](docs/zlep-cyclohexane-298k-results.mp4)

The recording shows how to find a submitted cyclohexane job by Slurm ID, refresh its progress, and follow the simulation stages. It then shows the NPT density, nine apparent-viscosity values with error bars, three extrapolation methods, and the streaming velocity profile. The comparison controls are shown in the ZLEP 1.4.45 development interface. The public Windows download below is v1.4.40.

## Quick start on Windows

1. Download [ZLEP 1.4.40 for Windows x64](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.40/ZLEP-1.4.40-Windows-x64.zip). The [release page](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.40) provides the SHA-256 checksum.
2. Extract the complete ZIP to a writable folder. Open `ZLEP-1.4.40.exe` and keep `_internal` beside it. The archive bundles the desktop runtime.
3. To try the interface before setting up a cluster, enter `CCO` in **SMILES** and `313` in **Temperature (K)**. ZLEP displays the structure of ethanol.
4. To run this example, follow the [Linux cluster setup guide](docs/deployment-v1.4.40.md), then use **Check environment** in the connection dialog.

[**Watch the ethanol quick-start recording**](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-1.4.40-ethanol-demo.mp4) · [Open the video file on GitHub](docs/zlep-1.4.40-ethanol-demo.mp4)

The recording uses the v1.4.40 desktop interface with English captions. It shows local setup and the controls for connecting to a cluster, monitoring jobs, and viewing results. It uses an example hostname and stops before submitting a job.

## What the cluster needs

Use a Linux account with SSH/SFTP and access to a Slurm partition. On the cluster, the standard ethanol route uses MPI-enabled GROMACS, Packmol, a Python environment, and LigParGen with BOSS. Gaussian 16 and Multiwfn are needed for Gaussian RESP. The [deployment guide](docs/deployment-v1.4.40.md) has official download links, installation order, example path mappings, and preflight checks.

This release was tested offline for startup, desktop configuration, and generation of site-specific job files. Live execution on a third-party cluster has yet to be validated for v1.4.40.

## License

ZLEP's own material is licensed under the [MIT License](LICENSE). The Windows archive includes notices for bundled third-party components. Install cluster software under the terms provided by its developers.
