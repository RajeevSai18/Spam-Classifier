# 📧 Spam Classifier – Naive Bayes

A lightweight, from-scratch implementation of a Naive Bayes spam detector for email messages.

Given a sparse bag-of-words dataset, the script learns class priors and word likelihoods with Laplace smoothing and predicts spam vs ham for each message.

# ✨ Highlights

- Classic Multinomial Naive Bayes with Laplace (α) smoothing

- Works on a simple, line-based sparse format (email ID, label, word:count …)

- Minimal dependencies; single Python script

- Outputs predictions to a CSV-like text file (one label per line)

- Optionally prints a confusion matrix for evaluation if test labels are present (via sklearn.metrics.confusion_matrix)

## 📦 Dataset Format

Each line represents an email with space-delimited fields:

1. Email ID

2. Label (spam or ham)

3. Then multiple token:count pairs (e.g., offer:2 click:1 free:1)

The dataset is a subset of the 2005 TREC Public Spam Corpus; both train and test follow the same format.

## Output

- The script writes predictions (ham/spam) line-by-line to the output file (e.g., q2_output.csv).

- If gold labels exist for the test set inside the provided input, the script also prints a confusion matrix (via sklearn.metrics.confusion_matrix) to the console.

# 🔹 Real-World Relevance

The Spam Classifier – Naive Bayes project demonstrates how machine learning can be applied to automated text classification, a technique that powers many real-world systems today. By analyzing word frequencies and patterns, the classifier predicts whether a message is spam or ham (not spam).

Practical applications include:

- Email Security: Filtering out spam, scams, and phishing attempts from user inboxes.

- Fraud Detection: Identifying suspicious messages and protecting users from malicious attacks.

- Text Categorization: Extending beyond spam detection to classify product reviews, customer feedback, or social media posts.

- Real-Time Performance: Efficiently processes large datasets and streams of incoming data, making it scalable for live applications.

✅ In short, this project provides a lightweight yet powerful machine learning approach that directly translates to real-world systems used in email filtering, cybersecurity, and NLP-driven automation.
