[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001446-blue)](https://doi.org/10.82901/nemar.nm001446)

# Data from: Performance of intracortical microelectrode arrays in people with implanted brain-computer interfaces over a 20-year period

## Source & License

- **Dryad Upstream**: `10.5061/dryad.x0k6djj1h` (Version `6`, https://datadryad.org/dataset/doi:10.5061/dryad.x0k6djj1h) — **License: `CC0-1.0`**
- **Companion Publication**: Hahn et al. (2026), *Nature Medicine*, `doi:10.1038/s41591-026-04530-3` (preprint `doi:10.1101/2025.07.02.25330310`)
- **DatasetType**: `derivative` (100 Hz / 10-ms binned spike-band power and -4.5 RMS threshold crossings)

## Cohort & Ethics Approval

Includes all **14** BrainGate clinical trial participants (`sub-S1`, `sub-S2`, `sub-S3`, `sub-A1`, `sub-T1`, `sub-T2`, `sub-T3`, `sub-T5`, `sub-T6`, `sub-T7`, `sub-T8`, `sub-T9`, `sub-T10`, `sub-T11`), spanning `729` continuous `decoding` sessions (9 participants, `340.63` h) and `2289` per-array `yield` monitoring segments (14 participants, `143.23` h; **`483.85` unique recording hours**, `920.22` total exported feature-stream hours across `acq-sbp` + `acq-tx45` + `yield`).

Permission was also granted by the Stanford University Institutional Review Board (IRB; protocol #20804), the Mass General Brigham IRB (protocol #2009P000505), Case Western Reserve University IRB, and the Providence VA Healthcare IRB. All research was performed in accordance with relevant guidelines and regulations.

## Conversion Notes & File Layout

- Every `decoding` session is exported as continuous 100 Hz BrainVision `ieeg` in `acq-sbp` (`float32` calibrated spike-band power in `uV^2`) and `acq-tx45` (`INT_16` threshold crossings at `-4.5 RMS`), paired with `acq-kin` BrainVision `MISC` kinematics (`cursor_x`, `cursor_y`, `target_x`, `target_y`), `*_events.tsv` (block and trial boundaries), and `*_electrodes.tsv` (`x`, `y`, array `group`, and `kOhm` `impedance` when reported).
- Every `yield` session is exported per array under `task-yield_acq-yield<array>` (`INT_16` `-4.5 RMS` threshold crossings at 100 Hz), and session-level firing-rate/waveform summary metrics are compiled in `derivatives/braingate_yield/yield_sessions.tsv`.
- Redundant secondary threshold levels (`tx_3`, `tx_3_5`, `tx_4`, `tx_5`, `tx_5_5`) and raw waveform templates (`mean_waveforms`) from the same recordings were omitted to avoid multi-hundred-GB duplication while retaining all primary `sbp` + `-4.5 RMS` signals.
- Clinical trial privacy: `age` and `sex` are set to `n/a` in `participants.tsv`, and `acq_time` is set to `n/a` in `*_scans.tsv`.
