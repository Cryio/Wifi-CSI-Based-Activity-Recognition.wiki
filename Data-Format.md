# Data Format

Each `CSI_DATA` line produced by the ESP32 is a comma-separated record. This page describes the column structure and how to parse the data in Python.

---

## CSI Packet Structure

Each `CSI_DATA` line produced by the ESP32 is a comma-separated record with the following structure:

```
CSI_DATA, <Timestamp>, <RSSI>, <Channel>, <Bandwidth>, <MCS>, <Amplitude_1>, ..., <Amplitude_N>, <Phase_1>, ..., <Phase_N>
```

### Column Description

| Column | Description | Example |
|--------|-------------|---------|
| `type` | Always `CSI_DATA` | `CSI_DATA` |
| `timestamp` | Unix timestamp (ms) | `1632575235123` |
| `rssi` | Received signal strength (dBm) | `-55` |
| `channel` | WiFi channel | `6` |
| `bandwidth` | Channel bandwidth (MHz) | `20` |
| `mcs` | Modulation and Coding Scheme index | `2` |
| `Amplitude_Subcarrier_1..N` | Signal amplitude per subcarrier | `0.17, 0.18, ...` |
| `Phase_Subcarrier_1..N` | Phase per subcarrier | `0.05, -0.02, ...` |

### Example Row

```
CSI_DATA,1632575235,-55,6,20,2,0.17,0.18,0.19,0.21,0.15,...,0.05,-0.02,0.03,...
```

---

## Amplitude and Phase Calculations

Raw CSI is delivered as complex numbers with **In-phase (I)** and **Quadrature (Q)** components.

### Amplitude

$$\text{Amplitude} = \sqrt{I^2 + Q^2}$$

```python
import numpy as np
amplitude = np.sqrt(real**2 + imag**2)
```

### Phase

$$\text{Phase} = \arctan\left(\frac{Q}{I}\right)$$

```python
phase = np.arctan2(imag, real)
```

The ESP32 CSI Toolkit pre-computes these values, so the CSV contains amplitude and phase floats directly, not raw I/Q pairs.

---

## CSV File Format

The project stores collected CSI data in files like:

```
csi_data_2024-09-25_22-01-04.590.csv
```

### Parsed Column Structure (after loading with pandas)

```python
import pandas as pd

df = pd.read_csv("csi_data_2024-09-25_22-01-04.590.csv")
```

After loading, extract amplitude and phase subcarrier columns:

```python
# Extract amplitude subcarriers
amplitude_cols = df.filter(regex="Amplitude_Subcarrier")

# Extract phase subcarriers
phase_cols = df.filter(regex="Phase_Subcarrier")

print(f"Amplitude columns: {amplitude_cols.shape[1]} subcarriers")
print(f"Phase columns: {phase_cols.shape[1]} subcarriers")
```

---

## Preprocessing for Models

### Selecting Top Subcarriers

Not all subcarriers contain useful motion information. The `select_top_subcarriers.py` script identifies the 8 subcarriers with highest variance:

```python
# From data_capture/select_top_subcarriers.py
variance = amplitude_data.var(axis=0)
top_indices = variance.argsort()[-8:][::-1]
top_subcarriers = amplitude_data[:, top_indices]
```

### Normalization

CSI amplitude values are typically normalized per subcarrier:

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
normalized = scaler.fit_transform(amplitude_data)
```

### Windowing

The pipeline applies a **sliding window** to create fixed-length temporal sequences for model input:

```python
WINDOW_SIZE = 500   # samples (~5 seconds at 100 Hz)
STEP_SIZE = 50      # 90% overlap

windows = []
for start in range(0, len(data) - WINDOW_SIZE, STEP_SIZE):
    windows.append(data[start:start + WINDOW_SIZE])
```

---

## Matching CSI with Audio Files

Each CSI capture file is paired with a `.wav` audio file by timestamp:

| CSI file | Audio file |
|----------|------------|
| `csi_data_2024-09-25_22-01-04.590.csv` | `2024-09-25_22-01-04.590.wav` |
| `csi_data_2024-09-25_16-27-42.805.csv` | `2024-09-25_16-27-42.805.wav` |

The timestamp in the filename is used as the key for pairing during training:

```python
# From data_capture/inference.py
import os, re

def find_paired_files(csi_dir, audio_dir):
    pairs = []
    for csi_file in os.listdir(csi_dir):
        ts = re.search(r'(\d{4}-\d{2}-\d{2}_\d{2}-\d{2}-\d{2}\.\d+)', csi_file)
        if ts:
            audio_file = os.path.join(audio_dir, ts.group(1) + '.wav')
            if os.path.exists(audio_file):
                pairs.append((os.path.join(csi_dir, csi_file), audio_file))
    return pairs
```

See [Data Collection](Data-Collection) for details on how files are named during capture, and [Data Processing Pipeline](Data-Processing-Pipeline) for how the raw CSVs are transformed into model inputs.
