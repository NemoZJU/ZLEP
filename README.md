# ZLEP

ZLEP estimates the shear viscosity of pure liquids and mixtures using periodic-perturbation nonequilibrium molecular dynamics and extrapolation to zero driving amplitude. The desktop workflow uses molecular structures in SMILES, temperature, and composition to prepare and analyze calculations.

## Download for Windows

Download [ZLEP 1.4.40 for Windows x64](https://github.com/NemoZJU/ZLEP/releases/tag/v1.4.40). Verify the ZIP against `SHA256SUMS.txt`, extract it to a writable folder, and start `ZLEP-1.4.40.exe`. Keep the `_internal` directory beside the executable.

For a configuration check, select the pure-liquid route and enter `CCO` at `313 K` for ethanol. Follow `WINDOWS_START.md` and `zlep_site.example.json` in the archive to configure your own Slurm site. Cluster tools are installed separately.

The public build has been tested offline for startup, desktop configuration and site-dependent packet generation. Its external-cluster execution has not undergone a live acceptance test.

## License

ZLEP's own material is licensed under the [MIT License](LICENSE). The Windows archive includes license notices for its third-party components.
