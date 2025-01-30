
Synchronization is crucial for ensuring that each CSI frame aligns accurately with the corresponding audio frame, enabling effective multi-modal analysis.

- **Timestamp Matching:**
	
	- Common Timestamps: Both CSI and audio data are timestamped, enabling alignment by matching frames with identical or nearest timestamps.
	
	- Interpolation: If timestamp alignment isn’t exact, interpolation techniques can be applied to align data frames, especially for variations in CSI and audio capture rates.


- **Data Fusion Techniques:**
	
	- Early Fusion: CSI and audio data are combined at the feature level before CNN input, where features are concatenated to form a single input.
	
	- Late Fusion: CSI and audio data are processed separately, and the CNN’s outputs are combined to produce final classifications.
	
