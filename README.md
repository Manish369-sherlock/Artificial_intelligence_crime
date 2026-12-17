# AI Crime Classification

**A Django experiment comparing text classifiers on labeled URLs.** The project’s original name is *Artificial Intelligence Crime*. Its models learn from URL tokens and a four-class label. The application also displays model scores and category counts.

**Python · Django · pandas · scikit-learn · MySQL**

## What the model sees

The training code selects the `url` column from `Datasets.csv` and applies `CountVectorizer`. The target comes from `Label`. The dataset also contains lengths, IP addresses and ports, but the training matrix uses URL text alone.

| Label | Category in the application | Rows in the checked-in CSV |
| ---: | --- | ---: |
| 0 | Social Engineering | 4,490 |
| 1 | Misinformation | 4,380 |
| 2 | Hacking | 1,494 |
| 3 | Autonomous weapon systems | 1,066 |
| | **Total** | **11,430** |

These names reflect the dataset’s labels. A predicted category does not establish intent, criminal activity or the safety of a URL.

## Two different model paths

**Model comparison.** The [service provider view](artificial_intelligence_crime/Service_Provider/views.py) splits the vectorized data 80/20, trains Multinomial Naive Bayes, an Extra Tree, a linear SVM, logistic regression and a decision tree, and saves accuracy values for display.

**Single URL prediction.** The [user view](artificial_intelligence_crime/Remote_User/views.py) trains a voting classifier using four estimators. It transforms the submitted URL with the fitted vocabulary and stores the result through the [Django models](artificial_intelligence_crime/Remote_User/models.py).

## Reproduce the class counts

From the repository root, run this read-only check with Python 3. It uses the standard library and does not open any of the URLs.

```python
import csv
from collections import Counter
from pathlib import Path

path = Path("artificial_intelligence_crime/Datasets.csv")
with path.open(encoding="utf-8-sig", newline="") as source:
    counts = Counter(row["Label"] for row in csv.DictReader(source))

print(sorted(counts.items()))
print(sum(counts.values()))
```

## Interpreting the results

- The vocabulary is fitted **before** the train/test split. For a clean evaluation, split raw rows first and fit the vectorizer on training data only.
- The split has no fixed seed. Scores can change across runs. Report per-class recall and macro F1 alongside accuracy because the class counts differ.
- The prediction view trains during a request. Include training time when assessing its response time.

## Running the historical web app

Use a fresh, isolated environment. The repository includes a machine-specific virtual environment and no pinned dependency manifest. The [URL configuration](artificial_intelligence_crime/artificial_intelligence_crime/urls.py) uses the legacy `django.conf.urls.url` API. Review compatibility before selecting Django, a MySQL driver, pandas, scikit-learn and xlwt.

Review the [database schema](Database/artificial_intelligence_crime.sql) and [Django settings](artificial_intelligence_crime/artificial_intelligence_crime/settings.py) before creating a local test database. Use synthetic records and local credentials. Launch from the application directory so relative CSV paths resolve.

```sh
cd artificial_intelligence_crime
python manage.py check
python manage.py runserver 127.0.0.1:8000
```

Training writes `Results.csv` and updates the database. Run experiments in a working copy if you need to preserve previous results.

