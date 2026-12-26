# ZLEP

ZLEP estimates the shear viscosity of pure liquids and mixtures using periodic-perturbation nonequilibrium molecular dynamics and extrapolation to zero driving amplitude. The Windows application takes molecular structures in SMILES, temperature, and composition, and uses a Linux Slurm cluster to run the calculations.

## Download ZLEP 1.4.45 for Windows x64

[**English**](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.45/ZLEP-1.4.45-EN-Windows-x64.zip) · [**中文**](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.45/ZLEP-1.4.45-Windows-x64.zip) · [Release notes and SHA-256](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.45) · [Cluster installation and dependencies](docs/deployment-v1.4.45.md)

## Try ZLEP without a cluster

1. Extract the complete Windows ZIP into a writable folder. Keep `_internal` beside `ZLEP-1.4.45.exe` and run the EXE. The desktop runtime is included.
2. Choose **Offline example** (离线结果示例). Explore the archived ethanol density and the nine apparent viscosities at 298 K. The recorded five-point linear fit gives a zero-amplitude estimate of 0.812110 cP. See `examples/ethanol/SOURCES.md` in the ZIP for provenance.
3. To start a calculation, enter `CCO` and `298` K in **Configuration** (配置). Check the ethanol structure. You can save a draft as a `.zlep` file and reopen it with **Open project…** (打开计算文件…). Each ordinary launch opens a new calculation.

## Run a simulation

Use a Linux account with SSH/SFTP and a Slurm partition. The standard ethanol route uses MPI-enabled GROMACS, Packmol, Python, LigParGen and BOSS. Gaussian RESP also requires Gaussian 16, formchk and Multiwfn. See the [installation guide](docs/deployment-v1.4.45.md) for official downloads, site mappings, permissions and checks.

In **HPC connection** (超算连接), enter the site settings or import your site JSON. Select **Save site** (保存站点) and **Check partition** (查询分区). Use **Prepare site** (检查并准备站点) to review the shared scripts needed for the chosen calculation. Run **Check environment** (检查环境), then review the inputs and resource request before confirming **Submit calculation** (提交计算). Record the Slurm job ID and follow the run under **Monitor** (监控).

## Video guides

- [Set up a Slurm connection](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-slurm-connection.mp4) (1:19). Recorded with v1.4.40. In v1.4.45 the site settings are in the connection dialog.
- [Enter ethanol and explore the desktop](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-1.4.40-ethanol-demo.mp4). This v1.4.40 example stops before submission.
- [Monitor a cyclohexane calculation at 298 K and inspect the results](docs/zlep-cyclohexane-298k-results.mp4). The development build demonstrates additional fit comparisons and the streaming velocity profile.
- [Set up and inspect a water–ethanol mixture](docs/zlep-water-ethanol-workflow.mp4) (1:10). A development build illustrates the 50:50 molar composition, monitoring and diagnostic results.

## Version and verification

The English edition includes an English interface and quick-start guides. Its 175 ZLEP backend modules are identical to those in the original Chinese build. The Chinese archive remains unchanged. Both editions use the same standard linear extrapolation. Original simulation scripts, external logs and some diagnostic messages can retain their source language. The additional model controls shown in development videos may differ from this release.

Offline checks covered startup, the ethanol example, site preflight with simulated connections, and consistency between the selected charge source and generated job files. Live execution on a third-party cluster has not been verified for this build.

For reproducibility, the [v1.4.40 release](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.40) and its [deployment guide](docs/deployment-v1.4.40.md) remain available.

## License

ZLEP's own material is licensed under the [MIT License](LICENSE). The Windows archive includes notices for bundled third-party components. Install cluster software under the terms provided by its developers.
