# WHACK — data artifacts (curated subset)

Reproducibility artifacts from the WHACK radar-signal-processing pipeline
(WHACK01 preprocessing → WHACK02 radar simulation → WHACK03 discrimination).

## What IS here (~53 MB)

| Path | Contents |
|---|---|
| `active/radar/scenario.json`, `active/sidequest/radar/scenario.json` | radar scenario configs (geometry, radar equation, clutter patches, CFAR floor) |
| `*/active/radar/scenario.json` under `main_cfar13/`, `sq_cfar08/`, `sq_cfar13/`, `sq_cfar00/` | per-CFAR-floor scenario variants (13 dB / 8 dB / 0 dB) |
| `*/active/discrimination/eval/evaluation_report.json` | per-method discrimination scorecards (P/R/F1, gated F1, ROC-AUC, clut/ac AUC, clutter survival) |
| `*/stage0*/measurements_summary.csv`, `max_range_report.json` | per-stage detection statistics and max-range analysis |
| `*/beam_crossings/*_summary.csv`, `geometry_fingerprint.json` | beam-crossing geometry summaries |
| `active/segments/`, `active/trajectories_10s/` summaries | WHACK01 trajectory preprocessing summaries |
| `plot/**` | all figures (69 files): PPI/B-scope/RTI scopes, scorecards, CFAR sweeps, frame/domain-match figures |

## What is NOT here (and why)

The bulk data — **~89 GB** — is deliberately excluded:

- `radar_detections_*.csv` / `radar_truth_*.csv` (stage 06–09), ~0.5–1.5 GB each
- `discrimination/tracks/track_points_*.csv`, up to ~1.5 GB each
- `trajectories_10s/states_*.csv`, up to ~1.5 GB each

Reasons: GitHub hard-rejects files > 100 MB (178 of these exceed it), and the data is
**fully derived and regenerable** — rerun WHACK01 → WHACK02 → WHACK03 to reproduce it
byte-for-byte from the seeded scenarios in this repo. This mirrors the pipeline repos'
original convention, where `data/` was gitignored.

## Regenerating the full dataset

```bash
# 1. preprocessing (ADS-B -> clean GA trajectories)
python WHACK01-Preprocessing/scripts/01_preprocessing.py   # ... through 04
# 2. radar simulation (trajectories -> detections)
python WHACK02-Radar/scripts/05_radar_scenario.py          # ... through 09
# 3. discrimination (detections -> tracks -> scores -> evaluation)
python WHACK03-Evaluation/scripts/10_tracking.py           # ... through 19
```

The scenario JSONs here fix the seeds and geometry, so the regenerated data matches
the reports and figures in this repo.

## Note

This is a **snapshot** of the artifacts, copied out of the working `data/` tree. It is not
a live mirror — re-copy the same file patterns after a pipeline rerun to refresh it.
