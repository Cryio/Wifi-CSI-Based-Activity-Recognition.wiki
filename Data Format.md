### Definition

The Data Format section explains how Channel State Information (CSI) data is structured in packets and provides methods for parsing and storing them.


### Structure of CSI Packets

#### CSI Packet Contents:

**Metadata**: Each packet contains metadata including Timestamp, RSSI (Received Signal Strength Indicator), Signal Mode, Channel Bandwidth, and MCS (Modulation Coding Scheme).

**Amplitude & Phase Data**: CSI data includes amplitude and phase information per subcarrier, providing details about the signal's travel path and potential interference.


#### Parsing CSI Data

**Extracting Raw CSI**: The raw CSI data is stored in JSON or CSV format for easy parsing.

**Amplitude Calculation**: Amplitude is calculated as $$sqrt(I^2 + Q^2)$$ where `I` and `Q` represent in-phase and quadrature components.

**Phase Calculation**: Phase can be extracted by calculating $$atan2(Q, I)$$ to understand the signal's phase shift.


#### File Format for Storage

**1. CSV Format**

In a CSV format, each row represents a CSI capture event, with standardized fields for each measurement. The format might look like this:
```bash

Timestamp, RSSI, Channel, Bandwidth, MCS, Amplitude_Subcarrier_1, Amplitude_Subcarrier_2, ..., Phase_Subcarrier_1, Phase_Subcarrier_2, ...
```

Columns Explained:

- Timestamp: The exact time of the CSI capture event.

- RSSI: Received Signal Strength Indicator, giving an idea of signal strength.

- Channel: The Wi-Fi channel number where the data was captured.

- Bandwidth: Bandwidth in MHz (e.g., 20 MHz, 40 MHz).

- MCS: Modulation and Coding Scheme, indicating transmission rates.

- Amplitude_Subcarrier_X: Amplitude data for each subcarrier (starting from 1).

- Phase_Subcarrier_X: Phase data for each subcarrier, correlating with the amplitude data.
  

Each subcarrier column will have its amplitude and phase for detailed analysis. For example:

`1632575235, -55, 6, 20, 2, 0.17, 0.18, ..., 0.05, -0.02, ...`

CSV is a flat structure, making it easy to load using libraries like Pandas in Python. Here's how you can parse and handle the CSI data in CSV format:

Example Code (Python + Pandas)
```python
timestamps = df["Timestamp"]
rssi_values = df["RSSI"]

# Accessing amplitude and phase for each subcarrier
subcarrier_amplitudes = df.filter(regex="Amplitude_Subcarrier")
subcarrier_phases = df.filter(regex="Phase_Subcarrier")

# Example: Iterate through rows
for index, row in df.iterrows():
    timestamp = row["Timestamp"]
    amplitude_sub1 = row["Amplitude_Subcarrier_1"]
    phase_sub1 = row["Phase_Subcarrier_1"]
    print(f"Timestamp: {timestamp}, Amplitude (Subcarrier 1): {amplitude_sub1}, Phase (Subcarrier 1): {phase_sub1}")
```
**Regex Filtering**: The `.filter(regex="Amplitude_Subcarrier")` command in Pandas allows you to quickly access all amplitude columns for each subcarrier without specifying each column name.

**Iterating Through Rows**: Using `df.iterrows()` to process each row individually if needed.


Related Links:
	[atan2](https://en.wikipedia.org/wiki/Atan2)
	