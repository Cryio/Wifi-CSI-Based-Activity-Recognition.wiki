### Definition
The ESP32 CSI toolkit is a set of tools designed for collecting Channel State Information (CSI) from ESP32 devices, specifically targeting Wi-Fi CSI data, to be used for applications like indoor localization and Human Activity Recognition (HAR).

### Features

**Data Collection & Transmission**: Supports efficient data collection of CSI measurements over Wi-Fi (802.11).

**Customizable Sampling**: Allows configuration of the frequency and type of CSI data collected (e.g., amplitude, phase).

**Time Synchronization**: Includes methods for timestamping and synchronizing CSI with other sensor data.

**Real-Time Streaming**: Supports real-time streaming of CSI data over the network for live analysis.


### Applications

**Human Activity Recognition (HAR)**: Using CSI variations to recognize activities like walking, sitting, and standing.

**Indoor Localization**: Employing CSI phase and amplitude changes for locating and tracking movements.

**Motion Detection**: Detects small motion variations and interference patterns through CSI.


### Setup and Configuration

**[[Flashing Firmware]]**: Guide on flashing firmware to ESP32 with pre-configured settings for CSI data capture.

**[[Data Format]]**: Details of how CSI data is structured in packets and methods to parse and store them.

**[[ESP32 Setup]]**: Instructions for setting up an ESP32 device to act as a CSI source.

