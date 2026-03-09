# Inference

Once a model is trained, inference works in one of two modes: generating audio from new CSI input (Transformer and WGAN-GP), or classifying the activity from CSI + audio (CNN).

---

## Transformer Inference (`inference.py`)

**Script:** `data_capture/inference.py`

```bash
cd data_capture
python3 inference.py
```

This loads the trained `CSIToAudioTransformer` and generates audio predictions from new CSI files.

### How it Works

1. Scans `csi_data/data/csi/` for CSI CSV files
2. For each CSI file, finds the closest matching audio file in `csi_data/data/audio/` by timestamp (within a 60-second tolerance)
3. Loads and normalizes the CSI data
4. Runs **greedy autoregressive generation** — predicts one audio sample at a time using a sliding window of 512 tokens
5. Outputs the generated audio waveform

### Expected CSI Input Format

The inference script expects CSI files with exactly **27 numeric feature columns** (`num_csi_features = 27`). If your files have a different number of columns (e.g., 8 from the top-subcarrier pipeline), update this constant in `inference.py`:

```python
num_csi_features = 27   # Change to match your actual CSI file column count
```

### Hardcoded Paths

Update these paths in `inference.py` if your directory structure differs:

```python
CSI_DIR = 'csi_data/data/csi'
AUDIO_DIR = 'csi_data/data/audio'
MODEL_PATH = 'best_csi2audio.pth'
```

### Autoregressive Generation

The `generate_audio_greedy()` function generates output one sample at a time:

```
for each time step t:
    decoder_input = generated_audio[max(0, t-512) : t]  ← sliding context window
    next_sample = model(csi_encoding, decoder_input)[-1]
    generated_audio.append(next_sample)
```

The 512-token context window prevents memory explosion on long sequences.

---

## WGAN-GP Inference

To generate audio using the pre-trained WGAN-GP generator:

```python
import torch
from data_capture.train_gan import Generator

# Load generator
generator = Generator(latent_dim=100, csi_channels=8, audio_length=64)
generator.load_state_dict(torch.load('generator.pth'))
generator.eval()

# Generate
z = torch.randn(1, 100)              # Random noise
csi_window = torch.randn(1, 8, 64)  # CSI window (8 subcarriers, 64 samples)

with torch.no_grad():
    generated_audio = generator(z, csi_window)
    # generated_audio shape: [1, 1, 64]
```

---

## WaveNet Inference (`SVM and CNN models/audio_gen2.py`)

The `generate_audio()` function in `audio_gen2.py` handles WaveNet inference:

```python
from audio_gen2 import CW, generate_audio
import torch

model = CW(residual_channels=64, num_blocks=10, csi_channels=8)
model.load_state_dict(torch.load('wavenet1.pth'))

import numpy as np
csi_data = np.load('your_csi.npy')  # Shape: [time, 8]
generate_audio(model, csi_data, output_path='generated.wav')
```

The function:
1. Passes the CSI conditioning signal through the model
2. Interpolates the CSI to match audio length
3. Saves the generated waveform as a WAV file using `torchaudio`

---

## Output Audio Samples

Example generated audio files are saved in `SVM and CNN models/output/`:

| File | Description |
|------|-------------|
| `csi_aware_generated_10sec.wav` | 10-second model-generated audio |
| `csi_aware_original_10sec.wav` | Ground-truth audio (same 10 seconds) |
| `csi_aware_original_model.wav` | Original audio passed through model |
| `csi_aware_standard.wav` | Standard (unconditional) generation |
| `csi_aware_comparison.png` | Waveform + spectrogram comparison plot |

---

## File Timestamp Matching

Both `inference.py` and the training dataset use timestamp-based file pairing. Filenames follow the pattern:

```
csi_data_2025-05-07_20-17-52.449.csv
audio_2025-05-07_20-17-52.449.wav
```

The timestamp is extracted by regex:

```python
pattern = r'(\d{4}-\d{2}-\d{2}_\d{2}-\d{2}-\d{2}\.\d+)'
```

If CSI and audio files are within **60 seconds** of each other (by timestamp), they are considered a matching pair.

---

## Debugging Mismatched Pairs

Use `debug_pairs.py` to verify that CSI and audio files are correctly paired:

```bash
cd data_capture
python3 debug_pairs.py
```

This compares timestamps across the CSI and audio directories and reports any files that are unmatched or outside the 60-second tolerance window.
