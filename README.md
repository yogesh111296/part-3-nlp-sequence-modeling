# Part 3 - NLP and Sequence Modeling Mini Project

## Project Overview
This project focuses on building a Natural Language Processing (NLP) pipeline for text classification and understanding sequence-based deep learning concepts.

The project compares:
- Traditional text vectorization methods
- Sequence modeling approaches using LSTM networks

The objective is to understand how text is transformed into numerical form and processed using machine learning and deep learning models.

---

# Dataset Information

Dataset Used:
- customer_support_text_classification.csv

Problem Type:
- Text Classification / Sentiment Classification

Target Variable:
- sentiment_label

Text Feature:
- customer_message

Additional Features:
- channel
- word_count
- urgent_flag

The dataset contains customer support messages with sentiment labels.

---

# Task 1 - Dataset Understanding

Performed:
- Dataset loading
- Record count analysis
- Target label analysis
- Sample text inspection
- Average text length calculation
- Class distribution visualization

---

# Task 2 - Text Preprocessing

Performed preprocessing steps:
- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal
- Text cleaning

NLTK was used for text preprocessing operations.

---

# Task 3 - Text Vectorization

Used:
- TF-IDF Vectorization

Why Vectorization is Required:
Machine learning models cannot directly understand raw text. Text must be converted into numerical vectors so that algorithms can process patterns and relationships within the data.

TF-IDF helps identify important words in documents relative to the dataset.

---

# Task 4 - Baseline Model

Built:
- Logistic Regression with TF-IDF features

Performed:
- Train-test split
- Model training
- Prediction generation
- Accuracy evaluation
- Confusion matrix generation
- Classification report analysis

The baseline model achieved very high classification accuracy on the dataset.

---

# Task 5 - Sequence Model (LSTM)

Built a sequence-based deep learning model using:
- Tokenizer
- Sequence padding
- Embedding layer
- LSTM layer
- Dense output layer

The sequence model demonstrates how NLP models process ordered word sequences.

Architecture included:
- Input sequence
- Embedding layer
- LSTM recurrent layer
- Output classification layer

Loss Function:
- sparse_categorical_crossentropy

Evaluation Metric:
- Accuracy

---

# Task 6 - Attention and Transformer Reflection

## Why RNNs Struggle with Long-Term Dependencies
RNNs may forget earlier sequence information because of the vanishing gradient problem.

## How LSTMs Help
LSTMs use memory cells and gates to preserve important information across longer sequences.

## What Attention Solves
Attention mechanisms allow models to focus on important words and sequence parts during prediction.

## Why Transformers are Important
Transformers use self-attention mechanisms and parallel processing, making them highly effective for modern NLP and Generative AI applications.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- TensorFlow / Keras
- Jupyter Notebook

---

# Repository Structure

```text
part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_evaluation.png
    └── sample_predictions.txt
```

---

# Results

The NLP pipeline successfully classified customer support text messages using both traditional machine learning and sequence-based modeling approaches.

The project demonstrated:
- Effective text preprocessing
- Successful TF-IDF vectorization
- Strong baseline classification performance
- Sequence modeling using LSTM architecture

---

# How to Run the Project

## Step 1
Clone the repository:

```bash
git clone <repository-link>
```

## Step 2
Open the project folder in VS Code or Jupyter Notebook.

## Step 3
Install dependencies:

```bash
pip install -r requirements.txt
```

## Step 4
Run:
```text
notebook.ipynb
```

---

# Author

Yogesh S