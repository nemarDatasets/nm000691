[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000691-blue)](https://doi.org/10.82901/nemar.nm000691)

# The 21st Century Prototyping Affordance study: fNIRS of 88 participants evaluating physical, virtual and mixed-reality prototypes


## Overview and scope of this NEMAR deposit

This repository is a curated BIDS-NIRS (`BIDSVersion` `1.10.0`, SNIRF) release derived from the public dataset "The 21st Century Prototyping Affordance study" (`10.17605/osf.io/xh9yw`, Version `2025-06-02`, https://osf.io/xh9yw/). This BIDS-NIRS conversion includes all 88 participants and all 88 continuous-wave fNIRS SNIRF recordings (`task-prototypeevaluation`, 52 channels: 26 source-detector pairs across two wavelengths recorded on NIRx at 10.1725 Hz (10.17 Hz); `MeasurementDate` is the placeholder `1985-01-01`). The upstream `fnirsdata.zip` archive, auxiliary texture images, and the 88 PsychoPy CSV logs from the upstream OSF archive are not included.

## Source and citation

- **Source title**: The 21st Century Prototyping Affordance study
- **Source dataset DOI**: https://doi.org/10.17605/osf.io/xh9yw
- **Source URL**: https://osf.io/xh9yw/
- **Pinned source version**: `2025-06-02`
- **Creators (repository metadata)**: Dybvik, Henrikke; Snider, Chris
- **Licence**: `CC-BY-4.0`
- **How to cite**: Please cite Dybvik, H. et al. (2025), Scientific Reports (https://doi.org/10.1038/s41598-025-23557-z) and Dybvik, Henrikke & Snider, Chris (2024), "The 21st Century Prototyping Affordance study" (OSF Version 2025-06-02, https://doi.org/10.17605/osf.io/xh9yw).

## Dataset summary (measured at HEAD)

- **Modality**: Functional near-infrared spectroscopy (`nirs`, continuous-wave SNIRF)
- **Participants**: 88 (`participants.tsv` columns: `participant_id`)
- **SNIRF recordings**: 88 files (`18.79` hours total)
- **BIDS task labels**: `prototypeevaluation` (`task-prototypeevaluation`)
- **Channels per recording**: 52 optical channels (2 wavelengths)
- **Sampling frequency**: 10.1725 Hz (10.17 Hz)
- **Header acquisition dates (`MeasurementDate`)**: `1985-01-01`, a placeholder in every file

## Licence and ethics

- **Licence**: Distributed under `CC-BY-4.0`, matching the open licence of the upstream release.
- **Ethics**: Approved by The Faculty of Engineering Research Ethics Committee at the University of Bristol (Ref: 18404; verbatim quote from Dybvik et al. 2025, Scientific Reports).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control summary (`dataset_description.json`, `README.md`, `summary.json`, and `report.html`) tracked in regular Git under the dataset's `CC-BY-4.0` licence; `derivatives/fnirs-montage/` holds optode montage coordinates.

## Conversion and provenance notes

- Continuous-wave optical time-series samples, time vectors, optode/probe coordinates, and event onsets/durations were converted to BIDS-NIRS SNIRF without filtering, resampling, or rescaling (`code/` documents the conversion scripts).

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-prototypeevaluation_events.json`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-p001/`..`sub-p088/nirs/`: 88 subject directories containing 88 continuous-wave SNIRF recordings (`*_task-prototypeevaluation_nirs.snirf`, 52 channels at 10.1725 Hz (10.17 Hz)) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS-NIRS conversion, QC, and scripts.
- `derivatives/neuralreport/` and `derivatives/fnirs-montage/`: automated signal-quality report and optode montage coordinates.

## Experiment and task

Human participants evaluated physical/virtual prototyping affordance conditions in the `prototypeevaluation` task while continuous-wave fNIRS (52 channels, 26 source-detector pairs across two wavelengths, NIRx at 10.1725 Hz, optode positions in `*_optodes.tsv` and `derivatives/fnirs-montage/`) was recorded across structured evaluation trials. Event markers and durations for each recording are stored in `*_task-prototypeevaluation_events.tsv` with descriptions in `task-prototypeevaluation_events.json`. For full experimental protocol, prototype conditions, and behavioral outcomes, see Dybvik et al. (2025), Scientific Reports (https://doi.org/10.1038/s41598-025-23557-z).

## Participants

`participants.tsv` contains only the `participant_id` column (`sub-p001` through `sub-p088`); no shareable demographic or group-assignment variables are included in this release.

## Channel quality

52 channels in 14 recordings receive too little light and are marked `bad`, with the reason in `status_description`: 46 are below 0.1% and 6 below 1% of the recording's typical channel intensity in most of the recording, and neither of two tests finds a heartbeat. 43 of them use detector D4 (with sources S5, S6 and S7).

Another 21 channels are as weak but show a heartbeat in at least one test. They stay `good`; check them before use: `sub-p001` S7_D4 (850 nm); `sub-p009` S6_D4 (850 nm); `sub-p016` S7_D4 (760 and 850 nm); `sub-p021` S6_D4 (760 and 850 nm), S7_D4 (760 nm); `sub-p036` S5_D4 (760 nm); `sub-p046` S7_D13 (850 nm); `sub-p050` S6_D5 (850 nm); `sub-p054` S1_D2 (760 nm), S5_D4 (760 and 850 nm), S5_D5 (760 and 850 nm); `sub-p056` S7_D4 (760 nm); `sub-p059` S7_D4 (760 and 850 nm); `sub-p072` S7_D4 (760 and 850 nm); `sub-p085` S5_D4 (760 nm).

Method: the typical intensity is the median over the channels of a recording. The heartbeat was searched between 0.8 and 2 Hz with two tests, a peak in the spectrum and a pulse in step with the bright channels.

## Known issues

The published paper (Dybvik et al., 2025) and the upstream OSF archive (`10.17605/osf.io/xh9yw`) differ in minor points; the raw data are kept as released. Two recordings were flagged as signal-quality outliers; see `derivatives/neuralreport/`.
