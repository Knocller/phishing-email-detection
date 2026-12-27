# Phishing Email Detection Using Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1G5HgUGWpSxAUT73I24mywggTxMbiwyWO?usp=sharing)

## Project Overview

A machine learning project that uses Natural Language Processing (NLP) and supervised learning to classify email messages as phishing or legitimate.

The project combines text preprocessing, TF-IDF feature extraction, Support Vector Machine (SVM), and Decision Tree classification to identify phishing emails and evaluate predictive performance.

The best-performing model achieved **98.26% test accuracy** and a **97.67% phishing F1-score** on 3,503 unseen email messages.

## Problem Statement

Phishing emails are a common cybersecurity threat that attempts to deceive users into revealing sensitive information or interacting with malicious content.

Identifying suspicious emails manually can be challenging because phishing messages often resemble legitimate communications.

This project explores how machine learning and natural language processing can assist in detecting phishing emails through textual analysis and automated classification.

## Key Features

- Automatic dataset downloading using KaggleHub.
- Data cleaning and duplicate removal.
- Missing value identification.
- Conflicting label detection.
- Exploratory data analysis.
- Email length and word frequency analysis.
- TF-IDF feature extraction.
- SVM and Decision Tree classification.
- Model performance comparison.
- Cross-validation and hyperparameter tuning.
- Misclassification and error analysis.
- Model explainability.
- Interactive email prediction.
- Final performance dashboard.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and evaluation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| CountVectorizer | Word frequency analysis |
| TF-IDF | Text feature extraction |
| LinearSVC | Support Vector Machine classification |
| Decision Tree | Comparative classification model |
| GridSearchCV | Hyperparameter optimization |
| Joblib | Pipeline caching |
| KaggleHub | Dataset downloading |
| Google Colab | Development environment |

## Dataset Information

The project uses a labeled phishing email dataset containing legitimate and phishing email messages.

The dataset was cleaned to remove missing values, conflicting labels, and duplicate email messages before model training.

