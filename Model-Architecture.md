# Model Architecture

Four models have been developed across the project's history. They share the same data sources but approach the CSI–audio relationship differently.

---

## Overview

| Model | File | Framework | Purpose |
|-------|------|-----------|---------|
| CSI→Audio Transformer | `data_capture/model.py` | PyTorch | Sequence-to-sequence: CSI time-series → audio waveform |
| WGAN-GP | `data_capture/train_gan.py` | PyTorch | CSI-conditioned audio generation |
| Multi-input CNN | `data_capture/CNN_model.py` | TensorFlow/Keras | Activity classification from CSI heatmap + audio spectrogram |

---

## 1. CSI→Audio Transformer (`model.py`)

The primary and most sophisticated model. It learns to translate CSI time-series data directly into audio waveforms using a sequence-to-sequence Transformer architecture.

### Hyperparameters

| Parameter | Value |
|-----------|-------|
| `D_MODEL` | 192 |
| `NHEAD` | 6 |
| `NUM_ENC_LAYERS` | 6 |
| `NUM_DEC_LAYERS` | 6 |
| `DIM_FF` | 768 |
| `DROPOUT` | 0.1 |
| `TARGET_SAMPLE_RATE` | 16,000 Hz |
| `CHUNK_SIZE` | 4,096 samples |
| `BATCH_SIZE` | 6 |
| `LEARNING_RATE` | 1e-4 |
| `EPOCHS` | 30 |

### Architecture — `CSIToAudioTransformer`

```
CSI input: [Seq, Batch, num_csi_features]
    │
    ├── Conv1d(num_csi_features → D_MODEL, kernel=3, padding=1)
    ├── ReLU
    ├── Conv1d(D_MODEL → D_MODEL, kernel=3, padding=1)
    └── ReLU
    │
    ▼
Sinusoidal Positional Encoding (max_len=4096)
    │
    ▼
Transformer Encoder (6 layers, D_MODEL=192, 6 heads, FF=768)
    │
    ▼ (memory)

Audio input (target):
    │
    ├── Linear(1 → D_MODEL)   [Audio Embedder]
    └── Positional Encoding
    │
    ▼
Transformer Decoder (6 layers, causal mask)
    │
    ▼
Linear(D_MODEL → 1)  [Output layer]
    │
    ▼
Audio waveform output: [Seq, Batch, 1]
```

### Loss Function — Multi-Resolution STFT Loss

Standard waveform loss (L1/MSE) tends to produce "static noise" that sounds plausible in the time domain but is spectrally poor. The model instead uses a **Multi-Resolution STFT Loss** computed at three resolutions:

| Resolution | FFT size | Hop size | Window size |
|-----------|---------|---------|-------------|
| Low | 1024 | 120 | 600 |
| Medium | 2048 | 240 | 1200 |
| High | 512 | 50 | 240 |

Per resolution, two sub-losses are averaged:

- **Spectral Convergence Loss:** $\frac{\||\text{STFT}(y)| - |\text{STFT}(\hat{y})|\|_F}{\||\text{STFT}(y)|\|_F}$
- **Log STFT Magnitude Loss:** $\|\log|\text{STFT}(y)| - \log|\text{STFT}(\hat{y})|\|_1$

The total loss is the mean across all three resolutions.

### Dataset — `CsiAudioDataset`

- Finds matched CSI/audio file pairs by extracting timestamps from filenames using regex
- Loads CSI CSV (all numeric columns) — typically the 8 top subcarriers
- Loads WAV via `soundfile`, resampled to 16,000 Hz
- Aligns CSI and audio to the same length via 1D linear interpolation
- Z-score normalizes CSI (per-feature) and audio independently
- Chunks both into `CHUNK_SIZE=4096` sample windows (ignores chunks < 2048 samples)
- 90/10 train/validation split (fixed seed=42)

---

## 2. WGAN-GP (`train_gan.py`)

A **Wasserstein GAN with Gradient Penalty** trained to generate CSI-conditioned audio windows.

### Generator

```
Input: noise z (latent_dim=100) + CSI window (400 points)
    │
    ├── Concatenate → [500]
    ├── Linear(500 → 256 × window_size)
    ├── Reshape → [Batch, 256, window_size]
    ├── ConvTranspose1d(256 → 128, stride=2)
    ├── ConvTranspose1d(128 → 64, stride=2)
    ├── Conv1d(64 → 1)
    └── Sigmoid
    │
    ▼
Audio window output: [Batch, 1, window_size]
```

### Discriminator

```
Input: audio window + CSI window (concatenated)
    │
    ├── Conv1d(1 → 64, stride=2)
    ├── LeakyReLU(0.2)
    ├── Conv1d(64 → 128, stride=2)
    ├── LeakyReLU(0.2)
    ├── Conv1d(128 → 1)
    └── Flatten → scalar score
```

