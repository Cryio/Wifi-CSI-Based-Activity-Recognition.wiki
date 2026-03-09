# Data Processing Pipeline

This page describes how raw CSI and audio data is transformed into model-ready inputs.

---

## Pipeline Overview

```
Raw Files                     Script                     Output
─────────────────────────────────────────────────────────────────────
csi/csi_data_*.csv      →   csi_to_matrix.py      →   csi_amplitude/
                                                        csi_phase/
                                                        csi_combined/

audio/audio_*.wav       →   wav_to_matrix.py      →   audio_matrix/

csi_amplitude/          →   high_filter.py        →   csi/filtered/
csi_phase/

csi/filtered/           →   select_top_subcarriers.py  → csi/top_csi_filtered/

csi_amplitude/          →   csi_plot.py           →   csi_plot/
csi_phase/

audio/                  →   audio_plot.py         →   audio_plot/

csi_amplitude/          →   cross-correlation.py  →   cross_correlation_amplitude/
audio_matrix/                                          cross_correlation_phase/

csi/top_csi_filtered/   →   model.py / train_gan.py    (model training)
audio_matrix/
```

All scripts skip already-processed files, so you can re-run them incrementally after adding new captures.

---

## Step 1 — CSI Matrix Extraction (`csi_to_matrix.py`)

**Input:** `data_capture/csi/csi_data_*.csv`
**Output:** `data_capture/csi_amplitude/`, `csi_phase/`, `csi_combined/`

The `CSI_Data` column (column 24) in each raw CSV contains a bracket-delimited string of interleaved real/imaginary pairs:

```
[real1 imag1 real2 imag2 real3 imag3 ...]
```

For each packet, this script extracts:

$$\text{amplitude}_i = \sqrt{\text{real}_i^2 + \text{imag}_i^2}$$

$$\text{phase}_i = \arctan2(\text{imag}_i, \text{real}_i)$$

Output matrices are shaped `[num_packets × num_subcarriers]` and saved as CSV.

**Run standalone:**

```bash
python3 data_capture/csi_to_matrix.py
```

---

## Step 2 — Audio Matrix Conversion (`wav_to_matrix.py`)

**Input:** `data_capture/audio/audio_*.wav`
**Output:** `data_capture/audio_matrix/`

Loads each WAV file with `librosa`, then resamples it to match the CSI sampling rate using one of several methods. When run interactively, it prompts with a 5-second timeout, defaulting to **polynomial (cubic) interpolation**.

Available resampling methods:

| Key | Method |
|-----|--------|
| 1 | Nearest neighbour |
| 2 | Linear |
| 3 | Polynomial (cubic) — **default** |
| 4 | Sinc |
| 5 | FFT |
| 6 | B-spline |
| 7 | Polyphase |

**Run standalone:**

```bash
python3 data_capture/wav_to_matrix.py
```

---

## Step 3 — Active Subcarrier Filtering (`high_filter.py`)

**Input:** `data_capture/csi/csi_data_*.csv`
**Output:** `data_capture/csi/filtered/`

Not all 52+ subcarriers in a WiFi frame carry useful activity information. Static objects and background reflections produce constant, low-variance signals. This step identifies **active subcarriers** — those responding to human movement.

### Algorithm

The `CSIFilter` class applies a three-stage filter per subcarrier:

**Stage 1 — Variance threshold**
Discard subcarriers with variance < 1.0.

**Stage 2 — Sliding window significant change detection**

A window of 5 samples slides across the subcarrier signal. Within each window, a "significant change" is counted if consecutive samples differ by more than 1.2 standard deviations. Subcarriers where more than **2%** of windows have significant changes are marked active.

**Stage 3 — Relative deviation threshold**
A subcarrier must also have:
- Relative std > 10% of the maximum across all subcarriers
- Range > 15% of the maximum range

### Parameters

| Parameter | Default | Effect |
|-----------|---------|--------|
| `variance_threshold` | 1.0 | Higher = stricter activity requirement |
| `change_threshold` | 0.02 | Fraction of windows that must show change |
| `window_size` | 5 | Sliding window size |
| `std_threshold` | 1.2 | Change sensitivity within windows |

---

## Step 4 — Top-8 Subcarrier Selection (`select_top_subcarriers.py`)

**Input:** `data_capture/csi/filtered/`
**Output:** `data_capture/csi/top_csi_filtered/`

From the filtered active subcarriers, this step selects the **8 most informative** ones for model input.

### Activity Scoring

Each subcarrier is scored using a weighted combination of three normalized statistics:

$$\text{score} = 0.4 \cdot \hat{\sigma}^2 + 0.3 \cdot \hat{R} + 0.3 \cdot \hat{\sigma}$$

Where:
- $\hat{\sigma}^2$ = normalized variance
- $\hat{R}$ = normalized range (max − min)
- $\hat{\sigma}$ = normalized standard deviation

All values are normalized to [0, 1] across all active subcarriers before scoring. The top 8 by score are selected.

Each session produces:
- `top8_<filename>.csv` — the 8 selected subcarrier columns + timestamps
- `top8_metadata_<filename>.txt` — which subcarriers were selected and their scores

> **Minimum requirement:** At least 20 samples in the session. Files with fewer samples are skipped.

---

## Step 5 — Visualization

### CSI Visualization (`csi_plot.py`)

**Input:** `data_capture/csi_amplitude/`, `data_capture/csi_phase/`
**Output:** `data_capture/csi_plot/`

Generates per-session PNG files:

