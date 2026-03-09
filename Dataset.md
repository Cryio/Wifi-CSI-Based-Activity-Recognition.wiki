# Dataset

The system was built around synchronized captures of WiFi CSI and audio across multiple indoor sessions. This page describes the collection methodology, data structure, labelling scheme, and augmentation techniques.

---

## Activity Definitions

- **Walking** — continuous rhythmic footsteps, moderate frequency
- **Running** — faster, higher-impact footsteps
- **Sitting** — static period, minimal movement
- **Standing** — upright but stationary
- **Falling** — rapid positional change (simulated)

These activities were chosen to vary enough in their CSI signature and acoustic profile to be distinguishable by the model.

### Environment Requirements

| Requirement | Details |
|-------------|---------|
| **Indoor space** | Minimal external Wi-Fi interference |
| **Fixed device position** | ESP32 in a consistent location relative to the activity area |
| **Non-overlapping activities** | Short breaks between activities to prevent data contamination |
| **Consistent layout** | Room furniture and obstacles remain in the same position across sessions |

### Equipment Setup

- ESP32 configured as Wi-Fi station (`active_sta` mode) connected to a router
- Microphone positioned near the activity area for audio capture
- Both CSI and audio recording started simultaneously via `data_capture/record_both.py`

---

## Recording Procedure

### Timing and Segmentation

| Parameter | Value |
|-----------|-------|
| Activity duration per session | ~5 minutes per activity |
| Segment length | 500 samples (5 seconds at 100 Hz) |
| Overlap | 90% sliding window (step size: 50 samples) |

### CSI Recording

- **Sample rate:** 100 Hz (100 CSI packets per second)
- **Parameters recorded per packet:** RSSI, channel, bandwidth, MCS, amplitude and phase per subcarrier
- **File format:** CSV (`csi_data_<timestamp>.csv`)

### Audio Recording

- **Sample rate:** 16,000 – 44,100 Hz
- **File format:** WAV (`<timestamp>.wav`)
- **Sync:** Timestamps are aligned at the start of each capture

→ See [Data Collection](Data-Collection) for the synchronization mechanism.

---

## Data Organization

```
data_capture/
├── csi/                          # Raw CSI CSV files
│   └── csi_data_<timestamp>.csv
├── audio/                        # Raw audio WAV files
│   └── <timestamp>.wav
├── csi_amplitude/                # Amplitude-only matrices (.csv)
├── csi_phase/                    # Phase-only matrices (.csv)
├── csi_combined/                 # Combined amplitude+phase matrices (.csv)
├── csi_plot/                     # Generated CSI heatmap images
└── audio_matrix/                 # Resampled audio matrices (.csv)
```

Each data session produces a **paired** CSI + audio file with the same timestamp in the filename.

---

## Activity Labels

Activities are assigned **one-hot encoded** labels for supervised training:

| Activity | Label Vector |
|----------|-------------|
| Walking | `[1, 0, 0, 0, 0]` |
| Running | `[0, 1, 0, 0, 0]` |
| Sitting | `[0, 0, 1, 0, 0]` |
| Standing | `[0, 0, 0, 1, 0]` |
| Falling | `[0, 0, 0, 0, 1]` |

Labels are assigned at session level during capture. The session type is noted in a metadata file or in the filename convention used during capture.

---

## Data Format

### CSI CSV

```
Timestamp, RSSI, Channel, Bandwidth, MCS, Amplitude_Subcarrier_1, ..., Phase_Subcarrier_1, ...
1632575235, -55, 6, 20, 2, 0.17, 0.18, ..., 0.05, -0.02, ...
```

### Audio WAV

Standard PCM WAV, mono, 16-bit, recorded at native microphone rate (16–44.1 kHz).

→ See [Data Format](Data-Format) for full field descriptions and parsing examples.

---

## Data Augmentation

Augmentation is applied to both modalities to increase training set diversity and improve generalization to unseen conditions.

### CSI Augmentation

**Noise injection** adds small Gaussian noise to amplitude or phase values:

$$X' = X + \mathcal{N}(0, \sigma^2)$$

```python
sigma = 0.01
X_augmented = X + np.random.normal(0, sigma, X.shape)
```

**Subcarrier Permutations:**
Random permutation of subcarrier order to introduce diversity without altering overall activity patterns.

### Audio Augmentation

| Technique | Description |
|-----------|-------------|
| **Time stretching** | Alter playback speed (0.9× to 1.1×) without affecting pitch |
| **Pitch shifting** | Shift pitch ±2 semitones |
| **Background noise** | Add low-level white noise to simulate real environments |

```python
import librosa
y, sr = librosa.load("audio.wav")
y_stretched = librosa.effects.time_stretch(y, rate=1.1)
y_shifted   = librosa.effects.pitch_shift(y, sr=sr, n_steps=2)
```

### Synchronized Augmentation

When augmenting multi-modal data, CSI and audio augmentations are applied consistently to preserve their temporal relationship:

```python
# Apply the same random noise scale to both modalities
seed = np.random.randint(0, 10000)
np.random.seed(seed)
csi_aug = csi + np.random.normal(0, sigma, csi.shape)
np.random.seed(seed)
audio_aug = audio + np.random.normal(0, sigma * 0.01, audio.shape)
```

---

→ See [Data Processing Pipeline](Data-Processing-Pipeline) for how raw data is transformed into model inputs.
→ See [Training](Training) for how augmented data is used during model training.
