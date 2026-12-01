# SMS Spam Detection Using Machine Learning

## About the Project

This is my AI semester project. The main purpose is to identify whether an SMS message is Spam or a normal message (Ham).

I used Machine Learning techniques to train a model that can check SMS messages and predict their category.

## Dataset

For this project, I used the SMS Spam Collection dataset from the UCI Machine Learning Repository.

- Total messages: 5,572
- Messages after removing duplicates: 5,169
- Two categories: Spam and Ham

**Dataset Link:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## Tools and Libraries

- Python
- Pandas
- Scikit-learn
- Google Colab
- TF-IDF
- Naive Bayes
- Logistic Regression

## What I Did in This Project

1. Loaded the SMS dataset.
2. Checked the data and removed duplicate messages.
3. Cleaned the text messages.
4. Divided the data into training and testing sets.
5. Used TF-IDF to convert text into numerical values.
6. Trained two models: Naive Bayes and Logistic Regression.
7. Compared their performance.
8. Tested the final model with new SMS messages.

## Results

I tested both models and got the following results for Naive Bayes:

| Metric | Result |
|---|---:|
| Accuracy | 97.58% |
| Spam Precision | 100% |
| Spam Recall | 80.92% |
| Spam F1-Score | 89.45% |

Naive Bayes gave better results than Logistic Regression in my experiments.

## Files in This Repository

- `Ai_project_12_2.ipynb` — My project notebook containing the code and experiments.
- `spam_model (1).pkl` — Saved trained model.
- `tfidf_vectorizer (1).pkl` — Saved TF-IDF vectorizer.

## Limitations

The model is not perfect. Sometimes it may classify a spam message as normal, especially when the message is very short or contains unfamiliar words. Its results may also be different on new real-world messages.

## Responsible AI

This project is made for learning purposes. Users should not depend completely on its predictions because some spam messages can be missed.

## AI Assistance

AI tools were used for coding guidance and debugging. I reviewed and tested the code and results.

## How to Run

1. Download the notebook and both model files from this repository.
2. Open the notebook in Google Colab.
3. Upload the SMS Spam Collection dataset.
4. Run the notebook cells one by one.

## Author

AI Semester Project — SMS Spam Detection
