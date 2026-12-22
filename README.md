# A database of high-density surface electromyogram signals comprising 65 hand gestures performed in an isometric manner

## Overview

Continuous 2048 Hz 128-channel high-density surface electromyography (HD-sEMG; OT Bioelettronica Quattrocento with two 64-contact `8 × 8` `ELSCH064NM3` 10 mm inter-electrode grids positioned over the volar flexors `FLEX01`–`FLEX64` and dorsal extensors `EXT01`–`EXT64` of the right forearm, `10–900 Hz` hardware bandpass, offline zero-phase `50 Hz` bandstop filter) recorded across 20 healthy right-handed adult participants (`sub-01`–`sub-20`, 14 male / 6 female, ages 25–57 years; per-subject sex/age not itemized in upstream files) performing 65 unique isometric single- and multi-degree-of-freedom hand and wrist gestures (`66` movement blocks × `5` repetitions separated by `5 s` rest intervals, `18.3756 hours` total across `20` recordings), converted to 24-bit BIDS-EMG (`*.bdf`, `DatasetType = "raw"`) from Figshare collection `10.6084/m9.figshare.c.5090861.v2` (Version `2`; Malešević et al., 2021, *Scientific Data*).

## Subset Scope, Channel Quality Annotations, and Event Timings

- **Scope**: All 20 participant MATLAB v7.3 files (`s1.mat`–`s20.mat`, including the version 2 replacement of `s5.mat` in `Subject_5` `10.6084/m9.figshare.12807986.v2`) are converted to continuous 128-channel 24-bit BIDS-EMG `.bdf` recordings (`sub-01`–`sub-20`, `task-isometricgestures`). Auxiliary strain-gauge voltage matrices (`force`, `L × 9`) and Boolean DoF lookup matrices (`labels`, `adjusted_label`) remain in the upstream MATLAB files and are omitted here so the BIDS electrophysiological recordings contain strictly the 128 forearm HD-sEMG channels.
- **Channel Quality**: Per Malešević et al. (2021, *Outlier scores*), channel 128 (`EXT64`, the terminal contact of the second electrode grid) is marked `status = "bad"` because it lacks a paired consecutive contact in longitudinal differential mode, and per-channel interquartile outlier scores (`outlier_scores_flexors`, `outlier_scores_extensors`) are preserved in `status_description` of `*_channels.tsv` (`status = "bad"` when `outlier_score > 5`).
- **Events**: Both prompted visual/auditory stimulus cue intervals (`cue_gesture_01`–`cue_gesture_65` from `class` / `repetition`) and force-threshold-adjusted contraction intervals (`force_adjusted_gesture_01`–`force_adjusted_gesture_65` from `adjusted_class` / `adjusted_repetition`) are preserved in `*_events.tsv`.

## Multi-Part Figshare Collection Provenance

