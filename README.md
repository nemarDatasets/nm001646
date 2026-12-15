[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001646-blue)](https://doi.org/10.82901/nemar.nm001646)

This conversion contains the deposited EEG and EOG recordings from all five participants in the lower-limb exoskeleton motor-imagery study, with task, corridor-boundary and control-command events.

# Brain-machine interface based on deep learning to control asynchronously a lower-limb robotic exoskeleton: a case-of-study

Pinned source: https://doi.org/10.6084/m9.figshare.24083994.v1 (version 1). License: CC-BY-4.0.

Scope and files
The three source ZIP files contain 329 MATLAB files: 328 recording files and electrodes_EEG.mat. All 328 recording files are converted, totaling 7.097916667 hours measured from 500 Hz source arrays. The electrode-name file supplies the 32 channel labels in their original order. The source archives Closed_loop.zip, Opened_loop.zip and Electrodes_info.zip, the native MATLAB containers and macOS metadata file __MACOSX/._Closed_loop are omitted. No recording present in the source is omitted. The registry documents two corrupted/not-saved trials: A01 and A04, session 1, open-loop trial 14; these are absent upstream and were not reconstructed. There are five actual participant IDs, not the candidate table estimate of 400. The five participants match the paper.

Channels and units
Each source array contains 32 channels: the first 28 are EEG and the final four are EOG (HR, HL, VU, VD). This matches electrodes_EEG.mat, regardless of the paper analysis using 27 EEG channels. Both acquisition and deposited sampling rates are 500 Hz. The source MATLAB files store integer samples but supply no physical-unit calibration. BrainVision values therefore preserve the integer numbers exactly in float32 and both header and channels tables declare n/a units; they must not be interpreted as microvolts without calibration from the source authors. No filtering, resampling, rereferencing or artifact correction was performed during this conversion. The deposited 32-channel 500 Hz files precede the paper analyses described at 200 Hz; no processed model inputs are included.

Labels and events
openloop is source openloop, calibration with predefined exoskeleton timing. closeloop is source closeloop, asynchronous participant-driven control. Session and run numbers preserve the source filename numbering. acq-motion and acq-static preserve source movement conditions. The source participant prefix A is retained. For openloop, task_EEG transitions yield unconstrained, idlecue, idle, motorimagerycue and motorimagery intervals (codes 400–404). For closeloop, event_EEG yields unmarked/redline/yellowline intervals (codes 0/1/2), while each commands entry is placed at its documented 0.5-second cadence with stop/walking codes 0/1. Event durations describe source-vector intervals, not inferred behavior.

Privacy
Only numeric recordings, documented electrode labels and task vectors are retained. No participant descriptive tables, absolute acquisition dates or native MATLAB metadata are included.

Ethics
All the procedures were approved by the Institutional Review Board of the University of Houston, TX (USA), with study ID: STUDY00003848.
Source: https://doi.org/10.1186/s12984-024-01342-9.
