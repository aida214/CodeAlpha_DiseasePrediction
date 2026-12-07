# 🎙️ Speech Emotion Recognition Using Deep Learning

**A Speech Emotion Classification Project using MFCC, CNN-BiLSTM, and Pretrained WavLM**

## 📌 Project Overview

This project focuses on recognizing human emotions from speech recordings using Machine Learning and Deep Learning techniques.

Using the RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song) dataset, the project explores two approaches to speech emotion classification:

- **CNN-BiLSTM:** A deep learning model trained on MFCC audio features.
- **WavLM:** A pretrained speech representation model combined with traditional Machine Learning classifiers.

The project compares both approaches to evaluate their ability to recognize emotions from speech, particularly when tested on speakers that were not included in training.

## 🎯 Project Objectives

- Analyze and preprocess audio recordings.
- Perform exploratory data analysis on speech data.
- Extract meaningful audio features using MFCC.
- Build a CNN-BiLSTM deep learning architecture.
- Extract pretrained speech embeddings using WavLM.
- Compare Logistic Regression and SVM classifiers.
- Evaluate model performance on unseen speakers.
- Investigate model generalization through actor-based validation.

## 📂 Dataset

**RAVDESS – Ryerson Audio-Visual Database of Emotional Speech and Song**

The dataset contains speech recordings from 24 professional actors.

| Dataset Information | Details |
|---|---|
| Total recordings | 1,440 |
| Actors | 24 |
| Emotions | 8 |
| Male recordings | 720 |
| Female recordings | 720 |
| Original sample rate | 48,000 Hz |

### Emotion Categories

1. Neutral
2. Calm
3. Happy
4. Sad
5. Angry
6. Fearful
7. Disgust
8. Surprised

## 🛠️ Technologies & Libraries

- Python
- Google Colab
- Librosa
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow / Keras
- PyTorch
- Hugging Face Transformers
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Collection and Exploration
- Loaded the RAVDESS audio dataset.
- Analyzed emotion, gender, and actor distributions.
- Examined audio duration and sample rates.
- Visualized speech waveforms.

### 2. Audio Preprocessing
- Loaded audio recordings using Librosa.
- Resampled audio to 16,000 Hz.
- Applied silence trimming.
- Standardized audio duration to 3 seconds.

### 3. MFCC Feature Extraction

Extracted 40 Mel-Frequency Cepstral Coefficients (MFCCs) along with delta features to represent important characteristics of speech signals.

### 4. Data Augmentation

Applied three augmentation techniques to training recordings:

- Noise addition
- Pitch shifting
- Time stretching

### 5. Actor-Based Data Splitting

To evaluate performance on unseen speakers, the dataset was divided by actor rather than randomly splitting individual recordings.

- Training: Actors 1–16
- Validation: Actors 17–20
- Testing: Actors 21–24

This approach helps evaluate how well models generalize to speakers they have not encountered during training.

### 6. CNN-BiLSTM Model

Developed a hybrid Deep Learning architecture combining:

- Convolutional Neural Networks (CNN)
- Bidirectional Long Short-Term Memory (BiLSTM)
- Batch Normalization
- Dropout
- Dense classification layers

The model learns patterns from MFCC representations to classify speech into eight emotional categories.

### 7. WavLM Feature Extraction

Used Microsoft's pretrained WavLM Base Plus model to extract speech representations.

- Extracted hidden-state embeddings.
- Compared different WavLM layers.
- Evaluated averaged embeddings.
- Selected the best-performing feature representation.

### 8. Machine Learning Classification

Compared two classifiers using WavLM embeddings:

- Logistic Regression
- Support Vector Machine (SVM)

Used GroupKFold cross-validation and GridSearchCV for model selection and hyperparameter tuning.

## 📊 Model Performance

The project compared CNN-BiLSTM and WavLM-based classification on the unseen-speaker test set.

| Model | Test Accuracy | Macro F1 |
|---|---:|---:|
| CNN-BiLSTM (MFCC) | 47.92% | 43.91% |
| Logistic Regression (WavLM) | 77.50% | 77.13% |

**Best-performing approach:** Logistic Regression using averaged WavLM embeddings.

### Cross-Validation Results

The selected WavLM-based classifier achieved:

- 6-fold actor-based cross-validation accuracy: 77.08%
- Standard deviation: 5.34%

## 📈 Evaluation Techniques

- Accuracy
- Macro F1-score
- Precision
- Recall
- Classification Report
- Confusion Matrix
- Normalized Confusion Matrix
- GroupKFold Cross-Validation

## 📁 Repository Structure

```text
Speech-Emotion-Recognition/
│
├── README.md
├── Speech_Emotion_Recognition_SER_.ipynb
│
└── results/
    ├── graph_01.png
    ├── graph_02.png
    ├── graph_03.png
    └── ...
```

## 💡 Key Learning Outcomes

- Audio signal processing and feature extraction.
- MFCC-based speech representation.
- CNN and BiLSTM model development.
- Working with pretrained transformer-based audio models.
- Machine Learning model comparison and evaluation.
- Speaker-independent model evaluation.
- Understanding overfitting and generalization challenges.

## 🚀 Future Improvements

- Improve emotion classification performance.
- Experiment with additional speech augmentation techniques.
- Explore alternative transformer-based speech models.
- Investigate real-time speech emotion recognition.
- Improve generalization across different speakers and recording conditions.

## 📚 Dataset Reference

Livingstone, S. R., & Russo, F. A. (2018). The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS).

https://doi.org/10.1371/journal.pone.0196391

## 👩‍💻 Author

**Aiyda Syed**

Data Science Student | Machine Learning | Deep Learning

- GitHub: https://github.com/aida214
- Portfolio: https://aida214.github.io/
