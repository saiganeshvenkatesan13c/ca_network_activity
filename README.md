# Synchronous Network Activity Analysis for Calcium Imaging

An extension of the [LUMIN](https://doi.org/10.1038/s41598-026-40269-0) pipeline with two modules for detecting and quantifying synchronous network activity in calcium imaging recordings from human pluripotent stem cell (hPSC)-derived neuronal cultures.

---

## Overview

Single-cell calcium imaging captures rich information about individual neurons, but neuronal function is fundamentally a network-level phenomenon. This project adds two complementary analysis modules to LUMIN:

- **Module 1 — Network Event Detection**: Identifies synchronous population-wide firing events by computing the fraction of co-active neurons over time and detecting peaks above a 25% co-activation threshold.
- **Module 2 — Phase Synchronization**: Quantifies pairwise temporal coordination between neurons using the Phase-Locking Value (PLV), reconstructed from detected calcium transient spike times.

Together, these modules reveal aspects of network dynamics that neither measure can capture alone — for example, a condition can show frequent network bursts while simultaneously exhibiting low phase synchrony between individual neurons.

---

## Modules

### Module 1: Network Event Detection

Constructs a binary activity matrix `B` (neurons × time) from detected calcium event boundaries, then computes the **active fraction** at each time frame:

$$AF(t) = \frac{1}{N} \sum_{i=1}^{N} B_{i,t}$$

Synchronous network events are identified as peaks in `AF(t)` using `scipy.signal.find_peaks` with a minimum height threshold of 0.25 (i.e., ≥25% of neurons simultaneously active).

**Summary metrics computed per recording:**
- Total number of network events
- Network event frequency (events/min)
- Mean and maximum active fraction

**Outputs:** Calcium fluorescence heatmaps, raster plots, active fraction traces with detected event markers.

---

### Module 2: Phase-Based Synchronization

For each neuron, a continuous phase signal is reconstructed by linearly interpolating between consecutive spike times from `t₀` to `t₁`:

$$\phi(t) = 2\pi \cdot \frac{t - t_0}{t_1 - t_0}$$

Pairwise synchronization is then quantified using the **Phase-Locking Value (PLV)**:

$$PLV_{xy} = \left| \frac{1}{M} \sum_{t=1}^{M} e^{i(\phi_x(t) - \phi_y(t))} \right|$$

A **global synchronization index (SI)** is computed as the mean of all unique pairwise PLV values.

**Outputs:** Pairwise synchronization matrices (heatmaps), per-condition boxplots of SI.

> Neurons with fewer than 3 detected events are excluded from synchronization analysis, as a minimum of 3 spikes is required for reliable phase estimation.

---

## Input Data Format

This pipeline expects the post-LUMIN dataframe as input. Each row represents a single neuron at a single time point. The following columns are required:

| Column | Description |
|---|---|
| `dff_smoothed` | Smoothed ΔF/F fluorescence trace |
| `peak_location` | Detected peak centres (frame indices) |
| `left_ips` | Left boundary of each detected peak |
| `right_ips` | Right boundary of each detected peak |
| `image_id` | Recording identifier |
| `stimulation` | Pharmacological condition (e.g. Control, NMDA, GABA) |

Analysis is performed independently for each `image_id`.

---

## Installation

```bash
git clone https://github.com/saiganeshvenkatesan13c/ca_segmentation_project.git
cd ca_segmentation_project
pip install -r requirements.txt
```

**Key dependencies:**

```
numpy
pandas
scipy
matplotlib
```

---

## Usage

```python
from network_events import detect_network_events
from phase_sync import compute_synchronization

# Load your post-LUMIN dataframe
import pandas as pd
df = pd.read_csv("your_lumin_output.csv")

# Module 1: Detect network events
results = detect_network_events(df, threshold=0.25)

# Module 2: Compute pairwise phase synchronization
sync_results = compute_synchronization(df, min_events=3)
```
---

## Key Parameters

| Parameter | Default | Description |
|---|---|---|
| `threshold` | `0.25` | Minimum fraction of co-active neurons to count as a network event. Consistent with literature values of 20–30%. |
| `min_events` | `3` | Minimum number of detected spikes per neuron to include in PLV analysis. |

---

## Acknowledgements

This project extends the [LUMIN pipeline](https://doi.org/10.1038/s41598-026-40269-0) (Hänninen et al., 2026). The phase synchronization approach in Module 2 was inspired by the [FluoroSNNAP](https://doi.org/10.1016/j.jneumeth.2015.01.020) MATLAB package (Patel et al., 2015).

Developed as part of Bioinformatics Project 2 (BINF2, 7.5 ECTS), University of Copenhagen, June 2026.

**Supervisor:** Agnete Kirkeby | **Co-supervisor:** Erno Hänninen | **Internal supervisor:** Thomas Hamelryck

---
