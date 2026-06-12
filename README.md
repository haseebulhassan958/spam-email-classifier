# 📧 Spam Email/SMS Classifier

A machine learning web app that classifies messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing and Naive Bayes algorithm.

## 🚀 Demo

![App Screenshot](screenshot.png)

## 🛠️ Tech Stack

- **Python**
- **scikit-learn** - Machine Learning model (Multinomial Naive Bayes)
- **NLTK** - Text preprocessing (stopword removal, stemming)
- **Pandas** - Data handling
- **Streamlit** - Web interface

## 📊 Dataset

[SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) - 5,572 messages labeled as spam or ham.

## 🔍 How It Works

1. Text preprocessing: lowercase conversion, removing punctuation/numbers, removing stopwords, stemming
2. TF-IDF vectorization to convert text into numerical features
3. Multinomial Naive Bayes model for classification
4. Streamlit interface for real-time predictions

## 📈 Model Performance

- **Accuracy:** ~96.7%
- **Precision (Spam):** 100%
- **Recall (Spam):** 76%

## 💻 Installation & Usage

```bash
# Clone the repository
git clone https://github.com/haseebulhassan958/spam-email-classifier.git
cd spam-email-classifier

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

## 📁 Project Structure

```
spam-email-classifier/
├── app.py                  # Streamlit web app
├── spam_classifier.ipynb   # Model training notebook
├── spam_model.pkl          # Trained model
├── tfidf_vectorizer.pkl    # TF-IDF vectorizer
├── requirements.txt
└── README.md
```

## 🔮 Future Improvements

- Try other algorithms (SVM, Random Forest)
- Add deep learning approach (LSTM)
- Deploy on Streamlit Cloud / Hugging Face Spaces
