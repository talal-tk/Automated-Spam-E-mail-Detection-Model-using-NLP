# 📨 Automated Spam Email Detection Using NLP
## Overview

This project applies Natural Language Processing (NLP) and Machine Learning (ML) to automatically detect and classify email spam.
The main goal is to maximize precision, ensuring important emails are not misclassified while efficiently filtering spam.

## 📊 Dataset

Source: Spam Email Dataset by M. Faisal Qureshi (Kaggle)

Total Emails: 5,572 messages

Features:

Category: spam or ham

Message: Email content in text format

## 🧹 Data Preprocessing

Text data was cleaned and normalized using these steps:

Lowercasing text

Removing extra whitespaces

Stripping HTML tags and URLs

Removing punctuation, numbers, special characters, and emojis

Handling chatwords and informal abbreviations

Removing stopwords

Stemming words to their root form

Exploratory Analysis:

Class distribution (ham vs spam) visualized with pie charts

Word clouds to identify frequent terms in each category

Label Encoding: Converted Category column into numeric labels for ML models.

## 🏗️ Model Building

The dataset was split into 80% training and 20% testing, and the following models were trained:

Logistic Regression

Multinomial Naive Bayes

Gaussian Naive Bayes

Support Vector Machine (SVM)

Decision Tree

Random Forest

Gradient Boosting

XGBoost

Text Representation: Used CountVectorizer to convert messages into token counts.

## 📈 Results

Logistic Regression: Highest overall performance, >97% precision

XGBoost & Gradient Boosting: Strong and consistent precision

Naive Bayes: Competitive accuracy with minimal computation

Insight: Simple models can outperform complex ones with proper preprocessing and tuning.

## 🛠️ Libraries

pandas, numpy – Data handling

matplotlib, seaborn – Visualization

scikit-learn – Machine learning

wordcloud – Text visualization

## 💻 Notebook Access

Full implementation, including preprocessing, modeling, and evaluation, is available here:
Colab Notebook Link

## 🔮 Future Work

Implement deep learning models (LSTM, BERT)

Real-time classification API

Multilingual spam detection

Sentiment analysis for phishing detection
