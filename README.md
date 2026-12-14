# Machine Learning-Based Email Phishing Detection
Project Overview

This project explores the use of machine learning techniques to identify potentially suspicious emails through email text classification and URL analysis.

The system uses separate machine learning models to analyze email content and URLs, then combines their predictions to provide an overall risk assessment.

Project Objectives

Classify email content using TF-IDF and Logistic Regression.

Analyze URLs using character-level TF-IDF and Logistic Regression.

Combine email and URL predictions into a simple risk assessment.

Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrices.

Datasets

1. Enron Spam Dataset

Used for email text classification.

Dataset: https://github.com/MWiechmann/enron_spam_data

2. PhishStorm Dataset

Used for phishing and legitimate URL classification.

Dataset: https://research.aalto.fi/en/datasets/phishstorm-phishing-legitimate-url-dataset/

Technologies Used

Python

Google Colab

Pandas

Scikit-learn

TF-IDF Vectorization

Logistic Regression

Matplotlib / Seaborn

Project Files

Email_Phishing_Detection.ipynb – Google Colab notebook containing data preprocessing, model training, evaluation, and demonstration.

Presentation.pptx – Final project presentation.

Research_Report.pdf – Research report.

Project Demonstration

YouTube Video: (https://www.youtube.com/watch?v=-4A5VeQr3Bs)

How to Run

Download the notebook from this repository.

Open https://colab.research.google.com/.

Upload the .ipynb notebook.

Download and upload the required datasets.

Run the notebook cells in order.

Limitations

The email and URL classifiers use separate datasets and labels. The email dataset distinguishes spam from legitimate email, which does not necessarily mean every spam email is phishing. The system provides model-based risk estimates and should not be treated as a guaranteed phishing detection service.

Author

Omar Farouk

CIS 602 – Research Project
