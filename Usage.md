
## Setup Instructions

Before starting the data capture process, you need to configure both your software and hardware environment.

#### 1. Install Dependencies

**ESP-IDF Setup:**

Install the ESP-IDF v4.3 framework for developing applications on ESP32 devices. Follow the official [ESP-IDF installation guide](https://docs.espressif.com/projects/esp-idf/en/release-v4.3/esp32/index.html), which details setting up the development environment for Windows, macOS, and Linux.

Configure the path to ESP-IDF using:
``` bash

. $HOME/esp/esp-idf/export.sh

```

**Python Libraries:**

Install the required Python libraries for data processing:

``` bash

pip install numpy pandas matplotlib scipy librosa

```

**CSI Toolkit:**

Clone the [ESP32 CSI Toolkit](https://github.com/StevenMHernandez/ESP32-CSI-Tool) and follow the README for setting up CSI data collection on the ESP32.

Ensure that `idf.py` is available in your environment to build and flash the firmware.



#### 2. Hardware Configuration

**ESP32 Device Setup:**

Flash the ESP32 device with the CSI firmware (using `idf.py` flash command).

Configure the **Wi-Fi SSID** and **password** in the firmware to connect the ESP32 to your local network.


**Wi-Fi Router Configuration:**

Ensure the router is set to **2.4 GHz** for compatibility with ESP32.

Enable monitor mode on your laptop or PC for passive data collection if necessary.


**Audio Recording Device:**

Use a microphone or audio recording setup to capture sound data in sync with CSI captures.



---

## Data Capture Execution

Once the environment is set up, the next step is to start capturing CSI and audio data for different activities.

#### 1. Running CSI Data Capture

Use the ESP32 CSI Toolkit’s built-in scripts to start capturing CSI data (or using custom made [[Scripts]]).

The output will be saved as a CSV file containing columns like Timestamp, RSSI, Subcarrier Amplitudes, and Phase.


#### 2. Running Audio Data Capture

Run a separate script to capture audio data using a microphone in sync with the CSI data capture:

Ensure that the timestamps of the audio file align with the CSI data for accurate synchronization.


#### 3. Synchronizing and Saving Data

After both captures are complete, use the timestamps to ensure the CSI and audio data are aligned. This can be done by calculating the offset between the start times of both captures.

Store the data in a structured format (e.g., `csi_timestamp.csv` and `audio_timestamp.wav`) with appropriate labels indicating the activity.


---

## Data Conversion and Preprocessing

Once raw CSI and audio data are collected, they need to be converted into a usable format for training a deep learning model, like a CNN.

#### 1. Preprocessing CSI Data

**Reshape CSI Data:**

Convert CSI data from CSV format into a 2D matrix of dimensions (subcarriers × time). Each subcarrier’s amplitude and phase values represent one dimension.

``` python
import pandas as pd
import numpy as np

# Load CSI CSV file
csi_data = pd.read_csv('csi_output.csv')

# Reshape into (time × subcarriers) format
csi_matrix = csi_data[['Amplitude_Subcarrier_1', 'Amplitude_Subcarrier_2', ..., 'Phase_Subcarrier_1', 'Phase_Subcarrier_2']].values

Generate Heatmaps:

Plot amplitude and phase values as heatmaps, which can be used as visual input to a CNN:


import matplotlib.pyplot as plt

plt.imshow(csi_matrix, aspect='auto', cmap='jet')
plt.colorbar()
plt.show()
```

#### 2. Preprocessing Audio Data

**Mel-Spectrogram Generation:**

Convert raw audio data into mel-spectrograms, a visual representation of sound that is effective for CNN-based models:

``` python
import librosa
import librosa.display

y, sr = librosa.load('audio_output.wav', sr=16000)
mel_spec = librosa.feature.melspectrogram(y, sr=sr, n_mels=128, fmax=8000)

# Display Mel-Spectrogram
librosa.display.specshow(librosa.power_to_db(mel_spec, ref=np.max), sr=sr, x_axis='time', y_axis='mel')
plt.colorbar(format='%+2.0f dB')
plt.show()

```

---

## Model Training and Testing

The final step involves training a 2D CNN using the preprocessed CSI and audio data.

#### 1. Training the Model

**Model Architecture:**

Design a 2D CNN model that takes the CSI heatmaps and mel-spectrograms as input. The architecture might include several convolutional layers followed by max-pooling and fully connected layers for classification.

#### 2. Model Training

Train the model with the synchronized CSI and audio data:

#### 3. Testing the Model

After training, test the model with new, unseen data:

*Use metrics like accuracy, precision, recall, and confusion matrix to evaluate model performance.*

