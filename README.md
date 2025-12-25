📊 Amazon Fine Food Reviews – Sentiment Analysis & LLM Evaluation
📌 Project Overview

This project focuses on sentiment analysis using a public Amazon Fine Food Reviews dataset.
The goal is to build a robust binary classification pipeline, evaluate model performance, and demonstrate LLM-style alignment thinking using Python.

The project is designed to reflect real-world AI/ML workflows commonly expected for Data Scientist / AI Engineer roles.

🎯 Objectives

Perform sentiment analysis on customer reviews

Build and evaluate baseline machine learning models

Analyze model errors and misclassifications

Demonstrate concepts related to LLM evaluation, alignment, and supervised fine-tuning

Write clean, well-documented, and interview-ready code

📂 Dataset

Source: Amazon Fine Food Reviews (Kaggle – public dataset)

Key Columns Used:

Text → Review text

Score → Rating (1–5)

Target Creation

Ratings 4–5 → Positive sentiment (1)

Ratings 1–2 → Negative sentiment (0)

Neutral rating (3) removed for clarity

🛠️ Tech Stack

Programming Language: Python

Libraries:

pandas, numpy

scikit-learn

Environment: Google Colab

SQL (planned): SQLite in Colab

🔄 Project Workflow

Data loading and inspection

Data cleaning and preprocessing

Sentiment label creation

Train–test split

Text vectorization using TF-IDF

Baseline model training (Logistic Regression)

Model evaluation (Accuracy, Precision, Recall, F1-score)

Error analysis and misclassification review

Alignment checks inspired by LLM evaluation / RLHF concepts

📈 Model & Evaluation

Model: Logistic Regression (baseline)

Features: TF-IDF vectors

Evaluation Metrics:

Accuracy

Precision

Recall

F1-score

The project emphasizes interpretability and correctness before moving to advanced deep learning models.

🧠 Key Learnings

Handling large, noisy real-world text datasets

Framing business problems as ML classification tasks

Importance of error analysis beyond accuracy

Understanding how LLM alignment and evaluation concepts apply to real datasets

Writing clean, modular, and explainable code

🔮 Future Enhancements

Transformer-based sentiment models (BERT / DistilBERT)

Supervised Fine-Tuning (SFT) using pretrained models

SQL-based analysis on review data

Streamlit dashboard for visualization

Advanced LLM evaluation and feedback loops

👩‍💻 Author

Mangaiyarkarasi
Aspiring Data Scientist | AI & Machine Learning Enthusiast
