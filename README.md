[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001791-blue)](https://doi.org/10.82901/nemar.nm001791)

# EEG Data from a Within-Subjects Study Comparing P300 Speller Performance with Different Electrode Sets

## Overview
This dataset contains raw EEG recordings from 10 participants (`sub-01` through `sub-10`) who completed a P300 speller task using four different electrode sets (`4`, `6`, `8`, and `16` channels) at 500 Hz.

## Source & License
- **Source:** https://zenodo.org/records/13870023 (`doi:10.5281/zenodo.13870023`, Version `1`)
- **Associated Publication:** https://doi.org/10.1109/embc53108.2024.10782158
- **Authors:** Noble, Sandra-Carina; Ward, Tomas; Ringwood, John
- **License:** CC-BY-4.0

## Ethics
Approved by the Maynooth University Biomedical and Life Sciences Research Ethics Sub-Committee (`BSRESC-2023-36713`), with written informed consent obtained from all participants (Noble, Ward, & Ringwood, IEEE EMBC 2024, `doi:10.1109/embc53108.2024.10782158`).

## Experimental Design & Label Key
- `acq-4ch`: Pz, POz, P7, P8
- `acq-6ch`: Pz, POz, P3, P4, O1, O2
- `acq-8ch`: Cz, Pz, POz, P3, P4, O1, O2, Oz
- `acq-16ch`: FC1, FC2, C3, C4, Cz, CP1, CP2, Pz, POz, P3, P4, P7, P8, O1, O2, Oz
- `run-01`: 3 flashes per row/column (`run-3-raw-*.mat` upstream)
- `run-02`: 5 flashes per row/column (`run-5-raw-*.mat` upstream)
- `run-03`: 10 flashes per row/column (`run-10-raw-*.mat` upstream)
- `lighting_condition` in `participants.tsv`: `natural_light` (`sub-01` to `sub-05`), `artificial_light` (`sub-06` to `sub-10`).

## File Reconciliation
- Converted: 120 raw `.mat` EEG runs (10 subjects x 4 electrode sets x 3 runs) to BrainVision format (`.vhdr`, `.vmrk`, `.eeg`).
- Events: all 120 `*_events.tsv` files map all 25 OpenViBE / BioSig GDF numeric `value` codes 1-to-1 to standardized `trial_type` stimulation identifiers (`OVTK_StimulationId_ExperimentStart`/`Stop`, `SegmentStart`/`Stop`, `TrialStart`/`Stop`, `RestStart`/`Stop`, `VisualStimulationStart`/`Stop`, `Label_01`..`Label_0C`, `Target`/`NonTarget`, and `OVTK_GDF_Incorrect`), documented in root `task-p300speller_events.json`.
- Omitted: `.ov` OpenViBE duplicates of the same runs, `calibration-signal*.ov` calibration files, `.cfg` classifier/spatial-filter config files, and `log.txt`.

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, experimental design, electrode set key, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (10 participants with `lighting_condition`).
- `task-p300speller_events.json`: event sidecar documenting `trial_type` and numeric `value` codes across all 120 runs.
- `sub-01/eeg/` .. `sub-10/eeg/`: 120 continuous BrainVision EEG recordings (10 participants × 4 electrode configurations [4, 6, 8, 16 channels] × 3 runs, 500 Hz) with sidecars, channel tables, and event tables.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