[View Dataset on Kaggle](https://www.kaggle.com/datasets/subhajournal/phishingemails)

| Component | Details |
|-----------|---------|
| Dataset | Phishing Emails |
| Original Email Records | 18,650 |
| Missing Email Messages | 16 |
| Final Cleaned Emails | 17,514 |
| Legitimate Emails | 10,977 |
| Phishing Emails | 6,537 |
| Training Emails | 14,011 |
| Testing Emails | 3,503 |
| Training Split | 80% |
| Testing Split | 20% |
| Total Categories | 2 |

## Email Categories

The model classifies email messages into two categories.

### 1. Safe Email

Email messages labeled as legitimate within the dataset.

### 2. Phishing Email

Email messages labeled as fraudulent or deceptive within the dataset.

| Email Category | Total Emails | Percentage |
|----------------|--------------|------------|
| Safe Email | 10,977 | 62.7% |
| Phishing Email | 6,537 | 37.3% |

## System Architecture

The project follows a supervised machine learning architecture for text classification.

1. Download the phishing email dataset using KaggleHub.
2. Inspect dataset structure and data quality.
3. Remove missing values and duplicate records.
4. Identify and remove conflicting labels.
5. Normalize email text.
6. Perform exploratory data analysis.
7. Divide the dataset using stratified sampling.
8. Convert email text into numerical TF-IDF features.
9. Train SVM and Decision Tree classifiers.
10. Evaluate classification performance.
11. Perform cross-validation and hyperparameter tuning.
12. Analyze incorrect predictions.
13. Classify new email messages.
14. Generate a final performance dashboard.

## Model Configuration

| Component | Configuration |
|-----------|---------------|
| Primary Model | Linear Support Vector Machine |
| Comparison Model | Decision Tree Classifier |
| Learning Type | Supervised Learning |
| Classification Type | Binary Classification |
| Feature Extraction | TF-IDF |
| Maximum Features | 10,000 |
| N-gram Range | Unigrams and Bigrams |
| Minimum Document Frequency | 2 |
| Stop Words | English |
| SVM Regularization (C) | 1 |
| Decision Tree Maximum Depth | 30 |
| Minimum Samples per Leaf | 5 |
| Cross-Validation | 3-Fold Stratified |
| Hyperparameter Tuning | GridSearchCV |
| Optimization Metric | Phishing F1-Score |
| Random State | 42 |

## Project Modules

### 1. Data Collection and Exploration

Loads the dataset and examines its structure, available columns, email categories, and overall data quality.

The initial dataset contains 18,650 email records.

### 2. Data Cleaning and Preparation

Identifies and removes missing email messages, duplicate records, and conflicting classification labels.

Additional text normalization removes repeated messages that differ only in capitalization or whitespace.

The final cleaned dataset contains 17,514 unique email messages.

### 3. Exploratory Data Analysis

Examines statistical and textual differences between phishing and legitimate email messages.

- Email category distribution
- Email length comparison
- Frequently occurring words
- Word usage patterns
- Presence of links
- Email word count distribution

### 4. Text Preprocessing

Prepares email messages for numerical feature extraction using text normalization techniques.

- Lowercase conversion
- Whitespace normalization
- Duplicate removal
- Text consistency verification

### 5. Feature Extraction

Uses Term Frequency-Inverse Document Frequency (TF-IDF) to convert textual information into numerical representations.

The vectorizer captures individual words and two-word combinations using a vocabulary of up to 10,000 features.

The vectorizer is fitted exclusively on the training dataset to prevent vocabulary leakage from the test dataset.

### 6. Model Development

Develops and compares two supervised machine learning algorithms.

- Support Vector Machine (SVM)
- Decision Tree Classifier

Both classifiers use the same training and testing datasets to ensure a consistent performance comparison.

### 7. Model Evaluation

Evaluates the trained classifiers using unseen email messages and multiple performance metrics.

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

### 8. Cross-Validation and Hyperparameter Tuning

Uses stratified three-fold cross-validation to evaluate model consistency across different training subsets.

GridSearchCV evaluates multiple SVM regularization values to identify the best configuration among those tested.

### 9. Misclassification Analysis

Examines incorrectly classified email messages to understand the limitations of the trained model.

The analysis considers both false positives and false negatives, with particular attention to phishing messages incorrectly classified as legitimate.

### 10. Model Explainability

Examines the learned SVM feature weights to understand which textual features influence classification decisions.

This helps interpret model behavior and identify patterns learned from the training dataset.

### 11. Email Prediction System

Provides an interactive prediction system that accepts sample email text and returns a classification using the trained machine learning pipeline.

The system applies text normalization and TF-IDF feature transformation before generating a prediction.

### 12. Final Performance Dashboard

Combines dataset statistics, classification results, model comparison, and prediction analysis into a consolidated visual dashboard.

The project also includes consistency checks to verify dataset dimensions, feature extraction results, and model predictions.

## Model Performance

The trained models achieved the following results on the testing dataset.

| Evaluation Metric | SVM | Decision Tree |
|-------------------|-----|---------------|
| Training Accuracy | 99.91% | 94.24% |
| Testing Accuracy | 98.26% | 91.26% |
| Phishing Precision | 97.6% | 85.2% |
| Phishing Recall | 97.8% | 92.7% |
| Phishing F1-Score | 97.67% | 88.8% |

The Support Vector Machine achieved the highest classification performance across all evaluated metrics.

## Classification Results

### Support Vector Machine (SVM)

| Email Category | Precision | Recall | F1-Score | Support |
|----------------|-----------|--------|----------|---------|
| Safe Email | 98.7% | 98.5% | 98.6% | 2,196 |
| Phishing Email | 97.6% | 97.8% | 97.7% | 1,307 |

### Decision Tree

| Email Category | Precision | Recall | F1-Score | Support |
|----------------|-----------|--------|----------|---------|
| Safe Email | 95.4% | 90.4% | 92.8% | 2,196 |
| Phishing Email | 85.2% | 92.7% | 88.8% | 1,307 |

## Cross-Validation Results

| Evaluation Metric | Result |
|-------------------|--------|
| Fold 1 F1-Score | 98.09% |
| Fold 2 F1-Score | 97.04% |
| Fold 3 F1-Score | 97.32% |
| Average F1-Score | 97.48% |
| Standard Deviation | 0.44 percentage points |
| Best C Value | 1 |

Hyperparameter tuning selected the original SVM regularization value and produced no additional improvement in test performance.

## Prediction and Error Analysis

| Prediction Category | Email Count |
|---------------------|-------------|
| Total Test Emails | 3,503 |
| Correct Predictions | 3,442 |
| Incorrect Predictions | 61 |
| Correctly Identified Phishing Emails | 1,278 |
| Correctly Identified Legitimate Emails | 2,164 |
| Missed Phishing Emails | 29 |
| Legitimate Emails Incorrectly Flagged | 32 |

## Key Findings

- The SVM achieved 98.26% accuracy on 3,503 unseen email messages.
- SVM outperformed the Decision Tree by 7 percentage points in test accuracy.
- The SVM correctly identified 1,278 out of 1,307 phishing emails.
- Cross-validation demonstrated consistent performance across all three folds.
- Hyperparameter tuning confirmed C=1 as the best tested configuration.
- Error analysis identified 29 missed phishing emails and 32 false alarms.
- The SVM correctly classified all four additional sample messages tested in the notebook.
- High overall accuracy does not eliminate the possibility of incorrect classifications.

## Data Visualization

The notebook includes the following visualizations.

- Email category distribution
- Email length analysis
- Frequently occurring phishing email words
- Frequently occurring legitimate email words
- Word frequency comparison
- Word usage heatmap
- Link presence distribution
- Email word count distribution
- SVM confusion matrix
- Decision Tree confusion matrix
- Model performance comparison
- Feature importance analysis
- Final project dashboard

## How to Run

1. Click the Open in Colab badge at the top of this README.
2. Connect to a Google Colab runtime.
3. Run the dependency installation cells.
4. Download the dataset using KaggleHub.
5. Run the data cleaning and preprocessing sections.
6. Execute the exploratory data analysis.
7. Run the TF-IDF feature extraction section.
8. Train both classification models.
9. Execute the model evaluation and comparison sections.
10. Run cross-validation and hyperparameter tuning.
11. Test the prediction system using non-confidential sample messages.
12. Explore the final performance dashboard.
13. Run the final consistency checks.

## Skills Demonstrated

- Machine Learning
- Natural Language Processing (NLP)
- Binary Classification
- Text Classification
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- TF-IDF Vectorization
- Support Vector Machines
- Decision Tree Classification
- Cross-Validation
- Hyperparameter Optimization
- Model Evaluation
- Misclassification Analysis
- Model Explainability
- Data Visualization
- Dashboard Development

## Limitations

- Model performance depends on the quality and diversity of the training dataset.
- Email patterns may change over time.
- The model primarily analyzes textual content.
- Email attachments and sender authentication are outside the scope of this project.
- Similar email templates may remain across training and testing subsets.
- Some legitimate emails may be incorrectly flagged.
- Some phishing emails may remain undetected.
- Performance on independent, real-world email datasets remains unverified.

## Future Improvements

- Evaluate the model using newer and independent datasets.
- Compare additional machine learning algorithms.
- Explore transformer-based text classification.
- Investigate near-duplicate messages across dataset splits.
- Improve phishing detection recall.
- Evaluate different classification thresholds.
- Save and reload the complete machine learning pipeline.
- Develop an interactive prediction application using Gradio.
- Introduce additional model explainability techniques.
- Deploy the application on Hugging Face Spaces.

## Project Files

| File | Description |
|------|-------------|
| [Phishing_Email_Detection.ipynb](https://colab.research.google.com/drive/1G5HgUGWpSxAUT73I24mywggTxMbiwyWO?usp=sharing) | Complete Google Colab project notebook |
| README.md | Project documentation |
| .gitignore | Python file exclusion rules |

## Author

**Rohan Dube**

[GitHub Profile](https://github.com/Knocller)

---

Developed as a Machine Learning and Natural Language Processing project exploring email classification, defensive cybersecurity, predictive modeling, and model performance evaluation.
