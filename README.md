# NLP-Based Twitter Sentiment Analysis

A collaborative NLP and machine-learning project that classifies tweets into four categories: **Positive, Negative, Neutral, and Irrelevant**.

The project compares classical machine-learning approaches using TF-IDF features with a deep-learning approach using Word2Vec document embeddings.

## Project workflow

1. Explore and clean the Twitter Entity Sentiment Analysis dataset.
2. Preprocess tweet text, including missing values, duplicates, URLs, and text normalisation.
3. Represent text using TF-IDF and Word2Vec.
4. Train and compare classical machine-learning and deep-learning models.
5. Evaluate performance using multiple classification metrics.

## Models and representations

| Model | Text representation |
|---|---|
| Logistic Regression | TF-IDF |
| Linear SVM | TF-IDF |
| Feed-forward neural network | 100-dimensional Word2Vec document embeddings |

The deep-learning implementation uses dense layers, ReLU activations, dropout, early stopping, and learning-rate reduction.

## Dataset

**Twitter Entity Sentiment Analysis** dataset, available on Kaggle:

https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis

The dataset contains tweet text and sentiment labels. Refer to the dataset provider's terms before redistributing the data.

## Evaluation

The project considers:
- Accuracy
- Precision and recall
- F1-score
- ROC-AUC
- Precision-Recall AUC
- Confusion matrices and classification reports

The Linear SVM achieved approximately **70.03% accuracy** in the reported evaluation. The notebook contains the implementation and further model-comparison work; results should be interpreted in the context of the chosen split and class distribution.

## My contribution

This was a team project. My documented contributions included:
- Data loading and exploratory data analysis
- Data cleaning and NLP preprocessing
- Classical machine-learning implementation

The deep-learning implementation, model evaluation, ROC/PR analysis, and final model comparison were contributed by my teammate, as recorded in the project work.

## Tech stack

Python, pandas, NumPy, NLTK, scikit-learn, Gensim/Word2Vec, TensorFlow/Keras, Matplotlib, Seaborn, and Jupyter/Google Colab.

## Run locally

Install the libraries used by the notebook:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn gensim tensorflow
```

Open `NLP_Parallel_Project.ipynb` in Jupyter Notebook or JupyterLab and follow the notebook cells. Dataset access may need to be configured separately.
