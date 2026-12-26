# The 21st Century Prototyping Affordance study


## Overview and scope of this NEMAR deposit

This repository is a curated BIDS-NIRS (`BIDSVersion` `1.10.0`, SNIRF) release derived from the public dataset "The 21st Century Prototyping Affordance study" (`10.17605/osf.io/xh9yw`, Version `2025-06-02`, https://osf.io/xh9yw/). This BIDS-NIRS conversion includes all 88 participants and all 88 continuous-wave fNIRS SNIRF recordings (`task-prototypeevaluation`, 52 channels: 26 source-detector pairs across two wavelengths recorded on NIRx at 10.1725 Hz (10.17 Hz); `MeasurementDate` coarsened to `1985-01-01`). The upstream `fnirsdata.zip` archive, auxiliary texture images, and the 88 timestamped PsychoPy CSV logs from the upstream OSF archive are omitted so no day-level acquisition timestamps remain in file names or headers.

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
- **Header acquisition dates (`MeasurementDate`)**: `1985-01-01` (coarsened so no day-level acquisition dates are retained)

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

## Known issues

Earlier revisions noted minor discrepancies between the published paper (Dybvik et al., 2025) and the upstream OSF archive (`10.17605/osf.io/xh9yw`, where raw data are kept as released), as well as two recordings flagged as signal-quality outliers during automated QC; exact per-recording metrics are summarized in `derivatives/neuralreport/report.html` and `derivatives/neuralreport/summary.json`, and version history is recorded in `CHANGES`.
