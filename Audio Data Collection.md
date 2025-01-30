
Audio data complements CSI data by adding sound-based context to the activity, which is particularly useful in activities that produce sound, such as footsteps or speech.

- **Recording Setup:**
	
	- Audio is recorded simultaneously with CSI data using a microphone connected to the system, ensuring accurate temporal alignment with CSI captures.
	
	- Sample Rate: Audio is captured at a sample rate chosen to align with CSI capture frequency, typically around 16 kHz to 44.1 kHz.


- **File Format:**
	
	- Audio is stored in WAV format for high-quality, uncompressed data.
	
	- Timestamping: Each audio file includes timestamps synchronized with CSI captures to facilitate multi-modal data fusion.


- **Preprocessing:**
	
	- Noise reduction and normalization are applied to improve signal clarity.
	
	- For deep learning, audio is later transformed into mel-spectrograms to create 2D feature maps that CNNs can interpret.



Refer to:

- [[Synchronization of Captures]]
- [[Mel-Spectrogram]]

