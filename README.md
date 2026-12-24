# EEG Spectral Analysis: Eyes-Open vs. Eyes-Closed

## Project Overview

This project investigates EEG spectral characteristics under eyes-open and eyes-closed conditions using Python and MNE-Python.

The analysis focuses on alpha (8–13 Hz) and theta (4–8 Hz) power across 64 EEG channels.

## Research Objective

To compare alpha and theta power between eyes-open and eyes-closed conditions and explore their topographical distribution across the scalp.

## Dataset

- Source: EEG Motor Movement/Imagery Dataset (EEGBCI), PhysioNet
- Participant: Subject 1
- Recordings: S001R01 and S001R02
- EEG channels: 64
- Sampling frequency: 160 Hz

## Preprocessing

- Loaded EDF recordings using MNE-Python.
- Applied a 1–30 Hz band-pass filter.
- Standardized channel names.
- Applied a standard electrode montage for topographical visualization.

## Spectral Analysis

Power Spectral Density (PSD) was estimated using Welch's method.

- Alpha band: 8–13 Hz
- Theta band: 4–8 Hz
- Band power was calculated using numerical integration with NumPy's trapezoidal integration method.

## Results

### Alpha Power

Alpha power was higher in the eyes-closed condition across all 64 channels.

The largest difference was observed at PO8.

The topographical distribution showed a more prominent increase over posterior scalp regions, consistent with the expected alpha attenuation associated with eye opening.

### Theta Power

Theta power showed a heterogeneous pattern across channels.

The mean difference (eyes-closed minus eyes-open) was approximately -3.12 × 10⁻¹¹.

Higher theta power in the eyes-closed condition was observed in 22 of 64 channels (34.375%).

The topographical map showed negative differences over frontal regions and positive differences over occipital regions, particularly over the right posterior scalp.

## Visualizations

- Alpha power difference topomap
- Theta power difference topomap

## Limitations

This exploratory analysis was based on one participant and short EEG recordings.

Standard electrode positions were used instead of individually digitized electrode coordinates.

The findings should not be generalized to clinical populations or interpreted as evidence of insomnia-related hyperarousal.

## Tools and Libraries

- Python
- MNE-Python
- NumPy
- Pandas
- Matplotlib
- Google Colab
