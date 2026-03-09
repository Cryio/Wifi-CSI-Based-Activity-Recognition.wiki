# Software Installation

This page covers setting up the Python environment and all dependencies needed to run the full pipeline.

---

## Python Version

Python **3.8 or higher** is required. Python 3.10 is recommended.

Verify your version:

```bash
python3 --version
```

---

## Setting Up a Virtual Environment (Recommended)

```bash
cd Wifi-CSI-Based-Activity-Recognition-main
python3 -m venv venv
source venv/bin/activate       # Linux / macOS
# or on Windows:
venv\Scripts\activate
```

---

## Installing Dependencies

There are two `requirements` files in the project:

### Root `requirments.txt` (minimal — serial capture only)

```
pyaudio
pyserial
```

Install with:

```bash
pip install -r requirments.txt
```

> Note: `pyaudio` requires `portaudio` to be installed at the system level first.

### `data_capture/requirements.txt` (full pipeline)

```
numpy
pandas
matplotlib
librosa
scipy
tensorflow
pyaudio
Pillow
scikit-learn
```

Install with:

```bash
pip install -r data_capture/requirements.txt
```

### Additional dependencies for the Transformer model (`data_capture/model.py`)

The primary model uses PyTorch, which is **not** listed in the requirements files. Install it separately:

```bash
# CPU only
pip install torch torchaudio

# With CUDA GPU support (replace cu121 with your CUDA version)
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu121
```

Also install `soundfile` for WAV loading in the Transformer training pipeline:

```bash
pip install soundfile
```

---

## System-Level Dependencies

### PortAudio (required by PyAudio)

**Ubuntu / Debian / Raspberry Pi OS:**
```bash
sudo apt update
sudo apt install portaudio19-dev python3-pyaudio
```

**Arch Linux:**
```bash
sudo pacman -S portaudio
```

**macOS:**
```bash
brew install portaudio
```

### libsndfile (required by soundfile / librosa)

**Ubuntu / Debian:**
```bash
sudo apt install libsndfile1
```

---

## Full Install Sequence (Ubuntu/Debian/RPi OS)

```bash
# System deps
sudo apt update
sudo apt install -y portaudio19-dev libsndfile1 python3-pip python3-venv git

# Clone and enter project
git clone https://github.com/Cryio/Wifi-CSI-Based-Activity-Recognition.git
cd Wifi-CSI-Based-Activity-Recognition

# Create virtualenv
python3 -m venv venv
source venv/bin/activate

# Install Python packages
pip install --upgrade pip
pip install -r data_capture/requirements.txt
pip install torch torchaudio soundfile

# Add user to dialout group for serial access
sudo usermod -aG dialout $USER
# Log out and back in for this to take effect
```

---

## Verify Installation

Run a quick check to make sure the core imports work:

```bash
python3 - <<'EOF'
import numpy, pandas, matplotlib, librosa, scipy, sklearn, PIL, serial, pyaudio
print("All pipeline dependencies OK")
import torch
print(f"PyTorch {torch.__version__}, CUDA available: {torch.cuda.is_available()}")
import tensorflow as tf
print(f"TensorFlow {tf.__version__}")
EOF
```

---

## ESP-IDF (for Flashing the ESP32)

To flash the CSI firmware onto the ESP32:

**Windows:** Run the included installer:
```
esp-idf-tools-setup-online-2.24.exe
```

**Linux/macOS:**
```bash
git clone --recursive https://github.com/espressif/esp-idf.git ~/esp/esp-idf
cd ~/esp/esp-idf
./install.sh esp32
. ./export.sh
```

After installation, follow the [Hardware Setup](Hardware-Setup) page to flash the CSI example firmware.

---

## VS Code Extensions

The VS Code ESP-IDF extension is included in the repo:

```
SVM and CNN models/esp-idf-extension-1.7.0.vsix
```

Install it via:

```
Ctrl+Shift+P → "Extensions: Install from VSIX..."
```

Useful extensions:
- **ESP-IDF** — flash, monitor, menuconfig from within VS Code
- **Python** — Pylance language server
- **Jupyter** — for `window_analysis.ipynb` and `wifi-csi.ipynb`
