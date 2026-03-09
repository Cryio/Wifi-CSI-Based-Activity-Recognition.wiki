# Data Collection

Capture sessions produce two time-aligned files: a CSI CSV from the ESP32 and a WAV from the microphone. Both share an identical timestamp in their filename, which the rest of the pipeline uses to pair them.

---

## Overview

Data collection produces two synchronized files per session:

| Output | Location | Contains |
|--------|---------|----------|
| `csi_data_<timestamp>.csv` | `data_capture/csi/` | Raw ESP32 CSI values, RSSI, channel info |
| `audio_<timestamp>.wav` | `data_capture/audio/` | 10-second mono WAV at 44,100 Hz |

Both files share an identical timestamp in their filename, which the pipeline uses to pair them later.

---

## Prerequisites

- ESP32 is flashed with CSI firmware and connected via USB (see [Hardware Setup](Hardware-Setup))
- Serial port is available at `/dev/ttyUSB0` (see [Detecting ESP32 on Linux](Detecting-ESP32-on-Linux))
- Your user is in the `dialout` group
- Python environment is set up with `pyaudio` and `pyserial` installed (see [Software Installation](Software-Installation))

---

## Running a Capture Session

### Option 1 — Full Pipeline (Recommended)

`run.py` runs the entire pipeline end-to-end: capture → process → visualize → correlate.

```bash
cd data_capture
python3 run.py
```

This runs in sequence:
1. `record_both.py` — captures CSI + audio for 10 seconds
2. `wav_to_matrix.py` — converts WAV to CSV matrix
3. `csi_to_matrix.py` — converts CSI to amplitude/phase/combined matrices
4. `audio_plot.py` — generates audio spectrograms
5. `csi_plot.py` — generates CSI heatmaps
6. `cross-correlation.py` — computes CSI–audio cross-correlation

### Option 2 — Capture Only

To just capture without processing:

```bash
cd data_capture
python3 record_both.py
```

This records for exactly **10 seconds**, then saves the files and exits.

### Option 3 — Shell Script

```bash
cd data_capture
bash run_record_both.sh
```

---

## What Happens During Capture

`record_both.py` starts two threads simultaneously:

```
Thread 1: CSICapture
  └── Opens /dev/ttyUSB0 at 1,000,000 baud
  └── Reads lines containing "CSI_DATA"
  └── Parses 26 fields + timestamp
  └── Writes to csi/csi_data_<timestamp>.csv

Thread 2 (main): AudioCapture
  └── Opens PyAudio stream (44100 Hz, mono, 16-bit, 1024-frame chunks)
  └── Records for 10 seconds
  └── Saves to audio/audio_<timestamp>.wav
```

Both threads use a shared timestamp generated at the start of the session to ensure filenames match.

---

## Output File Format

### CSI CSV (`csi_data_<timestamp>.csv`)

One row per CSI packet received from the ESP32. Columns:

| Index | Column | Description |
|-------|--------|-------------|
| 0 | PA | Packet type |
| 1 | MAC | Source MAC address |
| 2 | RSSI | Signal strength (dBm) |
| 3 | Rate | Data rate |
| 4 | Sig_Mode | Signal mode (11n vs legacy) |
| 5 | MCS | Modulation and coding scheme |
| 6 | Bandwidth | 20 MHz or 40 MHz |
| 7–12 | Smoothing … SGI | PHY layer flags |
| 13 | Noise_Floor | Noise floor (dBm) |
| 14 | AMPDU_CNT | Aggregated frame count |
| 15 | Channel | WiFi channel number |
| 16 | Secondary_Channel | Secondary channel offset |
| 17 | Local_Timestamp | ESP32 internal timestamp (µs) |
| 18 | Ant | Antenna index |
| 19 | Sig_Len | Signal field length |
| 20 | RX_State | Receive state flags |
| 21 | Real_Time_Set | Whether real-time clock is set |
| 22 | Real_Timestamp | Wall-clock timestamp |
| 23 | Len | Number of CSI data values |
| 24 | CSI_Data | Raw CSI: `[real1 imag1 real2 imag2 ...]` |
| 25 | Timestamp | Host-side capture timestamp |

### Audio WAV (`audio_<timestamp>.wav`)

- Sample rate: 44,100 Hz
- Channels: 1 (mono)
- Bit depth: 16-bit PCM
- Duration: 10 seconds

---

## Capture Configuration

All configuration is at the top of `record_both.py`:

```python
SERIAL_PORT = '/dev/ttyUSB0'   # Change if your device is at a different path
BAUD_RATE = 1000000            # Must match ESP32 firmware
DURATION = 10                  # Recording duration in seconds
CSI_DIR = 'csi/'
AUDIO_DIR = 'audio/'
```

Change `SERIAL_PORT` if your ESP32 appears at `/dev/ttyUSB1`, `/dev/ttyACM0`, etc.

---

## Capturing Audio Separately

To record audio independently (without CSI), use `audio_capture.py`:

```bash
python3 audio_capture.py
```

This saves WAV files to `data_capture/audio/` and logs timestamps to `data_capture/timestamps.csv`.

---

## Dataset Structure Over Time

The project has accumulated data across multiple sessions:

| Folder | Date range | Sessions |
|--------|-----------|---------|
| `data_capture/csi/` | Aug 2024 – May 2025 | 75+ CSV files |
| `data_capture/audio/` | Aug 2024 – May 2025 | 71+ WAV files |

Earlier snapshots of the pipeline are preserved in:
- `data_capture_24⁄08⁄2024/`
- `data_capture_03⁄10⁄2024/`
- `data_capture_27⁄10⁄2024/`

---

## Tips for Good Data Quality

- **Reduce interference:** Capture in a room with minimal other WiFi activity.
- **Consistent placement:** Keep the ESP32 in the same position across sessions to make data comparable.
- **Label your sessions:** Consider adding activity labels to the filename or a sidecar metadata file before processing.
- **Multiple captures per activity:** Run several 10-second sessions per activity type to build a robust dataset.
- **Check dmesg:** If the CSI file is empty or very small, the serial port may have dropped. Run `dmesg | tail -20` to check for USB errors.
