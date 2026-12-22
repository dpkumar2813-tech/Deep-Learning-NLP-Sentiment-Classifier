# Deep Learning NLP Sentiment Classifier

A Deep Learning-based Natural Language Processing (NLP) project that classifies movie reviews as **Positive** or **Negative** using TensorFlow and Keras.

## Project Overview

This project uses the IMDb movie reviews dataset to build a neural network capable of understanding text and predicting its sentiment.

The model is trained and evaluated using training and validation datasets. It also predicts the sentiment of new, unseen movie reviews with confidence scores.

## Objectives

- Perform text preprocessing and tokenization.
- Build a multi-layer neural network for sentiment classification.
- Apply Embedding layers to represent text.
- Use Dropout and Batch Normalization to improve model generalization.
- Implement Early Stopping to reduce overfitting.
- Evaluate model performance using classification metrics.
- Visualize training and validation accuracy and loss.
- Predict sentiment for unseen text samples.

## Technologies Used

- Python 3.10
- TensorFlow 2.22.1
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset

**IMDb Movie Reviews Dataset**

The project uses the IMDb dataset available through TensorFlow/Keras.

- Input: Movie review text
- Output: Positive or Negative sentiment
- Labels: 0 = Negative, 1 = Positive

## Model Architecture

The neural network includes:

1. Embedding Layer
2. Global Average Pooling Layer
3. Dense Layer
4. Batch Normalization
5. Dropout
6. Output Layer with Sigmoid Activation

## Model Training

The model is trained using:

- Binary Crossentropy loss function
- Adam optimizer
- Accuracy metric
- Early Stopping callback
- Training and validation datasets

## Model Evaluation

The model is evaluated using:

- Test Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training and Validation Accuracy Curves
- Training and Validation Loss Curves

## Project Structure

```text
Deep-Learning-NLP-Sentiment-Classifier/
│
├── Deep_Learning_NLP_Sentiment_Classifier.ipynb
├── requirements.txt
└── README.md
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/Deep-Learning-NLP-Sentiment-Classifier.git
```

**2. Navigate to the project directory**

```bash
cd Deep-Learning-NLP-Sentiment-Classifier
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the environment**

Windows CMD:

```bash
.venv\Scripts\activate.bat
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the Jupyter Notebook**

Open `Deep_Learning_NLP_Sentiment_Classifier.ipynb` in VS Code or Jupyter Notebook and execute the cells.

## Results

The notebook includes actual model training results, evaluation metrics, visualizations, and predictions on unseen movie reviews.

*Refer to the executed notebook for the measured performance and prediction outputs.*

## Internship

This project was developed as part of the **Artificial Intelligence and Machine Learning Internship at RabTech Academy**.

## Author

**Parul Pal**

- GitHub: https://github.com/parulpal637
- LinkedIn: https://www.linkedin.com/in/parul-pal-93a417349/

---

If you find this project useful, feel free to star the repository!
