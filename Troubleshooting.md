# Troubleshooting

Common problems and their solutions.

---

## Serial / ESP32 Issues

### `serial.SerialException: [Errno 13] Permission denied: '/dev/ttyUSB0'`

Your user doesn't have permission to access the serial port.

```bash
sudo usermod -aG dialout $USER
```

Then **log out and back in**. Verify: `groups $USER` should include `dialout`.

---

### `/dev/ttyUSB0` does not exist

- Check USB connection: `lsusb` — the ESP32 USB chip should appear
- Try a different USB cable (many cables are charge-only with no data lines)
- Try a different USB port
- Check `dmesg | tail -20` immediately after plugging in

If the device shows in `lsusb` but not in `/dev/`:

```bash
sudo modprobe cp210x   # or ch341, ftdi_sio — depending on your chip
```

See [Detecting ESP32 on Linux](Detecting-ESP32-on-Linux) for full details.

---

### CSI CSV file is empty or contains no `CSI_DATA` rows

- The ESP32 may not have CSI firmware flashed — verify using a serial monitor that `CSI_DATA,…` lines are being printed
- Check the baud rate: the project uses `1,000,000` (1 Mbaud). Using 115200 will produce garbled output
- Check that `record_both.py` is filtering for `"CSI_DATA"` in the line — if the firmware format changed, you may need to update this filter string

---

### `record_both.py` exits immediately with no data

- Confirm serial line: open a terminal and run `picocom -b 1000000 /dev/ttyUSB0` — you should see CSI_DATA lines scrolling
- Check the `DURATION` constant in `record_both.py` — default is 10 seconds
- Ensure no other process has the serial port open (close any serial monitor before running the script)

---

## Python / Dependency Issues

### `ModuleNotFoundError: No module named 'pyaudio'`

PyAudio requires PortAudio installed at the OS level:

```bash
sudo apt install portaudio19-dev
pip install pyaudio
```

---

### `ModuleNotFoundError: No module named 'torch'`

PyTorch is not listed in `requirements.txt`. Install it separately:

```bash
pip install torch torchaudio
```

---

### `ModuleNotFoundError: No module named 'soundfile'`

```bash
pip install soundfile
sudo apt install libsndfile1   # Linux
```

---

### `OSError: sndfile library not found`

```bash
sudo apt install libsndfile1
```

---

### `tensorflow` import fails on Raspberry Pi

TensorFlow does not support 32-bit ARM (`armhf`). On a Raspberry Pi, use the 64-bit OS (aarch64).

Alternatively, use `tflite-runtime` for inference-only:

```bash
pip install tflite-runtime
```

---

## Data Processing Issues

### `csi_to_matrix.py` produces empty output files

- The `CSI_Data` column (index 24) may be empty if no valid CSI packets were captured
- Check the raw CSI CSV: open it in a text editor or run `head -5 csi/csi_data_*.csv`
- Confirm the column format is `[real1 imag1 real2 imag2 ...]`

---

### `select_top_subcarriers.py` skips all files

```
Skipping <file>: insufficient samples (N < 20)
```

The session has fewer than 20 packets — the capture was likely too short or the serial connection dropped. Re-capture a full 10-second session.

---

### `debug_pairs.py` reports all files as unmatched

- Timestamps in CSI and audio filenames may not match — check that you ran `record_both.py` (which synchronizes timestamps) rather than capturing CSI and audio separately
- If using `audio_capture.py` independently, timestamps will differ from CSI files

---

### `cross-correlation.py` produces flat/zero correlation plots

- This is expected for sessions with no real activity — static environments produce no variation in the audio–CSI relationship
- Ensure subjects were actively moving during the 10-second capture window

---

## Model / Training Issues

### `CUDA out of memory`

Reduce batch size and/or chunk size in `model.py`:

```python
BATCH_SIZE = 2    # (down from 6)
CHUNK_SIZE = 2048  # (down from 4096)
```

---

### Training loss does not decrease (stuck early)

- Check that CSI and audio files are correctly paired — mismatched pairs confuse the model
- Try reducing the learning rate: `LEARNING_RATE = 5e-5`
- Verify that the input CSI files have 8 subcarrier columns (if using top-8 filtering output)

---

### `RuntimeError: stack expects each tensor to be equal size`

CSI files have inconsistent numbers of subcarrier columns. This happens when:
- Some files are from before top-8 selection and some are after
- The filter step produced different numbers of active subcarriers

Solution: run all files through `select_top_subcarriers.py` (which always outputs exactly 8) and ensure the model reads from `csi/top_csi_filtered/`.

---

### `inference.py` raises `num_csi_features mismatch`

```python
# In inference.py, update this to match your actual column count:
num_csi_features = 8   # For top-8 filtered files
```

---

### `best_csi2audio.pth` not found

The model file is only created after at least one epoch of `model.py` completes. Run training first:

```bash
python3 data_capture/model.py
```

---

## Git Issues

### `fatal: refusing to merge unrelated histories`

This occurs when linking a local repo to a GitHub remote that has its own commit history.

```bash
git fetch origin
git reset --hard origin/main   # Replaces local with remote (data loss if you have uncommitted work)
```

Or to keep local changes in a branch first:

```bash
git checkout -b local-backup
git checkout main
git reset --hard origin/main
```

---

## Raspberry Pi / nexmon Issues

### `dpkg: error: --configure: error processing package`

This is described in `Data log/Issue with i386 (15-01-24).txt`. The RPi OS image may be built for `i386` (x86) rather than `armhf`. Check:

```bash
uname -m   # Should be: armv7l or aarch64, not i686
dpkg --print-architecture   # Should be: armhf or arm64
```

If running in a VM, the architecture may not match. Use a native ARM image.

---

### nexmon kernel downgrade fails

Requires the Raspberry Pi to be on kernel `5.4.83` (package `1.20210108-1`). See `Data log/Downgrade Commands.txt` for the exact `.deb` download URLs and `dpkg` commands.

> **Note:** The nexmon CSI approach (RPi as receiver) is not used in the current pipeline. The current pipeline uses the ESP32 over serial.
