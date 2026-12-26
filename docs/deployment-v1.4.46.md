# Deploy ZLEP v1.4.46 on a Linux Slurm cluster

Download the [English](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.46/ZLEP-1.4.46-EN-Windows-x64.zip) or [Chinese](https://github.com/NemoZJU/ZLEP/releases/download/v1.4.46/ZLEP-1.4.46-Windows-x64.zip) edition. Extract each edition to its own folder. Both editions use the same desktop workspace and cluster configuration.

The Windows ZIP contains the desktop runtime, the site template `zlep_site.example.json`, and the workflow files. Keep both `_internal` and `examples` next to the executable. To calculate viscosity, configure a compatible cluster account and complete the checks below.

[Watch the v1.4.40 cluster-connection setup video](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-slurm-connection.mp4) for the site fields, SSH key and environment check. Version 1.4.46 lets you enter or import the site configuration in the desktop connection dialog.

## 1. Reuse your cluster's installations

On a managed cluster, start with its software catalog or `module avail`. Ask your administrator for the SSH host and port, a writable shared job directory, a Slurm partition and its installation prefix, and the MPI/GROMACS module or startup script. The v1.4.46 workflow uses `srun` with PMI-2. The selected partition and policy must also allow the workflow's allocation of four nodes, 32 total MPI ranks, and four OpenMP threads per rank.

| Cluster software | Used for | Official source and installation |
| --- | --- | --- |
| SSH/SFTP and Slurm | Connecting, submitting, and reading job status | Use the cluster's SSH/SFTP service and Slurm client commands `sbatch`, `squeue`, `sacct`, `sinfo`, and `srun`. For administrators, see [OpenSSH](https://www.openssh.com/), [Slurm downloads](https://www.schedmd.com/download-slurm/), and the [Slurm MPI/PMI setup guide](https://slurm.schedmd.com/mpi_guide.html). |
| GROMACS 2024.4 and MPI | Equilibration, production, and analysis | Load the site module that supplies `gmx_mpi`. For a new build, use the cluster's MPI stack, build with `-DGMX_MPI=ON`, and source the installed `bin/GMXRC` from the site environment script. See the [GROMACS 2024.4 installation guide](https://manual.gromacs.org/2024.4/install-guide/index.html). |
| Packmol | Preparing the initial box | Load an existing module or install a Linux build from the [Packmol releases](https://github.com/m3g/packmol/releases). The release template references Packmol 17.333. Map the template directory to the directory containing your site's executable named `packmol`. |
| Python and analysis packages | Running the bundled scripts | Use a site environment or create one with [conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/) or [Python](https://www.python.org/downloads/). The standard workflow uses `numpy`, `pandas`, `scipy`, `matplotlib`, and `openpyxl`. Check these packages with the specific `python3` that the mapped workflow launches. |
| LigParGen and BOSS | Automatic OPLS-AA parameter generation for organic molecules, including those with fitted RESP charges | Install the [LigParGen command-line program](https://github.com/Isra3l/ligpargen) in a Linux environment with RDKit and Open Babel as described upstream. Obtain [BOSS from the Jorgensen lab](https://jorgensenresearch.com/software), set `BOSSdir` to the directory containing `BOSS`, and run the upstream LigParGen tests. Ask your site administrator about runtime libraries if the BOSS executable fails to load. |
| Gaussian 16, `formchk`, and Multiwfn | Additional dependencies for Gaussian RESP | Obtain Gaussian through your institution's license or [Gaussian ordering](https://gaussian.com/contact/). Load the site module or follow the [vendor's Linux installation and environment instructions](https://gaussian.com/g16/g16src_install.pdf). Extract the [Multiwfn Linux command-line build](http://sobereva.com/multiwfn/download.html) on a shared filesystem and follow the vendor instructions for runtime libraries and settings. The [official Multiwfn quick start](http://sobereva.com/multiwfn/misc/Multiwfn%20quick%20start.pdf) links to the downloads and manual. |
| ORCA | Additional dependency for the single-component ORCA RESP option | Obtain a Linux build and follow the [ORCA installation guide](https://www.faccts.de/docs/orca/6.1/tutorials/first_steps/install.html). Use the MPI version recommended by that build and enter the full Linux path to `orca` in ZLEP. The mixture route uses Gaussian for RESP. |

Start with the **LigParGen CM1A** route for the ethanol example. Gaussian, Multiwfn, and ORCA can be set up later if you need the corresponding RESP route.

Run these read-only checks in the intended cluster environment. Substitute the site paths before running:

```bash
source /apps/gromacs/load-gromacs.sh
command -v sbatch squeue sacct sinfo srun gmx_mpi
gmx_mpi --version
srun --mpi=list
sinfo -h -p compute -o '%P'

/apps/zlep/env/bin/python3 -c 'import numpy, pandas, scipy, matplotlib, openpyxl'
ls -l /apps/zlep/env/bin/ligpargen /apps/boss/BOSS /apps/packmol/bin/packmol
```

Check that the partition appears, PMI-2 is supported, and the paths work from compute nodes as well as the login node. For Gaussian RESP, also source the Gaussian environment file and check `g16`, `formchk`, and the mapped `Multiwfn` executable.

## 2. Set up the site profile and the shared scripts

1. Extract the full ZIP, start `ZLEP-1.4.46.exe`, and open **HPC connection** (超算连接). Enter the SSH host, numeric port, username, key path, remote job directory and Slurm partition. Alternatively, use **Import site JSON** (导入站点 JSON) to import your previous site file. Store private keys outside the application directory.
2. Set the GROMACS environment script to the absolute path of a Bash script on the cluster that loads MPI and GROMACS. Set the Gaussian environment script for Gaussian RESP. It may be left blank for CM1A.
3. Map the paths using the bundled `zlep_site.example.json` as a starting point. Keep the template paths on the left. Change the right side to absolute paths at your site. Choose a writable directory for the first mapping. The most specific mapping takes precedence.
4. Click **Save site** (保存站点), then **Check partition** (查询分区) to verify the partition on the cluster. Settings and drafts use the Windows user workspace under `%APPDATA%\ZLEP Public`. Launching ZLEP directly starts a new calculation. Open an existing `.zlep` file explicitly to resume work.

Example `path_prefixes` for a site that installed the listed tools under `/apps`. Adapt the right-hand paths to your site:

```json
"path_prefixes": {
  "/work/home/zlep-user": "/home/researcher/zlep-site",
  "/opt/gridview/slurm": "/apps/slurm",
  "/work/home/zlep-user/.conda/envs/my_openbabel_env/bin": "/apps/zlep/env/bin",
  "/work/home/zlep-user/software/LigParGen/boss": "/apps/boss",
  "/work/home/zlep-user/software/packmol-17.333": "/apps/packmol/bin",
  "/work/home/zlep-user/software/g16": "/apps/gaussian/g16",
  "/work/home/zlep-user/Multiwfn_3.8_dev_bin_Linux": "/apps/multiwfn/bin"
}
```

For example, the preflight translates `/work/home/zlep-user/software/packmol-17.333/packmol` to `/apps/packmol/bin/packmol`. With the mapping above, the standard PMI-2 library path translates to `/apps/slurm/lib/libpmi2.so`. If your site keeps it elsewhere, add an exact file mapping for `/opt/gridview/slurm/lib/libpmi2.so` to the site-provided library. Use absolute paths even for files in your home directory.

## 3. Check the environment and run the ethanol example

1. On the **Configuration (配置)** page, enter `CCO` and `298` K. Check the displayed ethanol structure. In **Defaults → Molecular parameters and charges** (默认配置 → 分子参数与电荷), select the LigParGen CM1A charge route.
2. Open **HPC connection → Prepare site** (超算连接 → 检查并准备站点). Review each source and destination. Use **Check remote files** (检查远端) to compare checksums, then **Upload missing files** (补齐缺项) to upload missing files after review. This installs shared workflow files only. Install the external programs listed above separately. If a remote file has a different checksum, review it with the site administrator. ZLEP leaves that file in place.
3. Run **Check environment** (检查环境). Resolve any failed checks, including missing scripts and permissions, before submission.
4. Select **Submit calculation (提交计算)**, review the generated settings and cluster allocation, and confirm. When a job number appears, open **Monitor (监控)**. After the analysis completes, use **Results (结果)** to view the outputs.

| If a check fails | First place to look |
| --- | --- |
| Site profile not found | Open **HPC connection** (超算连接), enter or import the settings, and click **Save site** (保存站点). |
| Connection does not match the profile | Check the active site, host, port, SSH key and username, then save the changes. |
| Packmol or LigParGen missing | Match the full expected executable path to the installed path, then test permissions from the cluster account. |
| GROMACS or MPI missing | Check the environment script in a non-interactive Bash shell and confirm the Slurm MPI configuration with the site administrator. |
| Shared file missing or hash mismatch | Review the source, target and checksum with **Prepare site** (检查并准备站点). Resolve conflicting files before continuing. |

The [ethanol recording](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-1.4.40-ethanol-demo.mp4) shows the v1.4.40 interface. The site setup steps above apply to v1.4.46. Live third-party cluster execution has yet to be validated for this release.

For a complete results example, see [cyclohexane at 298 K](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-cyclohexane-298k-results.mp4). The video replays job monitoring and the completed results in an earlier development interface.

The [water–ethanol workflow video](https://raw.githubusercontent.com/NemoZJU/ZLEP/main/docs/zlep-water-ethanol-workflow.mp4) illustrates mixture setup, monitoring and result diagnostics in the development interface.

## Offline analysis

**Offline example → Cyclohexane · Quentrec** (离线结果示例 → 环己烷 · Quentrec) loads `examples/cyclohexane/e_apparent.csv` and fits it locally. No installation of Python or a cluster connection is needed.

For this 298 K example, each apparent viscosity is 1000 divided by the mean GROMACS inverse viscosity between 250 and 2500 ps. The nine driving amplitudes range from 0.005 to 0.045 nm ps⁻². Point uncertainties are propagated from five blocks. The curve uses equal weights and the dashed segment shows extrapolation to zero.

The model is ηapp = η₀ + aΛ²/(Λ² + b), with b > 0 ([Gui et al., J. Chem. Phys. 163, 144118, eq 8](https://doi.org/10.1063/5.0292399)). The conditional standard error uses the regression Jacobian and n − 3 residual degrees of freedom. With all nine points, η₀ = 0.736716 cP, SE = 0.002083 cP and R² = 0.997067. R² measures fit to the simulated data. It does not assess experimental accuracy.

For a saved job, open **Results → Quentrec · All amplitudes**. The fit uses the current series of amplitude and viscosity pairs in `all_points`, regardless of the original selection flags. Choose **Archived result** to inspect the original analysis. **Save fit** writes a JSON report and **Save plot** saves a PNG. The full results export also adds `Quentrec.json` for all temperatures.

A new fit requires finite positive values at four or more distinct amplitudes. A series with no identifiable finite minimum is marked unresolved. No amplitudes are dropped automatically. The recorded analysis remains available.

### PowerShell

From the extracted application directory run

```powershell
& .\ZLEP-1.4.46.exe --quentrec cyclohexane cyclohexane.json | Out-Null
Get-Content .\cyclohexane.json -Raw | ConvertFrom-Json | Select-Object eta0_cP, conditional_SE_cP, r_squared
```

For your own single-temperature dataset, replace `cyclohexane` with a CSV path. Use columns `amplitude` (nm ps⁻²) and `eta_cP` (cP). Choose a new output name ending in `.json`. The exit code is 0 for a finite fit, 2 for an input/output error and 3 for an unresolved fit.