### WGAN-GP Training

Unlike standard GAN (binary cross-entropy), WGAN-GP uses Wasserstein distance:

$$L_D = -\mathbb{E}[D(\text{real})] + \mathbb{E}[D(\text{fake})] + \lambda \cdot \text{GP}$$

$$L_G = -\mathbb{E}[D(\text{fake})]$$

The **gradient penalty** (λ=10) is computed on interpolated samples between real and fake:

$$\text{GP} = \mathbb{E}\left[(\|\nabla_{\hat{x}} D(\hat{x})\|_2 - 1)^2\right]$$

This enforces the 1-Lipschitz constraint on the discriminator, stabilizing training.

### Windowed Training (`WindowedTrainer`)

Data is processed in overlapping windows:

| Parameter | Value |
|-----------|-------|
| Window size | 64 samples |
| Stride | 32 samples (50% overlap) |
| Batch size | 32 |
| Learning rate | 0.0002 |
| Optimizer betas | (0.5, 0.999) |

### Dataset — `CSIAudioDataset`

- Reads `subcarrier_N` columns from top-8 filtered CSI CSVs
- Resamples CSI to 400 points using `np.interp`
- Normalizes CSI to [0, 1]
- Pairs with audio from `data_capture/audio_matrix/` by filename

---

## 3. Multi-Input CNN (`CNN_model.py`)

A dual-branch 2D CNN that fuses CSI heatmap images and audio mel-spectrogram images for activity classification.

### Architecture

```
CSI branch:                          Audio branch:
Input (64×64×1)                      Input (128×128×1)
    │                                    │
    ├── Conv2D(32, 3×3, relu)            ├── Conv2D(32, 3×3, relu)
    ├── MaxPooling2D(2×2)                ├── MaxPooling2D(2×2)
    └── Flatten                          └── Flatten
        │                                    │
        └──────────── Concatenate ───────────┘
                           │
                      Dense(64, relu)
                           │
                      Dense(10, softmax)
                           │
                    Activity class (0–9)
```

### Input Preparation

**CSI heatmap** (`create_csi_heatmap()`):
1. Load amplitude matrix (`csi_combined/`)
2. Compute `np.abs(csi_data)` for magnitude
3. Render as 64×64 grayscale PNG using matplotlib imshow (viridis colormap)
4. Load with PIL, resize to (64, 64)

**Audio spectrogram** (`create_spectrogram()`):
1. Load audio file
2. Compute mel-spectrogram with librosa
3. Convert to log scale (dB)
4. Render as 128×128 grayscale PNG
5. Load with PIL, resize to (128, 128)

### Training Config

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss | Categorical cross-entropy |
| Number of classes | 10 |
| Epochs | Not fixed (user-configurable) |

---

## 4. WaveNet-style Generator (`SVM and CNN models/audio_gen2.py`)

An earlier experiment using a **dilated causal convolutional network** inspired by WaveNet, conditioned on CSI data.

### Architecture — `CW` (Conditional WaveNet)

```
Audio input: [Batch, 1, audio_length]
    │
    ├── Conv1d(1 → 64, kernel=1)     [Initial conv]
    │
    ├── ResidualBlock(dilation=1)    ←── CSI conditioning
    ├── ResidualBlock(dilation=2)    ←── (CSI interpolated to audio length)
    ├── ResidualBlock(dilation=4)
    ├── ResidualBlock(dilation=8)
    ├── ResidualBlock(dilation=16)
    ├── ResidualBlock(dilation=32)
    ├── ResidualBlock(dilation=64)
    ├── ResidualBlock(dilation=128)
    ├── ResidualBlock(dilation=1)    ← cycling
    ├── ResidualBlock(dilation=2)
    │
    ├── Sum of skip connections
    ├── ReLU → Conv1d → ReLU → Conv1d(→1)
    │
    ▼
Generated audio output
```

Each `ResidualBlock` uses a **dilated causal convolution** with **gated activation**:

$$y = \tanh(W_f * x + V_f * c) \odot \sigma(W_g * x + V_g * c)$$

Where `c` is the CSI conditioning signal.

---

## Model Comparison

| | Transformer | WGAN-GP | CNN | WaveNet |
|-|------------|---------|-----|---------|
| Task | CSI → Audio waveform | CSI-conditioned audio generation | Activity classification | CSI → Audio waveform |
| Input | Top-8 CSI subcarriers + WAV | Top-8 CSI subcarriers | CSI heatmap + audio spectrogram images | CSI subcarriers + audio |
| Output | Audio waveform | Audio window | Activity class | Audio waveform |
| Framework | PyTorch | PyTorch | TensorFlow/Keras | PyTorch |
| Status | Primary model | Checkpoint saved | Experimental | Earlier iteration |
