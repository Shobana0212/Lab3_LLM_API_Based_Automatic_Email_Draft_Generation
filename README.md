# Benchmark-Aligned Multi-Dataset Email Classification and LLM API-Based Automatic Email Draft Generation

**Course:** MDI3003 – Advanced Predictive Analytics  
**Lab:** Lab 03  
**Student Name:** Shobana Balusamy  
**Registration Number:** 23MID0212  

---

# Project Overview

This project implements an intelligent email assistance system that combines traditional machine learning techniques with Large Language Model (LLM) based automatic email draft generation.

The project benchmarks multiple supervised machine learning classifiers on three email datasets using a common preprocessing pipeline based on TF-IDF feature extraction. The best-performing model is integrated with an LLM API to generate professional email response drafts while maintaining privacy, security, and human oversight.

---

# Repository Structure

```
Project/
│
├── Dataset/
│   ├── Business_Intent.csv
│   ├── Enron.csv
│   └── SpamAssassin.csv
│
├── Notebooks/
│   ├── 01_*.ipynb
│   ├── ...
│   └── 41_Train_BiLSTM.ipynb
│
├── Outputs/
│   ├── Figures/
│   ├── Results/
│   └── Models/
│
├── Report/
│   ├── Report.docx
│   └── Report.pdf
│
├── requirements.txt
└── README.md
```

---

# Software Requirements

- Python 3.10 or above
- Jupyter Notebook / VS Code
- Git
- Internet connection (for LLM API)

---

# Python Libraries

Install the required packages using:

```bash
pip install -r requirements.txt
```

Required packages include:

```
numpy
pandas
matplotlib
scikit-learn
nltk
joblib
tensorflow
keras
requests
python-dotenv
openai
```

---

# Environment Setup

Create a virtual environment.

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# Secure API Key Setup

**Do NOT hardcode API keys inside notebooks or source files.**

Create a file named

```
.env
```

Add the API key.

```
OPENAI_API_KEY=your_api_key_here
```

Load the key inside Python.

```python
from dotenv import load_dotenv
import os

load_dotenv()

API_KEY = os.getenv("OPENAI_API_KEY")
```

The `.env` file should never be committed to GitHub.

Add the following to `.gitignore`

```
.env
```

---

# Execution Steps

Run the notebooks sequentially.

1. Load datasets
2. Dataset auditing
3. Exploratory Data Analysis
4. Text preprocessing
5. TF-IDF feature extraction
6. Create train-test split
7. Train benchmark models
8. Evaluate models
9. Select best classifier
10. Hyperparameter tuning
11. Cross-validation
12. Cross-dataset evaluation
13. BiLSTM training
14. LLM API integration
15. Automatic email draft generation

---

# Machine Learning Models

The project benchmarks:

- Dummy Classifier
- Multinomial Naive Bayes
- Complement Naive Bayes
- Logistic Regression
- Linear SVM
- BiLSTM with Trainable Embeddings

---

# Evaluation Metrics

The following metrics are used:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Weighted F1-score
- Confusion Matrix
- Classification Report
- Cross Validation

---

# LLM Email Draft Generation

The best-performing classifier predicts the email category.

The predicted class and cleaned email content are supplied to the LLM API to generate a professional email response draft.

Generated drafts are intended only as suggestions and must be reviewed by the user before sending.

---

# Security Considerations

- API keys are stored using environment variables.
- No API keys are included in the repository.
- Sensitive information should be removed before sending prompts.
- Generated emails require human approval.
- Automatic email sending is not implemented.

---

# Reproducibility

The project follows reproducible experimentation by:

- Fixed random seed (42)
- Leakage-safe preprocessing
- TF-IDF fitted only on training data
- Consistent train-test split
- Standard benchmark evaluation

---

# Limitations

- Performance depends on dataset quality.
- TF-IDF ignores deep contextual semantics.
- LLM responses depend on API availability.
- Internet connection is required for email draft generation.
- Human verification is required before sending generated emails.
- API usage may incur service costs.

---

# Future Improvements

- Transformer-based models (BERT, RoBERTa)
- Multilingual email classification
- Retrieval-Augmented Generation (RAG)
- Gmail / Outlook integration
- Attachment understanding
- Email prioritization
- Active learning for continuous improvement

---
# License

This project was developed for academic purposes as part of the course **MDI3003 – Advanced Predictive Analytics**.
