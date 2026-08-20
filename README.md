# AI-Based Fake News Detection System

A machine learning system that classifies news articles as **Fake** or **Real** using Natural Language Processing (NLP) and TF-IDF.

Built for **APT3010: Introduction to Artificial Intelligence**

## Demo

[**Try the live app →**](#) https://fakenewsdataset2-docdbe8zn4ckk9vxrjjnff.streamlit.app/

The Streamlit app lets users paste a news article and get a **Fake/Real prediction with a confidence score**.

## How It Works

1. Clean and preprocess the article text
2. Convert text into numerical features using **TF-IDF**
3. Pass the features through the trained machine learning model
4. Return a **Fake or Real** prediction

## Dataset

The original datasets are \*\*not included in this repository\*\*.



The project combines three public fake-news datasets containing **30,244 articles**.

* **20,423 Fake**
* **9,821 Real**

The datasets were cleaned, standardised, and combined before training.



To recreate the dataset:



1\. Obtain public fake-news datasets containing article text and labels.

2\. Standardise them to the `text` and `label` format.

3\. Merge the datasets and check for missing values, duplicates, and class balance.

4\. Apply the preprocessing pipeline in `fake-news-detection.ipynb`.



## Models Tested

Five machine learning models were trained and compared:

* Multinomial Naive Bayes
* Logistic Regression
* Linear SVM
* Decision Tree
* Random Forest

### Best Model

**Logistic Regression** was selected based on its overall F1-score and balance between precision and recall.

The models were also retrained using `class\\\_weight="balanced"` after identifying the effect of class imbalance on predictions.

## Results

The selected model was tested on **50 completely unseen articles** across Politics, Health, Business, Sports, and Technology.

**Unseen-data accuracy: 68%**

The results showed that the model can identify common linguistic patterns associated with fake and real news, but struggles with unfamiliar topics and articles written in misleading styles.

## Deployment

The trained model was deployed as a **Streamlit web application**.

Users can:

* Paste an article
* Get a Fake/Real prediction
* View the prediction confidence
* See basic text statistics

## Limitations

The model evaluates the **language of an article**, not whether the information is factually true. It does not verify sources, authors, or external evidence.

Future improvements could include:

* Larger and more balanced datasets
* Source credibility features
* Transformer models such as BERT
* More extensive real-world testing

> \\\*\\\*Note:\\\*\\\* This project is a decision-support tool and not a replacement for professional fact-checking.

## Repository Structure

```text
fake-news-detector/
│
├── fake-news-detection.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── README.md
└── results/
    ├── confusion-matrix.png
    ├── f1-ranking.png
    └── precision-recall.png
```

## Tech Stack

**Python · Pandas · NumPy · Scikit-learn · NLTK · TF-IDF · Streamlit · Google Colab**

## Team — Group 5

* Faith Nduku
* Maxwell Kihiu
* Emmanuel Kaiga
* Owen Kirwa
* Beverly Chikoti



## My Contribution

**Faith Nduku**

I handled the **text preprocessing, training all five classifiers, computing evaluation metrics, and selecting Logistic Regression as the best-performing model based on F1-score**

## Author

**Faith Nduku**  
Software Engineering Student — USIU-Africa

