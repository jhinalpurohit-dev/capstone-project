# DATA 110 Capstone Project – Lata Purohit

Machine learning capstone with three projects, one per level.

## Folder structure
| Folder | Contents |
|---|---|
| `basic/` | Password Generator (Python, `random`, `string`) |
| `intermediate/` | Customer Segmentation (K-Means, Hierarchical clustering) |
| `advanced/` | Sentiment Analysis of movie reviews (main research project) |
| `labs_and_assignments/` | Lab exercises and practice work from class (add your files here) |
| `report/` | Thesis report |

## Projects and key results
**Basic – Password Generator:** builds random passwords with at least one lowercase, uppercase, digit and symbol.

**Intermediate – Customer Segmentation:** K-Means and Ward hierarchical clustering on income and spend (synthetic data, 300 customers). Used the elbow method and silhouette score. With k = 4: K-Means silhouette 0.462, hierarchical 0.448.

**Advanced – Sentiment Analysis:** NLTK Movie Reviews (2,000 reviews). Pipeline: clean, remove stopwords, Porter stemming, TF-IDF. Test accuracy (400 reviews): Naive Bayes 82.8%, Logistic Regression 86.5%, Linear SVM 86.5%. 5-fold CV: 82.9%, 86.4%, 86.7%.

## How to run
```
pip install -r requirements.txt
jupyter notebook
```
Open any notebook and choose *Run All*. The advanced notebook downloads the NLTK data on first run.

## Notes
- Code is commented and prints results with `print()`.
- The intermediate dataset is synthetic; replace it with the class CSV if required.
