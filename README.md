# ArrhythmiaNet

## AI-Powered Arrhythmia Classification using ECG Signals and Deep Learning

ArrhythmiaNet is an advanced deep learning system designed to automatically classify ECG (Electrocardiogram) heartbeat signals into different arrhythmia categories. The project combines CNN (Convolutional Neural Network) and LSTM (Long Short-Term Memory) architectures to analyze ECG waveforms and accurately identify various cardiac arrhythmias.

The system leverages real clinical ECG data from the MIT-BIH Arrhythmia Database to provide robust classification with high accuracy, and integrates SHAP (SHapley Additive exPlanations) to provide interpretability into model predictions, serving as an educational and research tool for healthcare AI applications.

---

## Project Overview

Cardiac arrhythmias are irregular heartbeats that can indicate serious cardiovascular conditions. Manual ECG interpretation requires specialized medical expertise and is time-consuming. ArrhythmiaNet aims to automate ECG analysis by leveraging deep learning to classify heartbeat patterns accurately.

The hybrid CNN-LSTM architecture learns both spatial features (ECG morphology) and temporal dependencies (heartbeat rhythm patterns), enabling comprehensive analysis of cardiac signals. SHAP-based explainability is layered on top of the trained model to visualize which regions of the ECG waveform influenced each prediction.

---

## Features

- Automatic ECG Heartbeat Classification
- Hybrid CNN-LSTM Neural Network Architecture
- Real Clinical ECG Signal Processing
- Five-Class Arrhythmia Classification
- High Accuracy Multi-Class Prediction
- Class-Weighted Training for Imbalanced Data
- Confidence Score Generation
- SHAP-Based Explainable AI Visualization
- Comprehensive Evaluation Metrics
- Professional Visualization and Analysis
- TensorFlow/Keras Implementation
- Google Colab Development Environment

---

## Model Performance

### Test Set Results

| Metric | Score |
| ------ | ----- |
| Test Accuracy | 98.61% |
| Test Loss | 0.0557 |
| Weighted Precision | 0.99 |
| Weighted Recall | 0.99 |
| Weighted F1-Score | 0.99 |
| Macro Avg Precision | 0.95 |
| Macro Avg Recall | 0.98 |
| Macro Avg F1-Score | 0.96 |

### Per-Class Performance

| Class | Precision | Recall | F1-Score | Support |
| ----- | --------- | ------ | -------- | ------- |
| A (Atrial Premature Beat) | 0.81 | 0.94 | 0.87 | 256 |
| L (Left Bundle Branch Block) | 0.99 | 1.00 | 0.99 | 619 |
| N (Normal Beat) | 1.00 | 0.99 | 0.99 | 6033 |
| R (Right Bundle Branch Block) | 0.99 | 0.99 | 0.99 | 521 |
| V (Premature Ventricular Contraction) | 0.96 | 0.98 | 0.97 | 532 |

Evaluated on a held-out test set of 7,961 samples.

---

## Dataset

The model was trained and evaluated using the MIT-BIH Arrhythmia Database, a standard benchmark dataset in cardiac signal processing research.

