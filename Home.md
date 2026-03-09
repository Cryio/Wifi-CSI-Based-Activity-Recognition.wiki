# WiFi‐CSI‐Based Activity Recognition — Wiki

Welcome to the project wiki. Wi-Fi Channel State Information (CSI) provides a non-intrusive method for **Human Activity Recognition (HAR)** by analyzing variations in Wi-Fi signals due to movement. This project integrates deep learning techniques, including **Generative Adversarial Networks (GANs)** and a **Transformer**, to enhance recognition accuracy through feature extraction and classification.

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/csi_plot/csi_data_2024-09-25_22-01-04.590_amp_all_subcarriers.png" width="45%" alt="CSI amplitude time-series — all subcarriers">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/csi_plot/csi_data_2024-09-25_16-27-42.805_heatmap.png" width="45%" alt="CSI amplitude + phase heatmap">
</div>
<div align="center">
  <em>Left: CSI amplitude time-series (all subcarriers). Right: Combined amplitude/phase heatmap.</em>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_22-01-04.590_spectrogram.png" width="45%" alt="Mel-spectrogram of synchronized audio">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/data_capture/audio_plot/2024-09-25_22-01-04.590_time_series.png" width="45%" alt="Audio time-series">
</div>
<div align="center">
  <em>Left: Mel-spectrogram of synchronized audio capture. Right: Audio time-series.</em>
</div>

## Publication

This project is documented in the following paper:

