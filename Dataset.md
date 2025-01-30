
Dataset Collection for Human Activity Recognition (HAR) Using CSI and Audio Data
#### 1. Activity Definitions & Setup

Select Activities: Define specific activities to monitor (e.g., walking, sitting, standing, running). Ensure these activities vary enough to be distinguishable by the model.

**Environment Consistency:**

Use a consistent **indoor space** with minimal Wi-Fi interference, where all recordings take place.

Maintain a **fixed distance** between the Wi-Fi devices and the subject performing activities.

**Equipment Setup:** Configure Wi-Fi-enabled devices (e.g., ESP32) in a position with clear signal lines to the activity area. Record CSI and audio data simultaneously to capture the full spatial-temporal characteristics.

#### 2. Data Recording Procedure

**Timing & Segmentation:** Each activity is performed for a set duration (e.g., 5 minutes per activity). To ensure reproducibility, split the data into **fixed-length segments** (e.g., 1-second intervals), yielding multiple samples per activity.

**Recording CSI Data:**

Start capturing CSI packets with a pre-defined frequency. A typical sampling rate is **100 Hz**, capturing 100 CSI packets per second.

Parameters like RSSI, subcarrier amplitude, and phase values are recorded.


**Recording Audio Data:**

Audio is recorded at a sampling rate of **16 kHz to 44.1 kHz** to capture relevant acoustic details.

Align audio timestamps with CSI packets to maintain **synchronization**.

#### 3. Organize Data by Activity and Session

For each session, create folders structured by **activity label** (e.g., walking, running), and save each session as a separate sub-folder. This organization facilitates training data segmentation and simplifies data loading.

---

## Data Structure and Format

#### 1. CSI Data Format

**CSV Structure:**

CSI data is stored in CSV format, with each row representing one capture event:
``` bash

Timestamp, RSSI, Channel, Bandwidth, MCS, Amplitude_Subcarrier_1, ..., Amplitude_Subcarrier_N, Phase_Subcarrier_1, ..., Phase_Subcarrier_N
```
- Timestamp: Unix timestamp marking the capture time.

- RSSI: Signal strength, useful as an indicator of distance and environment characteristics.

- Channel & Bandwidth: Frequency and bandwidth information affecting CSI quality.

- Amplitude & Phase Data: Each subcarrier’s amplitude and phase measurements, useful for detecting spatial-temporal variations in Wi-Fi signals caused by activity.



#### 2. Audio Data Format

**WAV File Structure:**

Audio data is saved in WAV files. Each activity session corresponds to a unique audio file, with the sampling rate recorded in the metadata.

File naming convention aligns with CSI data, e.g., activity_timestamp.wav, to facilitate easy cross-referencing.



#### 3. Metadata

Environment Conditions: Store information about room layout, distance to Wi-Fi devices, and obstacles in a metadata.json file.

Capture Details: Include session duration, sampling rates, and device specifications to standardize data collection across different setups.



---

## Activity Labels

Each activity sample is assigned a unique label corresponding to the type of activity. Labels serve as ground truth for supervised model training.

**One-Hot Encoding:** Activities are encoded as vectors. For example, if there are three activities (walking, running, sitting):

Walking: [1, 0, 0]
Running: [0, 1, 0]
Sitting: [0, 0, 1]

Labeling During Capture: Labels are assigned in real-time, where each session begins with a specific activity. Ensure that activities are separated by short breaks to avoid data contamination.



---

## Data Augmentation

To increase the model’s robustness and improve generalization, data augmentation techniques are applied to both CSI and audio data.

#### 1. CSI Data Augmentation:

Noise Injection: Add small Gaussian noise to amplitude or phase values to mimic environmental variations:

$$
X' = X + \mathcal{N}(0, \sigma^2)
$$
Subcarrier Permutations: Randomly permute subcarrier data to introduce diversity without affecting overall activity patterns.


#### 2. Audio Data Augmentation:

Time Stretching: Alter the speed of audio data without affecting pitch. For example, stretching by 1.1x or 0.9x to simulate variations.

Pitch Shifting: Change the pitch up or down slightly to add variation.

Background Noise Addition: Add low-level white noise to audio samples, emulating real-world environments.


#### 3. Synchronized Augmentation:

Ensure that CSI and audio augmentations are synchronized (e.g., applying noise injection to both) to maintain the relationship between modalities.
