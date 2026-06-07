# 📩 SMS / Email Spam Classifier

A Machine Learning web app that detects whether an SMS or Email is **Spam** or **Not Spam**,
built with Python, scikit-learn, NLTK, and Streamlit.

---

## 🚀 Demo

Enter any SMS or email message → click **Predict** → instantly know if it's spam!

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|---|---|
| Language | Python 3.x |
| ML Model | Multinomial Naive Bayes (scikit-learn) |
| Vectorizer | TF-IDF (TfidfVectorizer) |
| NLP | NLTK (tokenization, stopwords, stemming) |
| Web App | Streamlit |
| Dataset | [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) |

---
## Live Demo  https://smsspamapp-con84hfdbzzp4u6chesfar.streamlit.app/


## 📁 Project Structure


sms-spam-classifier/
│
├── spam.csv                  # Dataset
├── sms_classifier.ipynb      # Training notebook (EDA + Model building)
├── sms_spam_classifier.py    # Streamlit web app
├── vectorizer.pkl            # Saved TF-IDF vectorizer
├── model.pkl                 # Saved trained model (MultinomialNB)
├── deploy on streamlit cloud
└── README.md


---

## ⚙️ How to Run Locally
streamlit run sms_spam_classifier.py
### 1. Clone the repo
bash
git clone https://github.com/Rishabh8467-tiwari/sms-spam-classifier.git
cd sms-spam-classifier


### 2. Install dependencies
bash
pip install streamlit scikit-learn nltk pandas numpy


### 3. Run the app
bash
streamlit run sms_spam_classifier.py


---

## 🧠 How It Works

1. **Data Cleaning** — Removed duplicates, dropped unnecessary columns, encoded labels (ham=0, spam=1)
2. **EDA** — Analyzed character count, word count, sentence count distributions
3. **Text Preprocessing** — Lowercase → Tokenize → Remove stopwords & punctuation → Stemming (PorterStemmer)
4. **Feature Extraction** — TF-IDF vectorization (max 3000 features)
5. **Model** — Compared 11 algorithms; selected **MultinomialNB** for its perfect precision (1.0) and high accuracy (~97.5%)
6. **Deployment** — Streamlit web interface

---

## 📊 Model Results (Best Models)

| Model | Accuracy | Precision |
|---|---|---|
| Multinomial NB | 97.49% | **100%** ✅ |
| SVC | 97.68% | 98.35% |
| Random Forest | 97.29% | 98.29% |

> MultinomialNB chosen because precision = 1.0 means **zero false positives** (no legitimate message marked as spam).

---

## 🔧 Dependencies


streamlit
scikit-learn
nltk
pandas
numpy


---

## 👨‍💻 Author

Made by Rishabh  as a first ML project.
