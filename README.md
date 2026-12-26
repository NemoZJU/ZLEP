# ZLEP

ZLEP estimates the shear viscosity of pure liquids and mixtures using periodic-perturbation nonequilibrium molecular dynamics and extrapolation to zero driving amplitude. The Windows application takes molecular structures in SMILES, temperature, and composition, and uses a Linux Slurm cluster to run the calculations.

## Download ZLEP 1.4.46 for Windows x64

[**English**](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.46/ZLEP-1.4.46-EN-Windows-x64.zip) · [**中文**](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.46/ZLEP-1.4.46-Windows-x64.zip) · [Release notes and SHA-256](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.46) · [Cluster installation and dependencies](docs/deployment-v1.4.46.md)

## Try ZLEP without a cluster

1. Extract the complete Windows ZIP into a writable folder. Keep `_internal` and `examples` beside `ZLEP-1.4.46.exe` and run the EXE. The desktop runtime is included.
2. Open **Offline example → Cyclohexane · Quentrec** (离线结果示例 → 环己烷 · Quentrec). The app fits the nine supplied apparent viscosities at 298 K. Expect **η₀ = 0.736716 cP**, conditional SE = 0.002083 cP and **R² = 0.997067**. See `examples/cyclohexane` for the CSV, time window and block means.
3. The **Ethanol · Archived fit** tab retains the earlier ethanol example and its original five-point result.
4. To start a calculation, enter `CCO` and `298` K in **Configuration** (配置). Check the ethanol structure. You can save a draft as a `.zlep` file and reopen it with **Open project…** (打开计算文件…). Each ordinary launch opens a new calculation.

## Analyze a completed calculation

Open **Results** (结果). **Quentrec · All amplitudes** fits the current series with equal weights. **Save fit** writes the parameters and residuals to JSON. **Save plot** exports the graph as a PNG. Switch to **Archived result** (原作业结果) to view the original report. Full exports include `Quentrec.json` alongside the original files.

The nonlinear fit follows [Gui et al., eq 8](https://doi.org/10.1063/5.0292399). A series requires at least four distinct positive amplitudes for the three-parameter fit and its conditional standard error. If the best fit is at a parameter limit, ZLEP flags it for review and retains the points. See [offline analysis and command-line instructions](docs/deployment-v1.4.46.md#offline-analysis).

## Run a simulation

Use a Linux account with SSH/SFTP and a Slurm partition. The standard ethanol route uses MPI-enabled GROMACS, Packmol, Python, LigParGen and BOSS. Gaussian RESP also requires Gaussian 16, formchk and Multiwfn. See the [installation guide](docs/deployment-v1.4.46.md) for official downloads, site mappings, permissions and checks.

In **HPC connection** (超算连接), enter the site settings or import your site JSON. Select **Save site** (保存站点) and **Check partition** (查询分区). Use **Prepare site** (检查并准备站点) to review the shared scripts needed for the chosen calculation. Run **Check environment** (检查环境), then review the inputs and resource request before confirming **Submit calculation** (提交计算). Record the Slurm job ID and follow the run under **Monitor** (监控).

## Video guides

- [Set up a Slurm connection](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-slurm-connection.mp4) (1:19). Recorded with v1.4.40. In v1.4.46 the site settings are in the connection dialog.
- [Enter ethanol and explore the desktop](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-1.4.40-ethanol-demo.mp4). This v1.4.40 example stops before submission.
- [Monitor a cyclohexane calculation at 298 K and inspect the results](docs/zlep-cyclohexane-298k-results.mp4). The development build demonstrates additional fit comparisons and the streaming velocity profile.
- [Set up and inspect a water–ethanol mixture](docs/zlep-water-ethanol-workflow.mp4) (1:10). A development build illustrates the 50:50 molar composition, monitoring and diagnostic results.

## Version and verification

Both editions use the same Quentrec calculation. The desktop and exported results were checked against a cyclohexane simulation at 298 K. The [verification record](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.46/verification.json) includes package hashes and fit parameters. This release was tested offline using existing data. Cluster execution was not repeated. Logs and external tools may retain their original language.

Earlier downloads and instructions remain available for [v1.4.45](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.45) ([guide](docs/deployment-v1.4.45.md)) and [v1.4.40](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.40) ([guide](docs/deployment-v1.4.40.md)).

## License

ZLEP's own material is licensed under the [MIT License](LICENSE). The Windows archive includes notices for bundled third-party components. Install cluster software under the terms provided by its developers.
