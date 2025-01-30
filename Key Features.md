

## Non-Intrusive Monitoring

Wi-Fi CSI data enables non-intrusive monitoring by using existing Wi-Fi signals to detect human activity. Unlike cameras, Wi-Fi signals don’t directly capture visual data, which helps protect privacy while still offering a robust means for monitoring movements and activity.

- #### How Wi-Fi Signals Enable Monitoring:
	
	- **CSI Measures:** CSI data measures signal changes due to interference caused by human movement. Each movement affects amplitude and phase information across subcarriers, allowing the system to infer motion and behavior without requiring a line of sight.
	
	- **Privacy-Friendly:** Since no video or image data is involved, Wi-Fi-based monitoring can be implemented in sensitive environments, such as hospitals, nursing homes, or workplaces, where privacy is paramount.


- #### Advantages Over Cameras:

	- **Privacy:** Unlike visual data, CSI doesn’t reveal identifiable features of individuals, making it ideal for use in privacy-sensitive areas.
	
	- **Environmental Flexibility:** Wi-Fi can work through walls, in low-light or obstructed areas, extending the monitoring capability beyond what cameras can offer.



## IoT Device Compatibility

This concept focuses on the feasibility of deploying HAR systems on affordable IoT devices like the ESP32 and Raspberry Pi 4, which can capture and process CSI data effectively.

- #### CSI-Capable Devices:
	
	- Devices such as ESP32 (using ESP-IDF and CSI Toolkits) and Raspberry Pi 4 support CSI data collection in real-time. These devices are affordable, widely available, and can connect to Wi-Fi networks to gather CSI data efficiently.
	
	- **Wi-Fi Chipset Requirements:** To capture CSI, devices must have chipsets that support CSI extraction. Some commonly supported chipsets include those from the ESP32 family, along with compatible adapters for Raspberry Pi. Data transmission formats are typically CSV or JSON for ease of processing.


- #### Hardware Requirements for Real-Time Collection:
	
	- A standard ESP32 or Raspberry Pi 4 can capture CSI in real-time, but more advanced processing (such as for deep learning) may require additional computational resources or could be offloaded to a server.
	
	- **Data Transmission:** Using the ESP32 CSI Toolkit, CSI data can be transmitted over a network or stored locally. For real-time applications, devices need stable Wi-Fi and minimal delay in data handling to maintain accuracy.



## Deep Learning Integration

Deep learning enables sophisticated activity recognition by transforming CSI data into formats that machine learning models can interpret, such as heatmaps and mel-spectrograms.

- #### Preparing CSI Data for Deep Learning:
	
	- *Amplitude and Phase Heatmaps:* By creating heatmaps of the amplitude and phase for each subcarrier, we can visualize changes caused by movement patterns. These heatmaps provide spatial features that convolutional neural networks (CNNs) can process, allowing the network to learn distinct patterns for different activities.
	
	- **Mel-Spectrograms for Audio:** When audio data is also captured, transforming it into mel-spectrograms creates features that, combined with CSI data, enhance the model’s ability to recognize activities involving sound (e.g., clapping or walking sounds).
	

- #### Training and Classification:
	
	- These features are then fed into CNNs, or other deep learning models, which learn to classify activities based on the unique patterns in the CSI and audio data. This integration of CSI with deep learning models significantly improves recognition accuracy and adaptability to new activities.
	


## Multi-Modal Data Fusion

Incorporating multi-modal data fusion improves recognition accuracy by combining CSI data with additional sensory input, such as audio data, enabling more comprehensive activity detection.

- #### Combining Audio and CSI:
	
	- Audio data, when processed into mel-spectrograms, complements CSI data by adding an extra layer of contextual information, especially for activities that generate sound. For example, footsteps or speech can be distinguished more accurately when both audio and Wi-Fi signal changes are analyzed together.
	
	- **Data Fusion Process:** Data from both sources (CSI and audio) are synchronized, normalized, and then processed through fusion techniques, such as early fusion (concatenating features before the model) or late fusion (combining outputs from separate models). This approach enriches the feature set available to the model.


- #### Impact on Classification Performance:
	
	- Multi-modal fusion enables the HAR system to account for a wider range of activity cues, thereby improving classification accuracy and robustness against noise. Activities that may be challenging to detect using only CSI data (e.g., distinguishing between different types of physical movements) become clearer when complemented by audio cues.
	
	- **Enhanced Robustness:** Combining modalities helps mitigate the limitations of each individual data type, making the system more resilient in varied environments.


---

**Summary of Integration in the HAR System**

These components collectively enhance the capability of a Wi-Fi CSI-based HAR system to provide accurate, privacy-sensitive, and real-time activity monitoring:

**Non-Intrusive Monitoring** provides a privacy-focused foundation.

**IoT Device Compatibility** ensures the system can be deployed cost-effectively and in various settings.

**Deep Learning Integration transforms** CSI data into meaningful features for activity classification.

**Multi-Modal Data Fusion** improves robustness and accuracy, capturing a broader range of activities and environmental contexts.

