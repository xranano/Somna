# Somna

**Can a sleep-stage classifier tell when it is likely to be wrong?**

Somna is a planned study of uncertainty in sleep staging from a single EEG channel. It asks whether a model makes more mistakes near sleep-stage transitions than during stable sleep, and whether its confidence reflects that difference in people it has never seen.

**Status** · Study design complete. The first milestone is a two-participant pilot. No models have been trained or results reported yet.

## Roadmap

| Target | Milestone | Evidence of completion |
| --- | --- | --- |
| 20 Dec 2026 | Pilot | One night each from two participants, with an annotated EEG figure showing a stable interval and a transition |
| 10 Jan 2027 | Data preparation | Reproducible preprocessing, a participant-level split manifest, and counts by stage and exclusion reason |
| 17 Jan 2027 | Baseline | Spectral features and logistic regression, with validation macro-F1, a confusion matrix, and a calibration plot |
| 24 Jan 2027 | Analysis and release | Held-out results, transition analysis, a one-page research report, and instructions to reproduce the figures |

If the baseline is reproducible by 17 January, compare it with a small one-dimensional convolutional network using the same participants and evaluation protocol. Prioritize the baseline and report if time is limited.

## First week

- [ ] **15–16 Dec** · Record the dataset version, citation, and terms. Pair each pilot recording with its expert annotations. Keep both pilot participants in the development set.
- [ ] **17–18 Dec** · Check the EEG channel, sampling rate, start times, and label alignment. Verify that no window crosses a gap.
- [ ] **19–20 Dec** · Plot expert labels alongside the EEG. Inspect a stable stretch and a stage change, then document how to regenerate the figure.

## Study design

### Data and labels

Use the Sleep Cassette subset of [Sleep-EDF Expanded v1.0.0](https://physionet.org/content/sleep-edfx/1.0.0/). Pair each PSG file with its matching hypnogram and extract the Fpz-Cz EEG channel in 30-second windows.

| Expert label | Analysis class |
| --- | --- |
| W | Wake |
| 1 | N1 |
| 2 | N2 |
| 3 or 4 | Deep sleep (N3) |
| R | REM |

These are simplified groupings of the original scoring labels. Exclude movement and unscored intervals while preserving gaps. Define and record a consistent policy for long waking periods before fitting models.

### Separate people before training

1. Assign participants to training, validation, and test sets. Keep all nights from the same person together. Save the seed and verify that the sets share no participant IDs.
2. Extract spectral band powers for each window. Fit scaling and the classifier using training data only.
3. Use validation participants for model selection and any confidence calibration. Freeze the analysis before evaluating the test set.

### Compare transitions with stable sleep

Classify each window from EEG alone. Use neighboring expert labels only for the subsequent error analysis.

- **Transition** · At least one of the two adjacent windows has a different stage from the current window.
- **Stable** · Both adjacent windows match the current stage.
- **Excluded from this comparison** · Either neighbor is missing, unscored, or separated by a recording gap.

For example, the middle window of N2 → N2 → REM is a transition window. The middle window of N2 → N2 → N2 is stable.

## Evaluation

| Question | Measure |
| --- | --- |
| Which stages are hardest to distinguish? | Macro-F1, per-stage recall, and a confusion matrix |
| How much does error change near a transition? | Transition error rate minus stable error rate, in percentage points, within each participant and stage |
| Does confidence reflect accuracy? | Reliability plots comparing predicted confidence with observed accuracy for each group |

Use the largest predicted class probability as confidence. For a given stage, include only participants who have both stable and transition windows in that stage. Report contributing participant counts, weight participants equally, and estimate uncertainty by resampling participants.

The main figure will align expert stages, predicted stages, and confidence over one prespecified test night. A second figure will show whether the same pattern holds across participants. Report the findings even if the difference is small or absent.

## Reproducibility and scope

Planned tools include Python, MNE-Python, NumPy, SciPy, scikit-learn, and Matplotlib. The release will include pinned dependencies, data retrieval instructions, preprocessing checks, and commands to regenerate results. Keep raw recordings outside version control.

This is an exploratory research project. Agreement with one dataset’s expert annotations cannot establish clinical validity or generalization to other populations.

## Data credit

- Bob Kemp. [Sleep-EDF Database Expanded, version 1.0.0](https://doi.org/10.13026/C2X676). PhysioNet.
- Kemp B, Zwinderman AH, Tuk B, Kamphuisen HAC, and Oberyé JJL. [Analysis of a sleep-dependent neuronal feedback loop: the slow-wave microcontinuity of the EEG](https://ieeexplore.ieee.org/document/867928/). IEEE Transactions on Biomedical Engineering, 47(9), 1185–1194 (2000).
- Pollard T et al. [PhysioNet as a global platform for biomedical research](https://doi.org/10.1038/s44360-026-00096-z). Nature Health (2026).