1. **Amplitude time-series** — all subcarriers plotted over time
2. **Phase time-series** — phase per subcarrier over time
3. **Combined heatmap** — amplitude (inferno colormap) + phase (Reds colormap) side by side

The sampling rate is automatically computed from the packet timestamps.

**Example outputs:**

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/csi_plot/csi_data_2024-09-25_22-01-04.590_amp_all_subcarriers.png" width="80%" alt="CSI amplitude — all subcarriers over time">
  <br><em>Amplitude time-series: all subcarriers over a 10-second session</em>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/csi_plot/csi_data_2024-09-25_16-27-42.805_heatmap.png" width="80%" alt="CSI combined amplitude+phase heatmap">
  <br><em>Combined heatmap: amplitude (left) and phase (right) across all subcarriers</em>
</div>

→ See [Amplitude-Phase Heatmap](Amplitude-Phase-Heatmap) for full details.

### Filtered CSI Visualization (`filtered_csi_plot.py`)

**Input:** `data_capture/csi/filtered/`
**Output:** `data_capture/csi/filtered_plots/`

Uses Seaborn to generate:
- Overlay time-series of active subcarriers only
- Seaborn heatmap (viridis) with metadata annotations

### Top-8 Subcarrier Visualization (`plot_top_subcarriers.py`)

**Input:** `data_capture/csi/top_csi_filtered/`
**Output:** `data_capture/csi/top8_plots/`

Same style as filtered visualization but limited to the 8 selected subcarriers.

### Audio Visualization (`audio_plot.py`)

**Input:** `data_capture/audio/`
**Output:** `data_capture/audio_plot/`

Generates mel-spectrogram and time-series plots for each WAV recording using `librosa`.

**Example outputs:**

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_22-01-04.590_spectrogram.png" width="45%" alt="Mel-spectrogram of synchronized audio">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_22-01-04.590_time_series.png" width="45%" alt="Audio time-series">
  <br><em>Left: Mel-spectrogram. Right: Audio waveform time-series.</em>
</div>

→ See [Mel-Spectrogram](Mel-Spectrogram) for full details.

---

## Step 6 — Cross-Correlation Analysis (`cross-correlation.py`)

**Input:** `data_capture/csi_amplitude/`, `data_capture/csi_phase/`, `data_capture/audio_matrix/`
**Output:** `data_capture/cross_correlation_amplitude/`, `data_capture/cross_correlation_phase/`

Computes the cross-correlation between each CSI subcarrier and the paired audio signal to identify which subcarriers are most correlated with activity-induced audio.

### Method

1. Load paired CSI amplitude/phase and audio matrix CSV files (matched by timestamp)
2. Align lengths (truncate to shortest)
3. Z-score normalize both signals
4. Compute `scipy.signal.correlate(mode='full')` for each subcarrier vs audio
5. Report subcarrier pairs with peak correlation |r| ≥ 0.8
6. Save:
   - Cross-correlation matrices as CSV
   - Grid plots (8 subcarriers per row) as PNG

---

## Step 7 — Window Analysis (`window_analysis.py`)

**Input:** CSI CSV files
**Output:** Feature CSV + plots per session

The `CSIWindowAnalyzer` class applies sliding window segmentation and extracts features from each window:

### Time-Domain Features (per subcarrier per window)

| Feature | Description |
|---------|-------------|
| Mean | Average amplitude |
| Std | Standard deviation |
| Max / Min | Signal extremes |
| Median | Robust central value |
| Skewness | Distribution asymmetry |
| Kurtosis | Distribution tail weight |
| RMS | Root mean square energy |
| Peak-to-peak | Max-min range |
| Crest factor | Peak / RMS |

### Frequency-Domain Features (per subcarrier per window)

| Feature | Description |
|---------|-------------|
| Dominant frequency | Frequency bin with max power |
| Spectral centroid | Weighted average frequency |
| Spectral bandwidth | Spread around centroid |

### Window Parameters

| Parameter | Default |
|-----------|---------|
| Window size | 100 samples |
| Overlap | 50% (hop = 50 samples) |
| Normalization | StandardScaler (z-score) |

Also available as a Jupyter notebook: `data_capture/window_analysis.ipynb`

---

## Running the Full Pipeline

```bash
cd data_capture
python3 run.py
```

Or run each step individually:

```bash
python3 record_both.py
python3 csi_to_matrix.py
python3 wav_to_matrix.py
python3 high_filter.py
python3 select_top_subcarriers.py
python3 csi_plot.py
python3 audio_plot.py
python3 "cross-correlation.py"
```

---

## Output Directory Summary

| Directory | Contents |
|-----------|---------|
| `csi/` | Raw CSI CSVs |
| `csi/filtered/` | Active-subcarrier-only CSVs |
| `csi/top_csi_filtered/` | Top-8 subcarrier CSVs (model input) |
| `csi/filtered_plots/` | Filtered subcarrier visualizations |
| `csi/top8_plots/` | Top-8 visualizations |
| `csi_amplitude/` | Amplitude matrices |
| `csi_phase/` | Phase matrices |
| `csi_combined/` | Complex value matrices |
| `audio/` | Raw WAV recordings |
| `audio_matrix/` | Resampled audio CSVs |
| `audio_plot/` | Mel-spectrogram PNGs |
| `csi_plot/` | CSI heatmap PNGs |
| `cross_correlation_amplitude/` | CSI amplitude ↔ audio cross-correlation |
| `cross_correlation_phase/` | CSI phase ↔ audio cross-correlation |
| `CNN_images/` | Heatmap + spectrogram images for CNN input |
