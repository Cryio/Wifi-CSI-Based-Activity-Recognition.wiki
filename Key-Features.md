# Key Features

---

## Non-Intrusive Monitoring

Wi-Fi CSI captures how signal amplitude and phase vary across subcarriers as objects move through a space. Every footstep, arm gesture, or posture change leaves a distinct pattern in the received signal — the system infers activity from these variations without requiring line-of-sight or storing any visual data. This makes it well-suited for privacy-sensitive environments such as hospitals, care homes, and workplaces.

### Compared to Cameras

| Property | Camera | WiFi-CSI |
|----------|--------|----------|
| Privacy | Captures identifiable faces/appearance | No identifying features captured |
| Through-wall | No | Yes |
| Low-light | Requires illumination | Unaffected |
| Cost | High (specialized cameras) | Reuses existing WiFi hardware |
| Wearable required | No | No |

---

## IoT Device Compatibility

The system runs on affordable, off-the-shelf IoT hardware.

### CSI-Capable Devices

| Device | CSI Method | Notes |
|--------|-----------|-------|
| **ESP32** | ESP-IDF + CSI Toolkit (primary method) | Serial output at 1 Mbaud; any USB-to-serial board works |
| **Raspberry Pi 4** | nexmon_csi patch | Requires kernel downgrade to 5.4.83; explored early in project |

### WiFi Chipset Requirements

To capture CSI, devices must have chipsets that support CSI extraction:
- ESP32 family — supported via `idf.py menuconfig` → `Component config → Wi-Fi → WiFi CSI`
- Raspberry Pi BCM43455 — supported via nexmon_csi patch (not used in current pipeline)

A standard ESP32 board captures CSI at real-time rates and streams it over serial at 1 Mbaud. The host PC filters for `CSI_DATA` lines and writes them to CSV — no specialist hardware is required beyond the development board itself.

---

## Deep Learning Integration

Raw CSI values aren't fed directly to a model. Instead, amplitude and phase data is rendered as 2D heatmaps ([Amplitude-Phase Heatmap](Amplitude-Phase-Heatmap)), and audio recordings are converted to mel-spectrograms ([Mel-Spectrogram](Mel-Spectrogram)). Both image types are then processed by CNNs, treating activity recognition as image classification.

### Models

| Model | Input | Purpose |
|-------|-------|---------|
| **Transformer** (`model.py`) | Top-8 CSI subcarriers + WAV | Seq2Seq: CSI → audio waveform |
| **WGAN-GP** (`train_gan.py`) | CSI windows + noise | CSI-conditioned audio generation |
| **2D CNN** (`CNN_model.py`) | CSI heatmap + audio spectrogram | Activity classification (10 classes) |
| **WaveNet** (`audio_gen2.py`) | CSI + audio | Dilated causal convolutional generator |

See [Model Architecture](Model-Architecture) for full details.

---

## Multi-Modal Data Fusion

CSI and audio are captured simultaneously and fused to improve recognition accuracy. Audio provides context that CSI alone may miss — footsteps, chair scrapes, and speech all leave distinct acoustic signatures that complement the RF signal changes.

Both streams are time-aligned by shared timestamp, resampled to the same length, and normalized independently before being passed to the model. The project supports three fusion strategies:

- **Early fusion** — concatenate raw CSI and audio features before the model
- **Late fusion** — separate CNN branches whose outputs are concatenated before the final classification layer (the current CNN approach)
- **Cross-correlation** — identify which subcarriers respond to activity-related sounds, used in exploratory analysis

### Example

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_16-27-42.805_spectrogram.png" width="45%" alt="Audio spectrogram session 2">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_16-27-42.805_time_series.png" width="45%" alt="Audio time-series session 2">
  <br><em>Synchronized audio spectrogram and time-series from the same capture session as the CSI data</em>
</div>

Combining the two modalities covers each one's weaknesses: CSI can be confused by multipath interference, while audio is sensitive to background noise. Together they give the classifier a more complete picture of what's happening in the room.
