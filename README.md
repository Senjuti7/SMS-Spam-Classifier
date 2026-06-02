# SMS Spam Classifier

An NLP-based Machine Learning project that classifies SMS messages as Spam or Not Spam using text preprocessing, TF-IDF vectorization, and machine learning algorithms.

## Features

- Text preprocessing using NLTK
- Tokenization
- Stopword Removal
- Stemming
- TF-IDF Vectorization
- Spam Detection
- Interactive Streamlit Web App

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Streamlit

## Dataset

SMS Spam Collection Dataset

## Project Workflow

1. Data Cleaning
2. Exploratory Data Analysis (EDA)
3. Text Preprocessing
4. Feature Extraction using TF-IDF
5. Model Training
6. Model Evaluation
7. Model Deployment with Streamlit

## Model Performance

Multiple machine learning algorithms were evaluated including:

- Naive Bayes
- SVC
- Logistic Regression
- Random Forest
- Extra Trees Classifier

The final model was selected based on Accuracy and Precision scores.

## Run Locally

Clone the repository:

```bash
git clone <https://github.com/Senjuti7/SMS-Spam-Classifier.git>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## Project Structure

```text
SMS-SPAM-CLASSIFIER/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── sms-spam-detection.ipynb
├── spam.csv
├── requirements.txt
└── README.md
```

## Live Demo

[Click Here](https://sms-spam-classifier-uc7jz6uevqfvy3kv7ygappp.streamlit.app/)

## Author

**Senjuti Maitra**

- Data Analytics & Machine Learning Enthusiast
- Learning NLP and Deep Learning
