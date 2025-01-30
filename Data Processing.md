
To make CSI and audio data suitable for CNN input, both datasets undergo processing to create consistent, aligned feature representations.

- **CSI Data Processing:**
	
	- [[Amplitude-Phase Heatmap]]: By converting each subcarrier’s amplitude and phase into heatmaps, spatial features are derived that CNNs can interpret.
	
	- [[Temporal Smoothing]]: Filtering and smoothing techniques are applied to reduce noise and create clear patterns from subcarrier data.
	
	- [[CSI Feature Rescaling]]: CSI values are normalized to a standard range to facilitate model training and improve convergence.


- **Audio Data Processing:**
	
	- [[Mel-Spectrogram]]: Audio data is transformed into mel-spectrograms, which convert audio signals into 2D representations. Each spectrogram represents frequency power across time, highlighting sound patterns.
	
	- [[Windowing]]: To align with CSI frames, audio is divided into segments (or frames) corresponding to the duration of CSI capture intervals.
	
	- [[Normalization]]: Amplitude values in spectrograms are scaled to a standard range to ensure consistency.
	
	- [[Resampling]]: Resampling the audio data to match the frequency of the CSI data.
 