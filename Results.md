## Current Findings

#### 1. Initial Results

After training the CNN model on the combined CSI and audio data, the initial results show the following activity classification performance:

- Accuracy: The overall accuracy on the test set is around 'x'%.

- F1 Score: The average F1 score across all activity classes is "x".

- Class-wise Performance:
	
	- Walking: x%
	
	- Standing: x%
	
	- Sitting: x%
	
	- Falling: x%

#### 2. Performance Insights

The combination of CSI and audio data provides better classification performance than using CSI data alone, especially in distinguishing more dynamic activities like walking and falling.

Data fusion across multiple sensors offers a more comprehensive feature set for the model to work with, enhancing overall recognition accuracy.


---

## Performance Metrics

To evaluate the model's effectiveness, the following performance metrics are used:

#### 1. Accuracy

Accuracy measures the percentage of correctly classified activities out of the total number of samples:

$$\text{Accuracy} = \frac{\text{Number of correct predictions}}{\text{Total number of samples}} \times 100$$

#### 2. Precision

Precision indicates how many of the predicted positive activities were actually positive. It is especially useful in cases where false positives are costly:

$$\text{Precision} = \frac{\text{True Positives}}{\text{True Positives} + \text{False Positives}}$$

#### 3. Recall

Recall measures the model’s ability to correctly detect all relevant activities:

$$\text{Recall} = \frac{\text{True Positives}}{\text{True Positives} + \text{False Negatives}}$$

#### 4. F1 Score

The F1 score is the harmonic mean of precision and recall. It provides a balanced metric, especially when dealing with imbalanced data:

$$\text{F1 Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

#### 5. Confusion Matrix

A confusion matrix visually represents the number of true positive, false positive, true negative, and false negative predictions. It is particularly helpful for analyzing which activities are being confused with each other.


---

## Challenges and Limitations

Several challenges were encountered during data collection and model training, which impacted the system's overall performance:

#### 1. Interference in Wi-Fi Signals

External factors like walls, other wireless devices, and human interference affect the Wi-Fi signals, leading to variations in the CSI data.

Signal strength fluctuations can reduce the reliability of the data, especially in real-time applications.


#### 2. Data Imbalance

Some activities, such as walking and standing, were more frequently captured, leading to class imbalance.

This resulted in the model being biased towards activities with more training data.


#### 3. Synchronization Issues

CSI and audio data need to be synchronized perfectly to achieve optimal results. Even slight desynchronization can affect the data fusion process, leading to incorrect classifications.


#### 4. Environment Sensitivity

The results were found to be sensitive to changes in the environment (e.g., room size, layout, number of people), which suggests that more generalized models are required to work across different settings.



---

## Improvements

1. Handling Wi-Fi Signal Interference

Implementing interference mitigation techniques, such as signal filtering or noise reduction algorithms, could improve the quality of CSI data captured in real-time applications.


2. Data Augmentation

Applying data augmentation techniques (e.g., rotation, time-warping) could help mitigate the problem of data imbalance and enhance model generalization across different environments.