- **Primary Collection Source**: `A database of high-density surface electromyogram signals comprising 65 hand gestures performed in an isometric manner`, Figshare Collection Version `2`, DOI [`10.6084/m9.figshare.c.5090861.v2`](https://doi.org/10.6084/m9.figshare.c.5090861.v2) (https://springernature.figshare.com/collections/A_database_of_high-density_surface_electromyogram_signals_comprising_65_hand_gestures_performed_in_an_isometric_manner/5090861/2).
- **Constituent Subject Articles (`20` items, `CC0-1.0`)**: Primary `SourceDatasets[0]` cites the version 2 Figshare collection (`10.6084/m9.figshare.c.5090861.v2`), followed by all 20 exact constituent Figshare dataset article versions (`Subject_1`–`Subject_4` and `Subject_6`–`Subject_20` at `v1`; `Subject_5` at `v2`). All 20 constituent dataset articles are individually licensed under `CC0-1.0` on Figshare and DataCite (the collection wrapper metadata record `10.6084/m9.figshare.c.5090861.v2` carries `CC-BY-4.0` on DataCite).

| BIDS Subject | Figshare Article | Source MAT | Version | Versioned DOI | Article License |
| --- | --- | --- | --- | --- | --- |
| `sub-01` | `Subject_1` | `s1.mat` | `v1` | `10.6084/m9.figshare.12807968.v1` | `CC0-1.0` |
| `sub-02` | `Subject_2` | `s2.mat` | `v1` | `10.6084/m9.figshare.12807971.v1` | `CC0-1.0` |
| `sub-03` | `Subject_3` | `s3.mat` | `v1` | `10.6084/m9.figshare.12807974.v1` | `CC0-1.0` |
| `sub-04` | `Subject_4` | `s4.mat` | `v1` | `10.6084/m9.figshare.12807977.v1` | `CC0-1.0` |
| `sub-05` | `Subject_5` | `s5.mat` | `v2` | `10.6084/m9.figshare.12807986.v2` | `CC0-1.0` |
| `sub-06` | `Subject_6` | `s6.mat` | `v1` | `10.6084/m9.figshare.12807980.v1` | `CC0-1.0` |
| `sub-07` | `Subject_7` | `s7.mat` | `v1` | `10.6084/m9.figshare.12807983.v1` | `CC0-1.0` |
| `sub-08` | `Subject_8` | `s8.mat` | `v1` | `10.6084/m9.figshare.12807989.v1` | `CC0-1.0` |
| `sub-09` | `Subject_9` | `s9.mat` | `v1` | `10.6084/m9.figshare.12807992.v1` | `CC0-1.0` |
| `sub-10` | `Subject_10` | `s10.mat` | `v1` | `10.6084/m9.figshare.12808007.v1` | `CC0-1.0` |
| `sub-11` | `Subject_11` | `s11.mat` | `v1` | `10.6084/m9.figshare.12808001.v1` | `CC0-1.0` |
| `sub-12` | `Subject_12` | `s12.mat` | `v1` | `10.6084/m9.figshare.12807995.v1` | `CC0-1.0` |
| `sub-13` | `Subject_13` | `s13.mat` | `v1` | `10.6084/m9.figshare.12807998.v1` | `CC0-1.0` |
| `sub-14` | `Subject_14` | `s14.mat` | `v1` | `10.6084/m9.figshare.12808004.v1` | `CC0-1.0` |
| `sub-15` | `Subject_15` | `s15.mat` | `v1` | `10.6084/m9.figshare.12808013.v1` | `CC0-1.0` |
| `sub-16` | `Subject_16` | `s16.mat` | `v1` | `10.6084/m9.figshare.12808016.v1` | `CC0-1.0` |
| `sub-17` | `Subject_17` | `s17.mat` | `v1` | `10.6084/m9.figshare.12808019.v1` | `CC0-1.0` |
| `sub-18` | `Subject_18` | `s18.mat` | `v1` | `10.6084/m9.figshare.12808010.v1` | `CC0-1.0` |
| `sub-19` | `Subject_19` | `s19.mat` | `v1` | `10.6084/m9.figshare.12808022.v1` | `CC0-1.0` |
| `sub-20` | `Subject_20` | `s20.mat` | `v1` | `10.6084/m9.figshare.12808025.v1` | `CC0-1.0` |

## Ethics and Source Citation

- **Ethics**: "All participants provided informed consent, and the study was approved by the Regional Ethical Review Board in Lund, Sweden (Dnr 2017-297)." (`10.1038/s41597-021-00843-9`)
- **Upstream Collection Citation**: Malešević, N., Olsson, A., Sager, P., Andersson, E., Cipriani, C., Controzzi, M., Björkman, A., & Antfolk, C. (2021). *A database of high-density surface electromyogram signals comprising 65 hand gestures performed in an isometric manner* (Version 2) [Collection]. Figshare. https://doi.org/10.6084/m9.figshare.c.5090861.v2
- **Companion Data Descriptor**: Malešević, N., Olsson, A., Sager, P., Andersson, E., Cipriani, C., Controzzi, M., Björkman, A., & Antfolk, C. (2021). A database of high-density surface electromyogram signals comprising 65 hand gestures performed in an isometric manner. *Scientific Data*, 8, 63. https://doi.org/10.1038/s41597-021-00843-9

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets).

## Directory layout

```text
.
├── .bidsignore
├── .gitattributes
├── CHANGES
├── LICENSE
├── README.md
├── channels.json
├── dataset_description.json
├── events.json
├── participants.json
├── participants.tsv
├── derivatives/
│   └── neuralreport/          # README.md, dataset_description.json, report.html, summary.json
└── sub-01/ ... sub-20/        # 20 subjects (0 sessions), 1 HD-sEMG BDF recording each
    └── emg/
        ├── sub-<ID>_task-isometricgestures_channels.tsv
        ├── sub-<ID>_task-isometricgestures_emg.bdf
        ├── sub-<ID>_task-isometricgestures_emg.json
        └── sub-<ID>_task-isometricgestures_events.tsv
```
