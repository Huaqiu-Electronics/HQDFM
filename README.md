# HQDFM

[HQDFM](https://dfm.hqpcb.com/) is Huaqiu's PCB design-for-manufacturing (DFM) application. It helps engineers review PCB manufacturing data, visualize Gerber files, and identify potential fabrication and assembly issues.

## Purpose of this repository

This repository distributes the Windows HQDFM release package used by the [DSH desktop](https://github.com/Huaqiu-Electronics/dsh-pcb-eda).

HQDFM releases published here are consumed by the DSH Windows packaging CI. The pipeline downloads the selected release and bundles HQDFM with the DSH desktop distribution, so users can access the DFM workflow without installing HQDFM separately.

This is a release-distribution repository, not the HQDFM source-code repository.

## Releases

- Download the required Windows package from [GitHub Releases](https://github.com/Huaqiu-Electronics/HQDFM/releases).
- DSH packaging should consume a specific release version rather than an unpinned latest build.
- Keep each release's version and assets available for reproducible packaging.

## Product

For product information and the online DFM tools, visit the [HQDFM website](https://dfm.hqpcb.com/).
