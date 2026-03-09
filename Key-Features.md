# Key Features

This page details the four core features of the WiFi-CSI HAR system.

---

## 1. Non-Intrusive Monitoring

Wi-Fi CSI data enables non-intrusive monitoring by using **existing Wi-Fi signals** to detect human activity. Unlike cameras, Wi-Fi signals don't directly capture visual data, protecting privacy while still offering a robust means of monitoring movements.

### How Wi-Fi Signals Enable Monitoring

- **CSI Measures Signal Change:** Each human movement affects amplitude and phase information across subcarriers. The system infers motion and behaviour without requiring line of sight.
- **Privacy-Friendly:** No video or image data is involved. Suitable for hospitals, nursing homes, workplaces, and other privacy-sensitive environments.

### Advantages Over Cameras

| Property | Camera | WiFi-CSI |
|----------|--------|----------|
| Privacy | Captures identifiable faces/appearance | No identifying features captured |
| Through-wall | No | Yes |
| Low-light | Requires illumination | Unaffected |
| Cost | High (specialized cameras) | Reuses existing WiFi hardware |
| Wearable required | No | No |

---

## 2. IoT Device Compatibility

The system is designed to work on affordable, widely available IoT hardware.

### CSI-Capable Devices

| Device | CSI Method | Notes |
|--------|-----------|-------|
| **ESP32** | ESP-IDF + CSI Toolkit (primary method) | Serial output at 1 Mbaud; any USB-to-serial board works |
| **Raspberry Pi 4** | nexmon_csi patch | Requires kernel downgrade to 5.4.83; explored early in project |

### WiFi Chipset Requirements

To capture CSI, devices must have chipsets that support CSI extraction:
- ESP32 family — supported via `idf.py menuconfig` → `Component config → Wi-Fi → WiFi CSI`
- Raspberry Pi BCM43455 — supported via nexmon_csi patch (not used in current pipeline)

### Hardware Requirements for Real-Time Collection

A standard ESP32 board can capture CSI at real-time rates over serial. More advanced deep learning inference may be offloaded to a connected PC or server.

**Data Transmission:** Using the ESP32 CSI Toolkit, data is streamed over serial to a connected host, filtered for `CSI_DATA` lines, and written to CSV.

---

## 3. Deep Learning Integration

Deep learning enables sophisticated activity recognition by transforming CSI data into formats that machine learning models can interpret.

### Preparing CSI Data for Deep Learning

**Amplitude/Phase Heatmaps:**
By creating heatmaps of amplitude and phase for each subcarrier, we visualize changes caused by movement patterns that CNNs can classify.
→ [Amplitude-Phase Heatmap](Amplitude-Phase-Heatmap)

**Mel-Spectrograms for Audio:**
When audio data is also captured, transforming it into mel-spectrograms creates 2D time-frequency features.
→ [Mel-Spectrogram](Mel-Spectrogram)

### Model Architectures Used

| Model | Input | Purpose |
|-------|-------|---------|
| **Transformer** (`model.py`) | Top-8 CSI subcarriers + WAV | Seq2Seq: CSI → audio waveform |
| **WGAN-GP** (`train_gan.py`) | CSI windows + noise | CSI-conditioned audio generation |
| **2D CNN** (`CNN_model.py`) | CSI heatmap + audio spectrogram | Activity classification (10 classes) |
| **WaveNet** (`audio_gen2.py`) | CSI + audio | Dilated causal convolutional generator |

→ [Model Architecture](Model-Architecture) for full details.

---

## 4. Multi-Modal Data Fusion

Incorporating multi-modal data fusion improves recognition accuracy by combining CSI data with audio.

### Combining Audio and CSI

Audio data, when processed into mel-spectrograms, complements CSI data by adding an extra layer of contextual information — particularly useful for activities that produce sound (footsteps, speech, furniture movement).

### Data Fusion Process

1. CSI and audio are **captured simultaneously** with a shared timestamp
2. Both streams are **resampled** to aligned lengths via interpolation
3. Both are **normalized** independently (z-score or min-max)
4. **Fusion** options:
   - **Early fusion:** Concatenate raw features before the model layers
   - **Late fusion:** Independent CNN branches → concatenate final features → shared classification head (current CNN model approach)
   - **Cross-correlation:** Compute CSI–audio correlation to identify which subcarriers respond to activity-linked sounds

### Cross-Correlation Example

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_16-27-42.805_spectrogram.png" width="45%" alt="Audio spectrogram session 2">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_16-27-42.805_time_series.png" width="45%" alt="Audio time-series session 2">
  <br><em>Synchronized audio spectrogram and time-series from the same capture session as the CSI data</em>
</div>

### Impact on Classification

- Multi-modal fusion enables the HAR system to account for a wider range of activity cues
- Combining modalities helps mitigate the limitations of each individual data type (e.g., CSI is affected by multipath; audio is environment-sensitive)

---

## Summary

| Feature | Benefit |
|---------|---------|
| Non-intrusive monitoring | Privacy-preserving, no wearables |
| IoT device compatibility | Low-cost deployment on ESP32 |
| Deep learning integration | High-accuracy activity classification |
| Multi-modal fusion | Robustness through combined CSI + audio signals |
