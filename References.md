# References

Academic papers, tools, and resources that informed the design and implementation of this project.

## This Project's Paper

**Rai, M. et al.** — *BeatWave: WiFi CSI-Based Human Activity Recognition with Multi-Modal Audio Correlation* (COMSNETS 2024, Submission M-2633)
[Download PDF](https://github.com/Cryio/Wifi-CSI-Based-Activity-Recognition/raw/main/m2633-rai%20final.pdf)

## Primary References

### CSI-Based Human Activity Recognition

1. **Wang, W. et al.** — *"Understanding and Modeling of WiFi Signal Based Human Activity Recognition"* (2015)
   Foundational work on CSI-based HAR using amplitude and phase features.

2. **Wang, W. et al.** — *"Device-Free Human Activity Recognition Based on CSI in 5GHz WiFi Networks"* (2017)
   Extended work on device-free recognition in 5 GHz bands.

3. **Anonymous** — *"A CSI-Based Human Activity Recognition Using Deep Learning"*
   Direct inspiration for the deep learning architecture used in this project.

4. **Anonymous** — *"Human Activity Recognition Method Using Convolutional Neural Network with NLSTM from WiFi CSI"*
   CNN+LSTM hybrid approach for CSI-based HAR.

5. **Anonymous** — *"WiFi CSI Based Passive Human Activity Recognition Using Attention Based BLSTM"*
   Bidirectional LSTM with attention for passive (no transmitter on person) HAR.

6. **Anonymous** — *"WiFi CSI-Based Human Activity Recognition Using Deep Recurrent Neural Network"*
   RNN-based approach to sequential CSI feature learning.

7. **Anonymous** — *"A Framework for Human Activity Recognition Based on WiFi CSI Signal Enhancement"*
   Signal preprocessing pipeline for cleaner CSI inputs.

8. **Anonymous** — *"Privacy-Preserving Human Activity Recognition"*
   HAR without cameras, addressing GDPR and privacy constraints.

9. **Anonymous** — *"WiDriver: Driver Activity Recognition System Based on WiFi CSI"*
   Specialized driver-activity application of CSI-based HAR.

### Audio Processing and Deep Learning

10. **van den Oord, A. et al.** — *"WaveNet: A Generative Model for Raw Audio"* (DeepMind, 2016)
    Architecture inspiration for the WaveNet-based audio generation branch.

11. **Purwins, H. et al.** — *"Deep Learning for Audio Signal Processing"*
    Survey of deep learning techniques for audio feature extraction.

12. **Anonymous** — *"MelNet: A Generative Model for Audio in the Frequency Domain"*
    Mel-frequency domain generation approach.

13. **Anonymous** — *"Audio Signal Representations for Indexing in the Transform Domain"*
    STFT and mel-spectrogram representations for audio indexing.

14. **Anonymous** — *"Deep Learning for Audio Signal Processing"*
    WASPAA 2009 workshop paper on audio processing.

### Tabla and Percussion Research

15. **S. Gupta et al.** — *"Discovery of Syllabic Percussion Patterns in Tabla Solo Recordings"*, ISMIR 2015
    [http://hdl.handle.net/10230/25697](http://hdl.handle.net/10230/25697)
    Rhythmic pattern discovery in tabla recordings — explores CSI-like time-frequency methods in audio.

### Wireless Communication and Security

16. **Anonymous** — *"Secured Audio Signal Transmission in 5G"*
    Secure signal transmission context for wireless sensing.

17. **Anonymous** — *"Blind Audio Watermarking in Transform Domain Based on SVD and Exponential-log Operations"*
    Watermarking/signal integrity background.

18. **Anonymous** — *"IEEE TBE 1989"*
    Historical IEEE baseline paper.

### Tools and Libraries

| Tool | Use | Link |
|------|-----|------|
| **ESP32 CSI Toolkit** | CSI firmware flashing and data collection | [StevenMHernandez/ESP32-CSI-Tool](https://github.com/StevenMHernandez/esp32-csi-tool) |
| **ESP-IDF v4.3** | ESP32 development framework | [docs.espressif.com](https://docs.espressif.com/projects/esp-idf/en/v4.3/esp32/index.html) |
| **ESP32 DevKit** | Hardware pinout and specifications | [esp32-devkit.pdf](esp32-devkit.pdf) |
| **PyTorch** | Transformer + WGAN-GP training | [pytorch.org](https://pytorch.org) |
| **TensorFlow/Keras** | 2D CNN training | [tensorflow.org](https://www.tensorflow.org) |
| **librosa** | Audio loading, mel-spectrogram, pitch shift | [librosa.org](https://librosa.org) |
| **SciPy** | Bandpass filtering for CSI | [scipy.org](https://www.scipy.org) |
| **scikit-learn** | Preprocessing, metrics, cross-validation | [scikit-learn.org](https://scikit-learn.org) |

### Conference Papers

See references 1–9 above for COMSNETS 2024 and other peer-reviewed references on wearable-free HAR systems.

→ [Back to Home](Home)