> **Rai, M. et al.** — *BeatWave: WiFi CSI-Based Human Activity Recognition with Multi-Modal Audio Correlation* (Submission M-2633) — [Download PDF](https://github.com/Cryio/Wifi-CSI-Based-Activity-Recognition/raw/main/m2633-rai%20final.pdf)

## Overview

The Internet of Things (IoT) has significantly advanced Human Activity Recognition (HAR), especially in smart home environments. Traditionally, vision-based methods such as cameras raise privacy concerns when used for continuous monitoring. This project bypasses these concerns by leveraging **WiFi Channel State Information (CSI)** to monitor and classify human activities.

The system works by capturing and processing CSI and audio data from WiFi devices (ESP32 via USB serial), converting this data into an appropriate format for deep learning models.

## Key Features

- **Non-Intrusive Monitoring** — Uses CSI from everyday WiFi devices; no cameras, no wearables.
- **IoT Device Support** — Data collection via **ESP32** (affordable, widely available), with Raspberry Pi support.
- **Deep Learning Integration** — CSI converted into amplitude/phase heatmaps; audio into mel-spectrograms; both fed into deep learning models.
- **Multi-Modal Data Fusion** — Combines audio data with CSI for improved recognition accuracy.
- **Multiple Model Architectures** — Transformer (CSI→Audio), WGAN-GP, and 2D CNN available.

→ See [Key Features](Key-Features) for detailed explanations.

## Quick Navigation

| Topic | Description |
|-------|-------------|
| [Key Features](Key-Features) | Privacy, IoT compatibility, deep learning, and multi-modal fusion |
| [Hardware Setup](Hardware-Setup) | ESP32 wiring, ESP-IDF, CSI toolkit, firmware flashing |
| [Flashing Firmware](Flashing-Firmware) | Step-by-step firmware flash with ESP-IDF and CSI toolkit |
| [Detecting ESP32 on Linux](Detecting-ESP32-on-Linux) | USB drivers, serial port, permission fixes |
| [Software Installation](Software-Installation) | Python dependencies, ESP-IDF, environment setup |
| [Data Collection](Data-Collection) | Synchronized CSI + audio capture |
| [Data Format](Data-Format) | CSI packet structure, CSV format, parsing guide |
| [Data Processing Pipeline](Data-Processing-Pipeline) | Raw CSV → matrices → plots → model input |
| [Dataset](Dataset) | Dataset structure, activity labels, augmentation |
| [Amplitude-Phase Heatmap](Amplitude-Phase-Heatmap) | How CSI heatmaps are generated and used |
| [Mel-Spectrogram](Mel-Spectrogram) | How audio spectrograms are generated and used |
| [Model Architecture](Model-Architecture) | Transformer, WGAN-GP, CNN, and WaveNet details |
| [Training](Training) | Training the GAN and Transformer models |
| [Inference](Inference) | Generating audio / classifying activities from new CSI |
| [Results](Results) | Performance metrics, challenges, and improvements |
| [References](References) | Academic papers referenced in this project |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |

## Methodology Summary

### CSI Data Collection
ESP32 captures CSI over a WiFi network. Amplitude and phase per subcarrier are written to CSV over serial at 1 Mbaud.
→ [Data Collection](Data-Collection) | [Data Format](Data-Format)

### Audio Data Collection
Microphone records in parallel using PyAudio (44,100 Hz, 10 seconds). Both streams share a timestamp.
→ [Data Collection](Data-Collection)

### Data Processing
- **Amplitude/Phase Heatmaps** from CSI → [Amplitude-Phase Heatmap](Amplitude-Phase-Heatmap)
- **Mel-Spectrograms** from audio → [Mel-Spectrogram](Mel-Spectrogram)
- Subcarrier filtering → top-8 selection → window analysis

### Model Training
A GAN processes CSI-derived images and audio spectrograms. A Transformer learns to translate CSI directly into audio.
→ [Model Architecture](Model-Architecture) | [Training](Training)

### Synchronization
Shared timestamp in filenames ensures CSI and audio are always aligned.
→ [Data Collection](Data-Collection)

## System Overview

```
ESP32 (CSI via serial @ 1 Mbaud)
        │
        ▼
record_both.py ──────────────── Microphone (PyAudio)
        │                               │
  csi/*.csv                       audio/*.wav
        │                               │
  csi_to_matrix.py             wav_to_matrix.py
        │                               │
 csi_amplitude/              audio_matrix/
 csi_phase/                        │
 csi_combined/                     │
        │                           │
 high_filter.py              audio_plot.py
        │                           │
 select_top_subcarriers.py          │
        │                           │
 csi/top_csi_filtered/         audio_plot/
        │                           │
        └───────────┬───────────────┘
                    │
           cross-correlation.py
           model.py        (Transformer: CSI → Audio)
           train_gan.py    (WGAN-GP)
           CNN_model.py    (CSI heatmap + Audio spectrogram → activity class)
```

## Hardware Requirements

| Component | Details |
|-----------|---------|
| ESP32 dev board | Any board with CP210x, CH340, or FTDI USB-to-serial chip |
| Host computer | Linux recommended (Raspberry Pi 4 or desktop); Windows WSL also works |
| Microphone | Any PyAudio-compatible device (USB or built-in) |
| USB cable | **Data-capable** USB cable (not charge-only) |
| WiFi router | Standard 2.4 GHz router as transmitter |

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Firmware | ESP-IDF v4.3 + ESP32 CSI Toolkit |
| Serial capture | Python `pyserial` |
| Audio capture | Python `pyaudio` |
| Signal processing | `numpy`, `scipy`, `librosa` |
| Deep learning | PyTorch (Transformer, WGAN-GP) + TensorFlow/Keras (CNN) |
| Visualization | `matplotlib`, `seaborn` |

## Project Structure

```
├── data_capture/           ← Active pipeline (capture → process → train → infer)
├── SVM and CNN models/     ← Earlier model experiments, WaveNet GAN, SVM
├── April/                  ← Initial prototypes (CSIKit, MFCC, live plotting)
├── Data log/               ← Hardware setup notes, nexmon install logs
├── Refrences/              ← Academic PDFs (folder name reflects on-disk spelling)
├── Wiki/                   ← This wiki
├── discriminator.pth       ← Pre-trained WGAN-GP discriminator weights
├── generator.pth           ← Pre-trained WGAN-GP generator weights
└── README.md
```

## Results

Initial experiments show promising recognition of activities (walking, running, sitting, standing, falling) using combined CSI and audio data. Multi-modal fusion outperforms CSI-only approaches, particularly for dynamic activities. Accuracy and F1 Score metrics are pending completion of the full structured dataset collection.

→ [Results](Results) for full details, performance metrics, and planned improvements.
