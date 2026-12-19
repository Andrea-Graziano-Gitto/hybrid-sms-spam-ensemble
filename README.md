# Hybrid Weighted Ensemble for SMS Spam Classification

## Abstract

This project designs and evaluates a text-mining pipeline for distinguishing spam from legitimate SMS messages in an imbalanced dataset. It compares complementary text representations and classifiers, including Bag of Words and TF-IDF with Logistic Regression, TF-IDF with Multinomial Naive Bayes, and semantic representations based on GloVe embeddings. The workflow covers data exploration, preprocessing, model tuning, evaluation, error analysis, and a hybrid weighted ensemble that combines model probabilities using optimized weights and a decision threshold. Spam-class precision, recall, and F1-score receive particular attention.

## Mini preview

`SMS text → BoW / TF-IDF / GloVe → Logistic Regression / Naive Bayes → Hybrid weighted ensemble`

The complete analysis is in [`sms_spam_hybrid_ensemble.ipynb`](sms_spam_hybrid_ensemble.ipynb). Outputs have been cleared to avoid publishing message samples or run-specific data. The notebook expects the SMS Spam Collection file (`SMSSpamCollection.csv`) locally; it is not included in this repository. Dataset source: [UCI Machine Learning Repository — SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).

## Authors

- Alessio Manera
- Andrea Graziano Gitto
- Simone Angelo Vasilescu

## License

The original project code is provided under the [MIT License](LICENSE). The license does not apply to the separately sourced dataset or third-party software.
