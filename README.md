# DataCenter-AI
# DataCenter AI: Cloud Incident Classification and Search

## Project Overview

DataCenter AI is a Natural Language Processing (NLP) project developed for CDS 321 at George Mason University. The project explores how machine learning and semantic search can help classify cloud infrastructure incidents and retrieve similar historical incidents.

The project was inspired by real-world data center operations and the potential for AI to improve incident analysis and information retrieval.

## Objectives

- Automatically classify cloud infrastructure incident reports.
- Retrieve similar historical incidents using text-based and semantic search.
- Compare machine learning models and evaluate their performance.
- Identify potential data leakage and improve evaluation reliability.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- TF-IDF
- Logistic Regression
- Linear SVM
- Sentence Transformers
- Matplotlib
- BeautifulSoup

## Dataset

The project uses 428 unique incident reports across seven categories from AWS, Microsoft Azure, and Google Cloud.

Dataset source: https://zenodo.org/records/14010282

## Key Results

| Metric | Result |
|---|---:|
| Best classification model | Balanced Linear SVM |
| Group-aware classification accuracy | 54.5% |
| Macro F1 score | 0.505 |
| TF-IDF Precision@3 | 66.7% |
| Semantic search Precision@3 | 46.7% |

## Key Findings

- More advanced models do not necessarily outperform simpler approaches.
- Data quality and repeated incident reports can significantly affect model evaluation.
- Group-aware splitting helps reduce potential training and testing data leakage.
- Human evaluation is valuable when assessing search relevance.

## Limitations

The dataset is relatively small, and the search evaluation is based on five queries. This project is an academic prototype and is not intended for production-level incident management.

## Running the Project

1. Clone this repository.
2. Install the required Python dependencies.
3. Open the Jupyter Notebook.
4. Ensure manual_relevance_review.csv is in the same directory as the notebook.
5. Run the notebook cells in order.

The notebook automatically downloads the public dataset when necessary.

## Academic Information

George Mason University  
CDS 321 — Applied Natural Language Processing
