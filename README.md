# MOV-AAD: A Large-Scale Multimodal Dataset for Auditory Attention Decoding During Moving Conversations

## Dataset summary

This NEMAR release contains the EEG portion of MOV-AAD, a multimodal auditory-attention-decoding dataset recorded by the Neural Acoustic Processing Lab at Columbia University. It contains one continuous BrainVision EEG recording for each of 50 participants (`sub-01` through `sub-50`). There are no session labels in this release. Participant age, sex, handedness, weight, and height are unavailable and are recorded as `n/a` in `participants.tsv`.

The upstream MOV-AAD experiment recorded 64-channel EEG at 1200 Hz together with synchronized physiological and behavioral modalities. This release contains the EEG recordings present in this repository; it does not add unrepresented upstream modalities.

## Recording inventory

Every recording below is a continuous BrainVision EEG recording with 64 EEG channels and a 1200 Hz sampling rate. Each recording has an accompanying `*_channels.tsv`, `*_eeg.json`, `*_eeg.vhdr`, and `*_eeg.vmrk` file, plus a subject-level `*_scans.tsv` entry. No sessions are present.

| Subject | Recording | Channels | Sampling rate (Hz) |
|---|---|---:|---:|
| sub-01 | `sub-01/eeg/sub-01_task-movaad_eeg` | 64 EEG | 1200 |
| sub-02 | `sub-02/eeg/sub-02_task-movaad_eeg` | 64 EEG | 1200 |
| sub-03 | `sub-03/eeg/sub-03_task-movaad_eeg` | 64 EEG | 1200 |
| sub-04 | `sub-04/eeg/sub-04_task-movaad_eeg` | 64 EEG | 1200 |
| sub-05 | `sub-05/eeg/sub-05_task-movaad_eeg` | 64 EEG | 1200 |
| sub-06 | `sub-06/eeg/sub-06_task-movaad_eeg` | 64 EEG | 1200 |
| sub-07 | `sub-07/eeg/sub-07_task-movaad_eeg` | 64 EEG | 1200 |
| sub-08 | `sub-08/eeg/sub-08_task-movaad_eeg` | 64 EEG | 1200 |
| sub-09 | `sub-09/eeg/sub-09_task-movaad_eeg` | 64 EEG | 1200 |
| sub-10 | `sub-10/eeg/sub-10_task-movaad_eeg` | 64 EEG | 1200 |
| sub-11 | `sub-11/eeg/sub-11_task-movaad_eeg` | 64 EEG | 1200 |
| sub-12 | `sub-12/eeg/sub-12_task-movaad_eeg` | 64 EEG | 1200 |
| sub-13 | `sub-13/eeg/sub-13_task-movaad_eeg` | 64 EEG | 1200 |
| sub-14 | `sub-14/eeg/sub-14_task-movaad_eeg` | 64 EEG | 1200 |
| sub-15 | `sub-15/eeg/sub-15_task-movaad_eeg` | 64 EEG | 1200 |
| sub-16 | `sub-16/eeg/sub-16_task-movaad_eeg` | 64 EEG | 1200 |
| sub-17 | `sub-17/eeg/sub-17_task-movaad_eeg` | 64 EEG | 1200 |
| sub-18 | `sub-18/eeg/sub-18_task-movaad_eeg` | 64 EEG | 1200 |
| sub-19 | `sub-19/eeg/sub-19_task-movaad_eeg` | 64 EEG | 1200 |
| sub-20 | `sub-20/eeg/sub-20_task-movaad_eeg` | 64 EEG | 1200 |
| sub-21 | `sub-21/eeg/sub-21_task-movaad_eeg` | 64 EEG | 1200 |
| sub-22 | `sub-22/eeg/sub-22_task-movaad_eeg` | 64 EEG | 1200 |
| sub-23 | `sub-23/eeg/sub-23_task-movaad_eeg` | 64 EEG | 1200 |
| sub-24 | `sub-24/eeg/sub-24_task-movaad_eeg` | 64 EEG | 1200 |
| sub-25 | `sub-25/eeg/sub-25_task-movaad_eeg` | 64 EEG | 1200 |
| sub-26 | `sub-26/eeg/sub-26_task-movaad_eeg` | 64 EEG | 1200 |
| sub-27 | `sub-27/eeg/sub-27_task-movaad_eeg` | 64 EEG | 1200 |
| sub-28 | `sub-28/eeg/sub-28_task-movaad_eeg` | 64 EEG | 1200 |
| sub-29 | `sub-29/eeg/sub-29_task-movaad_eeg` | 64 EEG | 1200 |
| sub-30 | `sub-30/eeg/sub-30_task-movaad_eeg` | 64 EEG | 1200 |
| sub-31 | `sub-31/eeg/sub-31_task-movaad_eeg` | 64 EEG | 1200 |
| sub-32 | `sub-32/eeg/sub-32_task-movaad_eeg` | 64 EEG | 1200 |
| sub-33 | `sub-33/eeg/sub-33_task-movaad_eeg` | 64 EEG | 1200 |
| sub-34 | `sub-34/eeg/sub-34_task-movaad_eeg` | 64 EEG | 1200 |
| sub-35 | `sub-35/eeg/sub-35_task-movaad_eeg` | 64 EEG | 1200 |
| sub-36 | `sub-36/eeg/sub-36_task-movaad_eeg` | 64 EEG | 1200 |
| sub-37 | `sub-37/eeg/sub-37_task-movaad_eeg` | 64 EEG | 1200 |
| sub-38 | `sub-38/eeg/sub-38_task-movaad_eeg` | 64 EEG | 1200 |
| sub-39 | `sub-39/eeg/sub-39_task-movaad_eeg` | 64 EEG | 1200 |
| sub-40 | `sub-40/eeg/sub-40_task-movaad_eeg` | 64 EEG | 1200 |
| sub-41 | `sub-41/eeg/sub-41_task-movaad_eeg` | 64 EEG | 1200 |
| sub-42 | `sub-42/eeg/sub-42_task-movaad_eeg` | 64 EEG | 1200 |
| sub-43 | `sub-43/eeg/sub-43_task-movaad_eeg` | 64 EEG | 1200 |
| sub-44 | `sub-44/eeg/sub-44_task-movaad_eeg` | 64 EEG | 1200 |
| sub-45 | `sub-45/eeg/sub-45_task-movaad_eeg` | 64 EEG | 1200 |
| sub-46 | `sub-46/eeg/sub-46_task-movaad_eeg` | 64 EEG | 1200 |
| sub-47 | `sub-47/eeg/sub-47_task-movaad_eeg` | 64 EEG | 1200 |
| sub-48 | `sub-48/eeg/sub-48_task-movaad_eeg` | 64 EEG | 1200 |
| sub-49 | `sub-49/eeg/sub-49_task-movaad_eeg` | 64 EEG | 1200 |
| sub-50 | `sub-50/eeg/sub-50_task-movaad_eeg` | 64 EEG | 1200 |

