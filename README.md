# 🇸🇦 Arabic Sentiment Analysis using BiLSTM

## 📌 Project Overview
This project focuses on **Arabic sentiment analysis** using a **deep learning BiLSTM model**.  
The goal is to classify Arabic text reviews into **positive or negative sentiment**.

---

## 📊 Dataset
The dataset used in this project is from Kaggle:

👉 https://www.kaggle.com/datasets/abdallaellaithy/330k-arabic-sentiment-reviews

It contains **330,000+ Arabic reviews** labeled for sentiment classification.

---

## ⚙️ Features
- Arabic text preprocessing (cleaning, normalization)
- Tokenization of Arabic text
- Word embedding representation
- BiLSTM deep learning model
- Binary classification (Positive / Negative)

---

## 🧠 Model Architecture
The model is based on a **Bidirectional LSTM (BiLSTM)** which helps capture:
- Context from past words
- Context from future words

---

## 🛠️ Technologies Used
- Python 🐍
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- NLP techniques

---

## 📈 Workflow
1. Load dataset from Kaggle
2. Clean and preprocess Arabic text
3. Tokenization and padding
4. Train BiLSTM model
5. Evaluate performance

---

## 🎯 Results
The model achieves good performance in classifying Arabic sentiments thanks to:
- Large dataset size
- Deep learning architecture (BiLSTM)

---

## 🚀 How to Run
```bash
git clone https://github.com/your-username/arabic-sentiment-analysis.git
cd arabic-sentiment-analysis
pip install -r requirements.txt