**Dataset Source:** PhysioNet (https://physionet.org/content/mitdb/1.0.0/)

**Characteristics:**
- Annotated clinical ECG recordings
- Real-world cardiac signal data
- Multi-channel ECG signals sampled at 360 Hz
- Multiple heartbeat annotations
- Standard benchmark for arrhythmia classification research

The dataset is downloaded automatically inside the notebook using the WFDB library and cached locally, so no manual download is required.

---

## Heartbeat Classes

The model classifies ECG signals into the following five clinically relevant categories:

| Class | Symbol | Description |
| ----- | ------ | ----------- |
| Normal Beat | N | Regular heartbeat with normal timing and morphology |
| Premature Ventricular Contraction | V | Early beat originating from the ventricles |
| Atrial Premature Beat | A | Early beat originating from the atria |
| Left Bundle Branch Block | L | Conduction delay in the left bundle branch |
| Right Bundle Branch Block | R | Conduction delay in the right bundle branch |

---

## Model Architecture

### Hybrid CNN-LSTM Network

The model combines the strengths of two deep learning architectures, regularized with batch normalization and dropout throughout:

**CNN Layers:**
- Three convolutional blocks (64, 128, and 256 filters) extract local spatial features and morphological patterns from each ECG segment
- Batch normalization stabilizes and accelerates training after each convolutional block
- Max pooling progressively reduces sequence length while retaining key features

**LSTM Layers:**
- Two stacked LSTM layers (128 and 64 units) capture temporal dependencies and sequential rhythm behavior across the heartbeat window

---

## Explainable AI with SHAP

To improve model transparency, SHAP (SHapley Additive exPlanations) is used to interpret individual predictions. For each classified heartbeat, SHAP values are computed across the ECG time samples and overlaid against the original waveform, highlighting which regions of the signal most strongly influenced the model's decision for a given class. This provides interpretability alongside the model's raw accuracy, helping validate that predictions are driven by clinically meaningful waveform features rather than spurious patterns.

---

## Technology Stack

**Programming Language:**
- Python 3.10+

**Data Processing:**
- NumPy
- Pandas
- SciPy

**Visualization:**
- Matplotlib
- Seaborn

**Machine Learning:**
- Scikit-Learn
- TensorFlow
- Keras

**Explainable AI:**
- SHAP

**ECG Signal Processing:**
- WFDB (Waveform Database)

**Development Environment:**
- Google Colab
- Jupyter Notebook
- Git & GitHub

---

## Project Workflow

1. Data Collection and Loading
2. ECG Signal Exploration and Visualization
3. Signal Preprocessing and Normalization
4. Beat Segmentation and Extraction
5. Data Labeling and Encoding
6. Train-Test-Validation Split
7. Class Weight Computation for Imbalance Handling
8. CNN-LSTM Model Architecture Design
9. Model Training with Early Stopping and Learning Rate Scheduling
10. Model Evaluation and Metrics Analysis
11. Confusion Matrix and Classification Report
12. Prediction Examples and Visualization
13. SHAP-Based Explainability Analysis
14. Model Persistence (Save/Load)
15. GitHub Documentation

---

## Data Visualization

The notebook generates the following visualizations as inline outputs, viewable directly within the notebook on GitHub:

- Raw ECG Signal Plots
- Heartbeat Waveform Examples (per class)
- Class Distribution Charts
- Training and Validation Accuracy Curves
- Loss Convergence Plots
- Confusion Matrix Heatmap
- Prediction Confidence Distributions
- SHAP Waveform Contribution Plots (per class)

---

## Quick Start

### Prerequisites
- Python 3.10 or higher
- Google Colab (recommended) or local Jupyter notebook
- Git installed

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Khushisoni702/ArrhythmiaNet.git
cd ArrhythmiaNet
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open the notebook:
```bash
jupyter notebook ArrhythmiaNet.ipynb
```

Or use Google Colab:
- Upload the `.ipynb` file to Google Colab
- Execute cells sequentially
- The MIT-BIH dataset downloads automatically on first run

---

## Project Structure

```
ArrhythmiaNet/
├── LICENSE
├── README.md
├── requirements.txt
├── ArrhythmiaNet.ipynb
├── ArrhythmiaNet.keras
├── label_encoder.pkl

```

All visualizations (EDA plots, training curves, confusion matrix, SHAP explanations) are embedded as outputs inside the notebook itself and render automatically when viewed on GitHub. 

---

## Expected Learning Outcomes

Through this project, you will gain expertise in:

- Healthcare AI and Medical Signal Processing
- ECG Signal Analysis and Interpretation
- Deep Learning Architecture Design
- CNN and LSTM Networks
- Time-Series Analysis
- Data Preprocessing and Class Imbalance Handling
- Model Evaluation and Metrics
- Explainable AI with SHAP
- Data Visualization and Analysis
- Research-Oriented AI Development
- GitHub Project Documentation

---

## Future Enhancements

**Version 2.0 Planned Features:**

- Real-time ECG Monitoring System
- Streamlit Interactive Dashboard
- Web-Based Prediction Interface
- Firebase Database Integration
- Cloud Deployment (AWS/Google Cloud)
- IoT ECG Sensor Integration
- Real-Time Prediction Pipeline
- Mobile Application Support
- Additional Arrhythmia Classes
- Transformer-Based Architecture
- Multi-Lead ECG Support

---

## Important Medical Disclaimer

**Educational Use Only:** This project is intended for educational and research purposes exclusively.

**Not a Medical Device:** ArrhythmiaNet classifies ECG patterns from the MIT-BIH dataset and should not be considered a medical diagnostic system or FDA-approved medical device.

**Clinical Use:** Predictions generated by this model must not be used as a substitute for professional medical advice, diagnosis, treatment, or clinical interpretation of ECG recordings.

**Professional Consultation:** Always consult qualified healthcare professionals and cardiologists for clinical interpretation of ECG signals and patient care decisions.

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

Attribution: This project utilizes the MIT-BIH Arrhythmia Database provided by PhysioNet.

---

## Author

**Khushi Soni**
- GitHub: https://github.com/Khushisoni702

---

## Disclaimer

This project is provided as-is for educational and research purposes. The developers assume no liability for its use in any context beyond research and education.
