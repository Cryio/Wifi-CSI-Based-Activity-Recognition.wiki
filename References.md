# References

Academic papers, tools, and resources that informed the design and implementation of this project.

---

## Project Publication

1. **Rai, M. et al.** — *BeatWave: WiFi CSI-Based Human Activity Recognition with Multi-Modal Audio Correlation* (Submission M-2633)
   [m2633-rai final.pdf](m2633-rai final.pdf)
   The primary paper describing this project's methodology, architecture, and results.

---

## Primary References

### CSI-Based Human Activity Recognition

1. **Wang, W. et al.** — *"Understanding and Modeling of WiFi Signal Based Human Activity Recognition"* (2015)
   `Refrences/wang2015.pdf`
   Foundational work on CSI-based HAR using amplitude and phase features.

2. **Wang, W. et al.** — *"Device-Free Human Activity Recognition Based on CSI in 5GHz WiFi Networks"* (2017)
   `Refrences/wang2017.pdf`
   Extended work on device-free recognition in 5 GHz bands.

3. **Anonymous** — *"A CSI-Based Human Activity Recognition Using Deep Learning"*
   `Refrences/A CSI-Based Human Activity Recognition Using Deep Learning.pdf`
   Direct inspiration for the deep learning architecture used in this project.

4. **Anonymous** — *"Human Activity Recognition Method Using Convolutional Neural Network with NLSTM from WiFi CSI"*
   `Refrences/Human Activity Recognition Method Using Convolutional Neural Network with NLSTM from WiFi CSI.pdf`
   CNN+LSTM hybrid approach for CSI-based HAR.

5. **Anonymous** — *"WiFi CSI Based Passive Human Activity Recognition Using Attention Based BLSTM"*
   `Refrences/WiFi CSI Based Passive Human Activity Recognition Using Attention Based BLSTM.pdf`
   Bidirectional LSTM with attention for passive (no transmitter on person) HAR.

6. **Anonymous** — *"WiFi CSI-Based Human Activity Recognition Using Deep Recurrent Neural Network"*
   `Refrences/WiFi CSI-Based Human Activity Recognition Using Deep Recurrent Neural Network..pdf`
   RNN-based approach to sequential CSI feature learning.

7. **Anonymous** — *"A Framework for Human Activity Recognition Based on WiFi CSI Signal Enhancement"*
   `Refrences/A Framework for Human Activity Recognition Based on WiFi CSI Signal Enhancement.pdf`
   Signal preprocessing pipeline for cleaner CSI inputs.

8. **Anonymous** — *"Privacy-Preserving Human Activity Recognition"*
   `Refrences/Privacy-Preserving Human Activity Recognition.pdf`
   HAR without cameras, addressing GDPR and privacy constraints.

9. **Anonymous** — *"WiDriver: Driver Activity Recognition System Based on WiFi CSI"*
   `Refrences/WiDriver Driver Activity Recognition System Based on WiFi CSI.pdf`
   Specialized driver-activity application of CSI-based HAR.

---

### Audio Processing and Deep Learning

10. **van den Oord, A. et al.** — *"WaveNet: A Generative Model for Raw Audio"* (DeepMind, 2016)
    `Refrences/WAVENET_A_GENERATIVE_MODEL_FOR_RAW_AUDIO.pdf`
    Architecture inspiration for the WaveNet-based audio generation branch.

11. **Purwins, H. et al.** — *"Deep Learning for Audio Signal Processing"*
    `Refrences/Deep Learning for Audio Signal Processing.pdf`
    Survey of deep learning techniques for audio feature extraction.

12. **Anonymous** — *"MelNet: A Generative Model for Audio in the Frequency Domain"*
    `Refrences/1394_melnet_a_generative_model_for_.pdf`
    Mel-frequency domain generation approach.

13. **Anonymous** — *"Audio Signal Representations for Indexing in the Transform Domain"*
    `Refrences/Audio signal representations for indexing in the transform domain.pdf`
    STFT and mel-spectrogram representations for audio indexing.

14. **Anonymous** — *"Deep Learning for Audio Signal Processing"*
    `Refrences/waspaa09.pdf`
    WASPAA 2009 workshop paper on audio processing.

---

### Tabla and Percussion Research

15. **S. Gupta et al.** — *"Discovery of Syllabic Percussion Patterns in Tabla Solo Recordings"*, ISMIR 2015
    [http://hdl.handle.net/10230/25697](http://hdl.handle.net/10230/25697)
    Rhythmic pattern discovery in tabla recordings — explores CSI-like time-frequency methods in audio.

---

### Wireless Communication and Security

16. **Anonymous** — *"Secured Audio Signal Transmission in 5G"*
    `Refrences/Secured_Audio_Signal_Transmission_in_5G.pdf`
    Secure signal transmission context for wireless sensing.

17. **Anonymous** — *"Blind Audio Watermarking in Transform Domain Based on SVD and Exponential-log Operations"*
    `Refrences/Blind Audio Watermarking in Transform Domin Based on Singular Value Decomposition and Exponential-log Operations.pdf`
    Watermarking/signal integrity background.

18. **Anonymous** — *"IEEE TBE 1989"*
    `Refrences/IEEE-TBE-1989.pdf`
    Historical IEEE baseline paper.

---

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

---

### Conference Papers (COMSNETS 2024)

See `Refrences/comsnets2024 (1).pdf` for the COMSNETS 2024 paper(s) relevant to this project's methodology.

Also see `Refrences/s41598-019-55599-5.pdf` and `Refrences/s40601-013-0009-x.pdf` for additional peer-reviewed references on wearable-free HAR systems.

---

→ [Back to Home](Home)
