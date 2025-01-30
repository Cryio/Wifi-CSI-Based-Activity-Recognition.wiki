
The first step in the HAR system is to collect CSI data from Wi-Fi signals, capturing changes caused by human movement.

- **Hardware Setup:**
	
	- CSI data is typically captured using Wi-Fi-enabled devices like ESP32 or Raspberry Pi 4 with compatible CSI-capable Wi-Fi chipsets.
	
	- Devices are configured to operate in a non-intrusive monitoring mode, capturing CSI data without requiring active participation from individuals.
	

- **Parameters Captured:**
	
	- Timestamp: Records the exact time of each CSI packet capture.
	
	- RSSI (Received Signal Strength Indicator): Reflects the signal strength, impacted by the physical environment and movement.
	
	- Channel and Bandwidth: Information about the Wi-Fi channel and bandwidth in use.
	
	- MCS (Modulation and Coding Scheme): Represents the modulation used, affecting data rate and signal quality.
	
	- Subcarrier Amplitude and Phase: CSI packets include the amplitude and phase for each subcarrier, revealing signal changes that correlate with movement patterns.


- **Data Storage:**
	
	- Data can be saved in CSV format, where each row is a capture event. JSON format is used when nested data (e.g., multiple subcarriers with timestamps) is required.
	