## Participants

The release has 50 subjects: `sub-01`, `sub-02`, `sub-03`, `sub-04`, `sub-05`, `sub-06`, `sub-07`, `sub-08`, `sub-09`, `sub-10`, `sub-11`, `sub-12`, `sub-13`, `sub-14`, `sub-15`, `sub-16`, `sub-17`, `sub-18`, `sub-19`, `sub-20`, `sub-21`, `sub-22`, `sub-23`, `sub-24`, `sub-25`, `sub-26`, `sub-27`, `sub-28`, `sub-29`, `sub-30`, `sub-31`, `sub-32`, `sub-33`, `sub-34`, `sub-35`, `sub-36`, `sub-37`, `sub-38`, `sub-39`, `sub-40`, `sub-41`, `sub-42`, `sub-43`, `sub-44`, `sub-45`, `sub-46`, `sub-47`, `sub-48`, `sub-49`, and `sub-50`.

## Ethics and provenance

The upstream Interspeech 2026 paper states: “The study protocol was approved by the Institutional Review Board of the authors’ university.” The authors’ listed university affiliation is Columbia University. The paper also states that written informed consent was obtained before participation. No IRB protocol identifier is given in the upstream paper or dataset README, so none is asserted here.

The upstream dataset is `naplabdataset/mov_aad` on Hugging Face at revision `4d334ac8268cf38d5e2e8156070afbd32c7476fd`. The upstream authors are Xiaomin He, Vishal Choudhari, Tristan J. Spratt, Aarya Raghavan, Richard T. Lee, and Nima Mesgarani. The upstream license and this release license are CC-BY-4.0.

## References

- He, X., Choudhari, V., Spratt, T. J., Raghavan, A., Lee, R. T., & Mesgarani, N. (2026). *MOV-AAD: A Large-Scale Multimodal Dataset for Auditory Attention Decoding During Moving Conversations*. Interspeech 2026, 3237–3246. https://doi.org/10.21437/Interspeech.2026-3556
- Upstream dataset: https://huggingface.co/datasets/naplabdataset/mov_aad
- Upstream code and documentation: https://github.com/naplab/MOV-AAD
- Appelhoff, S., et al. (2019). MNE-BIDS. https://doi.org/10.21105/joss.01896
- Pernet, C. R., et al. (2019). EEG-BIDS. https://doi.org/10.1038/s41597-019-0104-8

## Directory layout

This layout lists the dataset files and directories present in this release. Each subject directory shown below has the same exact contents.

```text
.
├── .bidsignore
├── .gitignore
├── .nemar/
│   └── metadata.json
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── participants.json
├── participants.tsv
├── sub-01/
├── sub-02/
├── sub-03/
├── sub-04/
├── sub-05/
├── sub-06/
├── sub-07/
├── sub-08/
├── sub-09/
├── sub-10/
├── sub-11/
├── sub-12/
├── sub-13/
├── sub-14/
├── sub-15/
├── sub-16/
├── sub-17/
├── sub-18/
├── sub-19/
├── sub-20/
├── sub-21/
├── sub-22/
├── sub-23/
├── sub-24/
├── sub-25/
├── sub-26/
├── sub-27/
├── sub-28/
├── sub-29/
├── sub-30/
├── sub-31/
├── sub-32/
├── sub-33/
├── sub-34/
├── sub-35/
├── sub-36/
├── sub-37/
├── sub-38/
├── sub-39/
├── sub-40/
├── sub-41/
├── sub-42/
├── sub-43/
├── sub-44/
├── sub-45/
├── sub-46/
├── sub-47/
├── sub-48/
├── sub-49/
└── sub-50/
```

Each subject directory contains its matching `sub-NN_scans.tsv` and `eeg/` directory. Each `eeg/` directory contains the matching `sub-NN_task-movaad_channels.tsv`, `sub-NN_task-movaad_eeg.eeg`, `sub-NN_task-movaad_eeg.json`, `sub-NN_task-movaad_eeg.vhdr`, and `sub-NN_task-movaad_eeg.vmrk` files for that subject.

There are no processing scripts or sourcedata directories and no additional sessions in this release.
