[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002125-blue)](https://doi.org/10.82901/nemar.nm002125)

# MOV-AAD: Multimodal Auditory Attention Dataset: EEG-only subset from the moving multi-conversation listening task

This derivative dataset contains EEG from the MOV-AAD multi-conversation task in BrainVision format. The source provides the unprocessed EEG already cut into trials, and this release joins those trials into one recording per participant. Each of the 50 participants has one file series with 64 EEG channels at 1200 Hz. The 50 recordings contain 34.97 hours of EEG in total.

## Source

The [official MOV-AAD dataset](https://huggingface.co/datasets/naplabdataset/mov-aad) is available under CC BY 4.0. The source revision is [4d334ac8268cf38d5e2e8156070afbd32c7476fd](https://huggingface.co/datasets/naplabdataset/mov-aad/tree/4d334ac8268cf38d5e2e8156070afbd32c7476fd). The same license applies to this EEG export. See LICENSE for the terms.

The [dataset card at this revision](https://huggingface.co/datasets/naplabdataset/mov-aad/blob/4d334ac8268cf38d5e2e8156070afbd32c7476fd/README.md) lists the license as `cc-by-4.0`. Its access section describes the upload as ongoing, but the public [multi-conversation folder](https://huggingface.co/datasets/naplabdataset/mov-aad/tree/4d334ac8268cf38d5e2e8156070afbd32c7476fd/MC/MC_recordings) contains the 50 MATLAB files used here. The EEG in this export comes from the public Hugging Face release. The authors require approval for access to their separate Google Drive archive.

The source card credits Xiaomin He, Vishal Choudhari, Tristan J. Spratt, Aarya Raghavan, Richard T. Lee and Nima Mesgarani. When reusing these recordings, cite the dataset revision above and the [Interspeech paper](https://doi.org/10.21437/Interspeech.2026-3556). The DOI identifies the paper, which describes the study and acquisition in sections 2.1–2.4.

## Task and scope

The label `task-movaad` denotes the multi-conversation condition (MC). Participants followed the conversation that started first and pressed a button when they heard a repeated word in that conversation. A competing conversation began three seconds after the target conversation. Both streams moved in space against background noise (He et al., section 2.3). The export covers all 50 MATLAB recordings in `MC/MC_recordings`. The readme in that folder describes 28 trials per participant. In the pinned release, however, the `data/eeg_raw` array in each file contains 56 trial entries, consistent with the dataset card and the paper.

The 50 recordings contain 2,800 trials lasting 40 to 50 seconds each. Each BrainVision recording combines 56 trials into one 2,518-second stream (3,021,600 samples per channel). Each `events.tsv` file gives the onset and duration of the 56 trials in that stream, taken from the lengths of the source `data.eeg_raw` arrays. These events mark whole trials. They do not identify individual word repetitions or button presses. The BrainVision marker files themselves contain no trial boundaries. Trials were joined end to end, so the signal can jump at each boundary, and the sidecars set `RecordingType` to `discontinuous`. The source stores a 3-second baseline for each trial in a separate `baseline_3s_data` field, which this release does not include.

To extract a trial, start at the zero-based `sample` in the events table and read `duration × 1200` samples per channel. The `onset` column measures seconds from the start of the joined recording. It excludes pauses between trials, so it cannot be used to recover elapsed session time.

The source also provides a separate `eeg_processed` field with filtering, detrending and channel interpolation. This release excludes that field, other physiological signals, gaze, audio, trajectories, behavioral responses, source scripts and the repeated-sentence, localization and single-conversation tasks. The participant table contains numeric BIDS labels with demographic fields marked `n/a`.

## File layout

Start with `participants.tsv` and its column definitions in `participants.json`. Each participant directory contains a scans table and an `eeg/` directory. Open the BrainVision header (`.vhdr`) to load its signal file (`.eeg`) and marker file (`.vmrk`). The EEG JSON sidecar describes acquisition, and the channels table lists the 64 channels in recording order. For trial boundaries, read the participant’s events table together with `task-movaad_events.json` at the dataset root. The quality control report is in `derivatives/neuralreport/report.html`.

## Acquisition

The investigators used a g.tec g.HIamp amplifier at 1200 Hz with a 60 Hz hardware notch filter. The export preserves the sampling rate. The acquisition reference is undocumented in the source materials reviewed and is marked `n/a`. Channel names are numbered in the export. The BrainVision header specifies a resolution of 0.1 µV per stored unit.

## Ethics

He et al., section 2.1, report the following.

> The study protocol was approved by the Institutional Review Board of the authors’ university.

> Written informed consent was obtained prior to participation, and all participants were compensated.
