# Training

This page explains how to train each of the available models.

---

## Prerequisites

Before training:
1. Complete the [Data Processing Pipeline](Data-Processing-Pipeline) — specifically Steps 1–4 (CSI matrices, audio matrices, filtering, top-8 selection)
2. Confirm the processed data directories are populated:
   - `data_capture/csi/top_csi_filtered/` — CSI model inputs
   - `data_capture/audio_matrix/` — Audio model inputs
3. Install PyTorch (see [Software Installation](Software-Installation))

---

## Training the Transformer (Recommended Model)

**Script:** `data_capture/model.py`

```bash
cd data_capture
python3 model.py
```

### What it does

1. Scans `csi_data/data/csi/` for top-8 filtered CSI CSVs
2. Pairs each with its matching audio file from `csi_data/data/audio/` by timestamp
3. Trains a `CSIToAudioTransformer` for 30 epochs with:
   - Mixed precision training (`torch.cuda.amp`)
   - Gradient clipping at 1.0
   - `ReduceLROnPlateau` scheduler (halves LR if validation loss doesn't improve for 3 epochs)
   - AdamW optimizer (lr=1e-4, weight_decay=1e-4)
4. Saves the best model (lowest validation loss) as `best_csi2audio.pth`
5. Plots training and validation loss curves + per-batch trends after each epoch

### Training Output

```
Epoch 1/30 | Train Loss: 0.5432 | Val Loss: 0.6123
Epoch 2/30 | Train Loss: 0.4890 | Val Loss: 0.5744
...
Best model saved at epoch 8 (val loss: 0.3251)
```

A plot of train/val loss is shown after each epoch.

### Hardware Recommendations

| Setup | Training time (estimated) |
|-------|--------------------------|
| GPU (CUDA) | Fast — uses mixed precision automatically |
| CPU only | Slow for large datasets; reduce `BATCH_SIZE` and `EPOCHS` |

Training automatically uses GPU if available (`torch.cuda.is_available()`).

### Key Hyperparameters to Tune

Edit these constants at the top of `model.py`:

```python
D_MODEL = 192          # Embedding size — try 128 or 256
NHEAD = 6              # Attention heads — must divide D_MODEL evenly
NUM_ENC_LAYERS = 6     # Encoder depth
NUM_DEC_LAYERS = 6     # Decoder depth
DIM_FF = 768           # Feedforward layer size
LEARNING_RATE = 1e-4   # Reduce if loss is unstable
BATCH_SIZE = 6         # Reduce if running out of VRAM
EPOCHS = 30
CHUNK_SIZE = 4096      # Sequence length per window
```

---

## Training the WGAN-GP

**Script:** `data_capture/train_gan.py`

```bash
cd data_capture
python3 train_gan.py
```

### Architecture Summary

**Generator** — synthesizes audio windows from CSI + noise:

```python
class Generator(nn.Module):
    def __init__(self, latent_dim=128, csi_channels=1):
        self.fc = nn.Linear(latent_dim + 400, 256 * 100)
        self.conv_layers = nn.Sequential(
            nn.ConvTranspose1d(256, 128, kernel_size=4, stride=2, padding=1),
            nn.ReLU(),
            nn.ConvTranspose1d(128, 64, kernel_size=4, stride=2, padding=1),
            nn.ReLU(),
            nn.Conv1d(64, 1, kernel_size=1)
        )
```

### Data Synchronization in Training

CSI is interpolated to align with audio timestamps:

```python
csi_data = np.interp(
    np.linspace(0, len(channel) - 1, target_len),
    np.arange(len(channel)),
    channel
)
```

Audio is normalized with clipping for consistency:

```python
audio_normalized = np.clip(audio_interpolated * 2 - 1, -1.0, 1.0)
```

### Key Hyperparameters

| Hyperparameter | Value | Description |
|---------------|-------|-------------|
| `latent_dim` | 128 | Noise vector size |
| `batch_size` | 64 | Samples per batch |
| `learning_rate` | 0.0002 | Adam optimizer LR |
| `beta1/beta2` | 0.9/0.999 | Adam momentum terms |
| `csi_length` | 400 | Standardized CSI sequence length |
| `lambda_gp` | 10.0 | Gradient penalty weight |

### GAN Training Loop

```python
for epoch in range(epochs):
    noise = torch.randn(batch_size, latent_dim)
    fake_audio = generator(noise, csi_data)

    d_loss_real = discriminator(real_audio)
    d_loss_fake = discriminator(fake_audio.detach())
    d_loss = discriminator_loss(d_loss_real, d_loss_fake)

    g_loss = generator_loss(discriminator(fake_audio))
```

### Model Evaluation

Reconstruction loss (MSE) measures similarity between real and generated audio:

```python
def validate(model, test_loader):
    model.eval()
    with torch.no_grad():
        for csi, audio in test_loader:
            outputs = model(csi)
            loss = F.mse_loss(outputs, audio)
    return loss.item()
```

### Training Progress Visualization

```python
plt.plot(g_losses, label='Generator Loss')
plt.plot(d_losses, label='Discriminator Loss')
plt.title('GAN Training Convergence')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()
```

A sample `training_history.csv` in `SVM and CNN models/` shows 29 epochs logged:
- Generator loss: ~19.3 → ~11.7
- Discriminator loss: stable at ~11.2 (expected for WGAN)

**Training output files:**
- Checkpoints every 10 epochs: `generator_epoch_N.pth` / `discriminator_epoch_N.pth`
- Final: `generator.pth`, `discriminator.pth` (in repo root)

### What it does

1. Loads CSI from `data_capture/csi/` (subcarrier columns) and audio from `data_capture/audio_matrix/`
2. Trains a Generator + Discriminator using Wasserstein loss + gradient penalty
3. Saves checkpoints every 10 epochs:
   - `generator_epoch_10.pth`, `generator_epoch_20.pth`, ...
   - `discriminator_epoch_10.pth`, ...
4. At completion, saves:
   - `generator.pth` (in repo root)
   - `discriminator.pth` (in repo root)

### Monitoring Training

Look for the following signs of healthy WGAN-GP training:

| Metric | Healthy sign |
|--------|-------------|
| Discriminator loss | Stays near 0, doesn't diverge |
| Generator loss | Slowly decreasing |
| Gradient penalty | Small (< 2.0) |

A saved `training_history.csv` in `SVM and CNN models/` shows an example of 29 epochs logged:
- Generator loss decreased from ~19.3 → ~11.7
- Discriminator loss remained stable at ~11.2

### Key Hyperparameters

```python
LATENT_DIM = 100       # Noise vector size
WINDOW_SIZE = 64       # Sample window size
STRIDE = 32            # Window hop (50% overlap)
BATCH_SIZE = 32
LR = 0.0002
BETAS = (0.5, 0.999)
LAMBDA_GP = 10.0       # Gradient penalty weight
```

---

## Training the WaveNet Generator

**Script:** `SVM and CNN models/audio_gen2.py`

```bash
python3 "SVM and CNN models/audio_gen2.py"
```

Reads paired CSI/audio data from `SVM and CNN models/data_paths.csv`. If this file doesn't exist, generate it first:

```bash
python3 "SVM and CNN models/data_csv_creator.py"
```

This creates `data_paths.csv` by pairing files from `data_capture/csi_amplitude_44th/` with `data_capture/audio_matrix/` in sorted order.

Saves the trained model as `wavenet1.pth`.

---

## Training the CNN Classifier

**Script:** `data_capture/CNN_model.py`

```bash
cd data_capture
python3 CNN_model.py
```

This script:
1. Generates CSI heatmap PNGs from amplitude matrices in `csi_combined/`
2. Generates mel-spectrogram PNGs from audio files in `audio/`
3. Saves images to `CNN_images/`
4. Trains the dual-branch CNN

> **Note:** Activity labels are not yet defined in the current codebase. The 10-class softmax output assumes you have labelled training data. This model requires adaptation for your specific activity classes.

---

## Pre-trained Weights

Two sets of pre-trained WGAN-GP weights are included in the repository:

| File | Description |
|------|-------------|
| `discriminator.pth` (root) | Trained WGAN-GP discriminator |
| `generator.pth` (root) | Trained WGAN-GP generator |
| `SVM and CNN models/discriminator.pth` | Copy from earlier experiment run |
| `SVM and CNN models/generator.pth` | Copy from earlier experiment run |

To use these for inference without retraining, see [Inference](Inference).

---

## Checking GPU Availability

```python
import torch
print(torch.cuda.is_available())         # True = GPU available
print(torch.cuda.get_device_name(0))     # GPU name
print(torch.cuda.memory_summary())       # VRAM usage
```

If training is slow or you get `CUDA out of memory`, reduce `BATCH_SIZE` and/or `CHUNK_SIZE`.
