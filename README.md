
# Sentiment Analysis

## Project Overview

This project was completed as part of the **Oasis Infobyte Data Analytics Internship – Level 1, Task 4**.

The objective is to develop machine learning models that classify tweets into three sentiment categories: **Positive, Negative and Neutral**.

The project explores Natural Language Processing (NLP), text preprocessing, feature extraction and machine learning techniques to understand sentiment expressed in social media data.

## Dataset

**Dataset:** [Twitter Entity Sentiment Analysis – Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)

The dataset contains tweets labelled with sentiment categories and associated entities.

- Training dataset: `twitter_training.csv`
- Validation dataset: `twitter_validation.csv`
- Irrelevant sentiment records were excluded to focus on the three required sentiment classes.

## Technologies and Libraries

- Python
- Pandas and NumPy
- NLTK
- Scikit-learn
- Matplotlib and Seaborn
- WordCloud
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the training and validation datasets.
- Inspected dataset structure and missing values.
- Analysed the distribution of Positive, Negative and Neutral sentiments.

### 2. Text Preprocessing

Applied the following NLP techniques:

- Lowercasing
- URL, punctuation and special-character removal
- Stopword removal while preserving negation words
- Tokenisation
- Stemming and lemmatisation
- Part-of-speech-based lemmatisation

### 3. Exploratory Data Analysis

- Visualised sentiment distribution.
- Identified the most frequently occurring words.
- Analysed frequently used words across sentiment categories.
- Generated separate WordClouds for each sentiment class.

### 4. Feature Extraction

Used **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert processed tweet text into numerical features suitable for machine learning.

### 5. Model Training

Trained and compared two classification algorithms:

- Multinomial Naive Bayes
- Logistic Regression

### 6. Model Evaluation

Evaluated both models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

### 7. Error Analysis

Examined incorrectly classified tweets to identify common misclassification patterns, including short or incomplete text, ambiguous expressions and informal social media language.

## Model Performance

| Evaluation Metric | Multinomial Naive Bayes | Logistic Regression |
|:------------------|:-----------------------:|:-------------------:|
| Accuracy | 71.17% | **75.03%** |
| Precision (Macro) | 71.79% | **74.67%** |
| Recall (Macro) | 70.16% | **74.63%** |
| F1-Score (Macro) | 70.22% | **74.65%** |

### Independent Validation

The selected Logistic Regression model was also evaluated on a separate validation dataset.

**Validation Accuracy: 83.45%**

## Conclusion

Logistic Regression achieved better overall performance than Multinomial Naive Bayes across the evaluated metrics and was selected as the final model.

The project demonstrates how NLP and machine learning techniques can be applied to classify social media sentiment. Such models can support social media monitoring, brand reputation analysis and customer feedback analysis.

## Repository Contents

- `Sentiment Analysis.ipynb` – Jupyter Notebook containing the complete analysis, preprocessing, model training, evaluation and visualisations.
- `README.md` – Project documentation.

## Author

---
**Pranjal Chavle**  
**Internship:** Oasis Infobyte  
**Project:** Task 4 – Sentiment Analysis  
**Domain:** Data Analytics

[GitHub Profile](https://github.com/PranjalChavle)
[LinkedIn](https://www.linkedin.com/in/pranjal-chavle-35abb11bb/)

