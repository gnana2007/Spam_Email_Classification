# Spam Email Classification System

This project uses Natural Language Processing (NLP) and Machine Learning to classify SMS messages as Spam or Ham (Legitimate Messages).

The model is trained using the SMS Spam Collection Dataset and utilizes TF-IDF Vectorization along with Logistic Regression for text classification.

## Features

* Text preprocessing and cleaning
* Label encoding (Spam/Ham)
* TF-IDF Vectorization
* Logistic Regression Classifier
* Model evaluation using:

  * Accuracy
  * Precision
  * Recall
  * F1 Score
  * Confusion Matrix
* Custom message prediction
* Saved trained model and vectorizer

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

## Dataset

SMS Spam Collection Dataset

Each message is labeled as:

* Ham (0)
* Spam (1)

## Machine Learning Workflow

1. Data Loading
2. Data Cleaning
3. Label Encoding
4. Text Preprocessing
5. TF-IDF Feature Extraction
6. Train-Test Split
7. Logistic Regression Training
8. Model Evaluation
9. Custom Predictions
10. Model Persistence

## Results

The model achieves high classification performance on SMS messages and successfully distinguishes spam messages from legitimate messages.

## Future Improvements

* Deploy using Streamlit
* Try Naive Bayes Classifier
* Use advanced NLP techniques
* Build a web interface for real-time predictions
