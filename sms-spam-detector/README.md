# SMS Spam & Scam Detector

A machine learning project that classifies SMS messages as **spam** or **ham**
(legitimate) using NLP and traditional machine learning.

## Dataset
SMS Spam Collection (UCI), as shared on Kaggle:
https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

- 5,572 messages originally; 5,169 after removing 403 duplicates
- Imbalanced: about 87% ham and 13% spam

## Approach
1. Data inspection and cleaning
2. Exploratory data analysis
3. Text preprocessing (placeholder tokens for URLs, phone numbers, currency and numbers)
4. TF-IDF features
5. Model training and comparison (in progress)

## Results so far
| Model | Spam precision | Spam recall | Spam F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Naive Bayes + TF-IDF (threshold 0.5) | 0.99 | 0.78 | 0.87 | 0.9907 | 0.972 |

Lowering the decision threshold to 0.2 to 0.3 raised spam recall to about 0.88 to 0.93.

## Project Structure
- `data/`: the dataset
- `notebooks/`: analysis notebooks
- `src/`: reusable code (coming soon)
- `models/`: saved models
- `reports/`: figures and written reports

## How to Run
pip install -r requirements.txt
Then open the notebook in `notebooks/` with Jupyter.

## Limitations
The data is from the 2000s and mostly UK-style spam, so the model may miss
modern or local scam messages.

## Author
Omotosho Olaoluwa