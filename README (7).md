# UAV Fault Detection and Sensor-Drift Robustness on Real Flight Data (ALFA)

**Author:** Praharsh Srivastava, B.Tech CSE (Cyber Security & Digital Forensics), VIT Bhopal
**Status:** student prototype, prepared ahead of an internship at NewSpace Research and Technologies (from April 2027)

## What this is
A fault-detection pipeline built on **real fixed-wing UAV flights** (no synthetic data), plus a test of how the detectors react to simulated sensor tampering. The aim is a first step towards UAV telemetry security (anomaly detection for faults and spoofing-style manipulation).

## Dataset
ALFA: AirLab Failure and Anomaly Dataset (Carnegie Mellon University AirLab), real autonomous fixed-wing flights with injected control-surface and engine faults.
Source: https://theairlab.org/alfa-dataset/ | DOI 10.1184/R1/12707963 | arXiv:1907.06268
Only `processed.zip` is used. The dataset is **not included** in this repository; download it from the source.

## Method
1. Topic CSVs are resampled to 10 Hz and joined per flight.
2. Sliding windows (2 s, 1 s step); features per sensor: mean, std, min, max, mean absolute change (2,020 features).
3. Labels come from the dataset's `failure_status` timing files (window is faulty if a fault was active inside it). Faulty flights without timing files are excluded, not guessed.
4. **Flight-wise cross-validation** (GroupKFold by flight, 5 folds): windows of one flight never appear in both train and test.
5. Models: Isolation Forest (unsupervised, trained on normal windows only) and Random Forest (supervised baseline).
6. Robustness test: a simulated slow drift is added to navigation/inertial features of normal held-out windows; I measure the share of windows flagged.

## Results (from my run; 46 flights, 4,647 windows, 778 faulty = 16.7%)
| Model | Precision | Recall | F1 | AUC |
|---|---|---|---|---|
| Random Forest | 0.951 | 0.602 | 0.717 | 0.976 |
| Isolation Forest | 0.259 | 0.123 | 0.161 | 0.655 |

Simulated drift (share of *normal* windows flagged):

| Drift (std units) | 0 | 0.5 | 1 | 2 | 3 | 5 |
|---|---|---|---|---|---|---|
| Isolation Forest | 0.053 | 0.075 | 0.150 | 0.836 | 1.000 | 1.000 |
| Random Forest | 0.011 | 0.000 | 0.001 | 0.000 | 0.000 | 0.000 |

Fold-to-fold spread, the train-vs-test gap and recall per fault type are written by the notebook to `results/RESULTS_SUMMARY.md`.

## What the results mean
- Random Forest is precise (alarms are mostly real) but misses about 40% of faulty windows.
- Isolation Forest is not useful for these faults.
- **The supervised Random Forest did not detect the simulated drift.** It learned control-surface and engine faults, not sensor manipulation. Isolation Forest reacts to large drift (from about 2 std) but also raises about 5% false alarms on clean data.

## Limitations (please read)
- Small dataset (46 flights); high variance between folds is likely.
- One airframe type and one test site; results may not transfer to other UAVs.
- A number of `mavlink-from` topic files were skipped because their CSV columns were inconsistent (count printed by the notebook).
- The drift test is a **simulation applied to real telemetry**, not a real spoofing capture.
- Thresholds are not tuned for operational false-alarm cost. This is not a certified or deployable detector.

## Next steps
- Evaluate on real GPS spoofing/jamming logs (e.g. the live portion of the UAV Attack Dataset).
- Train with drift augmentation and compare against sequence models (1D-CNN / LSTM autoencoder).
- Report per-fault-type recall and tune thresholds for false-alarm cost.

## How to run
1. Download ALFA (`processed.zip`) from the source above.
2. Set `DATA_DIR` in the second code cell of `UAV_ALFA_v5.ipynb`.
3. Run all cells (Python 3.10+, pandas, numpy, scikit-learn, matplotlib). Outputs go to `results/`.
