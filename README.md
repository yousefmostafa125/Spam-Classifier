# Spam Classifier 📧🚫

This project builds a Machine Learning model to classify messages as **Spam** or **Ham (Not Spam)**.  
It uses Natural Language Processing (NLP) techniques and classification algorithms to detect spam messages effectively.

---

## 🚀 Features
- Preprocessing of SMS/email text (cleaning, lowercasing, stopword removal).
- Feature extraction using **Bag-of-Words** / **TF-IDF**.
- Multiple machine learning models (Naive Bayes, Logistic Regression, etc.).
- Performance evaluation with confusion matrix and accuracy score.
- Ability to predict spam/ham for custom text input.

---

## 📂 Project Structure
```
spam_classifier.ipynb   # Main Jupyter Notebook
data/                   # (Optional) Dataset folder
models/                 # (Optional) Saved models
```

---

## 🛠 Installation
```bash
# Clone repository
git clone https://github.com/yourusername/spam-classifier.git
cd spam-classifier

# Install dependencies
pip install -r requirements.txt
```

---

## ▶️ Usage
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook spam_classifier.ipynb
   ```
2. Run all cells to:
   - Load dataset
   - Train classifier
   - Evaluate results
3. Modify the input text cell to test custom messages.

---

## 📊 Example
Input:  
```
"Congratulations! You've won a $1000 Walmart gift card. Click here to claim."
```

Output:  
```
Prediction: Spam
```

---

## ✅ Requirements
- Python 3.8+
- Jupyter Notebook
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- nltk

---
