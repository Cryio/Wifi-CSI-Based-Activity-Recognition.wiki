# Results

This page documents the current performance findings, evaluation metrics, known challenges, and planned improvements for the WiFi-CSI HAR system.

---

## Current Findings

### Initial Results

After training the CNN model on combined CSI and audio data, the initial activity classification performance is:

| Metric | Value |
|--------|-------|
| Overall Accuracy | TBD (results pending full dataset) |
| Average F1 Score | TBD |

**Class-wise performance:**

| Activity | Accuracy |
|----------|----------|
| Walking | TBD |
| Running | TBD |
| Sitting | TBD |
| Standing | TBD |
| Falling | TBD |

> **Note:** Results are pending completion of the full structured dataset collection. Placeholder values will be replaced once test set evaluation is complete.

### Performance Insights

- **Multi-modal fusion outperforms CSI-only** — combining CSI amplitude/phase features with audio mel-spectrograms provides better classification, especially for dynamic activities (walking, falling)
- **Top-8 subcarrier selection** reduces feature dimensionality while retaining the most informative signal components
- **WGAN-GP data augmentation** expands the training set and improves generalization to unseen environments

---

## Performance Metrics

### Accuracy

$$\text{Accuracy} = \frac{\text{Number of correct predictions}}{\text{Total number of samples}} \times 100\%$$

### Precision

$$\text{Precision} = \frac{TP}{TP + FP}$$

### Recall

$$\text{Recall} = \frac{TP}{TP + FN}$$

### F1 Score

$$\text{F1 Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

### Confusion Matrix

A confusion matrix shows the breakdown of true positives, false positives, true negatives, and false negatives for each activity class. It is particularly useful for identifying which activity pairs are most often confused.

```python
from sklearn.metrics import confusion_matrix, classification_report
import seaborn as sns
import matplotlib.pyplot as plt

cm = confusion_matrix(y_true, y_pred)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
            xticklabels=class_names, yticklabels=class_names)
plt.xlabel("Predicted")
plt.ylabel("True")
plt.title("Confusion Matrix")
plt.tight_layout()
plt.savefig("confusion_matrix.png", dpi=150)
```

### Model Comparison

<div align="center">
  <img src="https://raw.githubusercontent.com/Cryio/Wifi-CSI-Based-Activity-Recognition/main/SVM%20and%20CNN%20models/output/csi_aware_comparison.png" width="80%" alt="CSI-aware model comparison">
  <br><em>Model comparison: CSI-aware approaches vs baseline</em>
</div>

---

## Challenges and Limitations

### 1. Wi-Fi Signal Interference

- Walls, other wireless devices, and moving objects create multipath interference in CSI data
- Signal strength fluctuations reduce data reliability in real-time applications
- **Mitigation:** Bandpass filtering (0.1–15 Hz) removes high-frequency noise while preserving motion-related components

### 2. Data Imbalance

- Some activities (walking, standing) are more frequently captured than others (falling)
- Class imbalance biases the model toward over-represented activities
- **Mitigation:** WGAN-GP synthetic data generation; class-weighted loss functions

### 3. Synchronization Issues

- CSI (100 Hz) and audio (16–44.1 kHz) operate at very different sample rates
- Even slight timestamp drift causes misalignment that degrades fusion quality
- **Mitigation:** Shared timestamp at capture start; linear interpolation to align lengths during training

### 4. Environment Sensitivity

- Model performance varies significantly across different rooms, furniture layouts, and number of occupants
- A model trained in one environment may fail to generalize to another
- **Mitigation:** Diverse recording environments during data collection; domain adaptation techniques

---

## Planned Improvements

| Improvement | Description |
|-------------|-------------|
| Interference mitigation | Kalman filtering or advanced noise reduction for real-time CSI smoothing |
| Domain adaptation | Transfer learning to generalize across environments |
| Online learning | Incremental model updates as new data is collected |
| Expanded dataset | More activities, more sessions, more environments |
| Real-time inference | Optimize model for low-latency on-device inference |
| Cross-validation | K-fold cross-validation for more reliable accuracy estimates |

---

→ See [Training](Training) for model training details and hyperparameters.
→ See [Inference](Inference) for real-time classification usage.
→ See [Dataset](Dataset) for data collection and augmentation details.
