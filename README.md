# Fake News Detection with Machine Learning and Blockchain-Based Record Verification

This repository documents an experimental framework for binary fake news classification using supervised machine learning and TF–IDF features. A follow-up experiment removes a publisher marker from the news text and compares Random Forest with XGBoost. The selected XGBoost model produces prediction metadata and SHA-256 hashes for record integrity verification.

Machine learning predicts whether an article belongs to the fake or real class. Hash-based verification checks whether registered text has changed; it does not independently establish whether news is true.

## Repository contents

| File or directory | Purpose |
| --- | --- |
| `fake_news_detection.ipynb` | Google Colab notebook containing the training, testing, evaluation and hash demonstrations |
| `requirements.txt` | Python dependencies |
| `Dataset/` | Input files, `Fake.csv` and `True.csv` (or obtain them separately from the authorized dataset source) |
| `Results/` | Model comparison and prediction CSV files |
| `Models/` | Serialized TF–IDF vectorizers and trained classifiers |
| `Figures/` | Experimental plots |
| `SmartContract/` | Reserved for the separate Solidity smart contract, if supplied |

Dataset, results, models and figures may be distributed separately. The supplied project archive does not include a Solidity source file.

## Dataset

The input consists of two English news CSV files with the columns `title`, `text`, `subject` and `date`. Labels are assigned by input file:

| Input | Label | Original records |
| --- | ---: | ---: |
| Fake.csv | 0 | 23,481 |
| True.csv | 1 | 21,417 |
| Total | | 44,898 |

The recorded run removed 209 identical rows, leaving 44,689 records, and used a stratified 80/20 split (seed 42): 35,751 training and 8,938 testing samples. The dataset's original attribution, download location and redistribution terms must be confirmed by the authors before publishing its contents. The raw CSV files and their ZIP copy need not both be included.

## Execution in Google Colab

1. Download the notebook or open it from GitHub in Google Colab.
2. Install the dependencies if they are not already available:

   ```python
   %pip install -r requirements.txt
   ```

   Upload the requirements file to the active Colab working directory before running this command, or install the listed packages individually. The notebook also includes XGBoost installation cells.
3. Mount Google Drive when prompted.
4. Place the dataset ZIP (named exactly `archive (2).zip`, containing `Fake.csv` and `True.csv` at its root) in `MyDrive/`. The notebook copies and extracts it into `MyDrive/FakeNews_Project_Files/Dataset/`. If the two CSV files are already in that folder, skip the ZIP-copy and extraction cells.
5. Run the experimental cells in order. Outputs are written to the project directories in Google Drive. Some plot cells save files to the Colab working directory and initiate a browser download.

The notebook uses Google Colab-specific Drive and download functions. Local Jupyter execution requires adapting these paths and functions. The original environment package versions were not recorded; exact numerical reproduction across different versions is not guaranteed.

## Experimental workflow

1. Assign binary labels, merge the two datasets, and remove identical rows.
2. Concatenate title and text; convert to lowercase; remove URLs, HTML tags, non-letter characters and excess whitespace.
3. Perform the stratified split.
4. Fit TF–IDF on training text only (maximum 5,000 features, English stop words, unigram and bigram features, minimum document frequency 2); transform the test set without refitting.
5. Train Logistic Regression, Multinomial Naive Bayes, Linear SVM, Random Forest and XGBoost.
6. Evaluate accuracy, precision, recall, F1-score, ROC-AUC, Matthews correlation coefficient, log loss when probability estimates are available, training time and confusion matrix counts. Precision, recall and F1 use label 1 (real news) as the positive class.
7. Repeat the experiment for Random Forest and XGBoost after applying the publisher-marker removal function and fitting a fresh TF–IDF vectorizer.
8. Save the selected XGBoost model, its vectorizer, predictions and confidence values; demonstrate record hashing.

## Recorded results

The following values are from the supplied notebook outputs and the recorded comparison CSV; they are not newly reproduced results.

### Standard evaluation

| Classifier | Accuracy | F1-score | ROC-AUC |
| --- | ---: | ---: | ---: |
| Random Forest | 0.9987 | 0.9986 | 0.9999 |
| XGBoost | 0.9982 | 0.9981 | 0.9998 |
| Linear SVM | 0.9968 | 0.9966 | 0.9997 |
| Logistic Regression | 0.9889 | 0.9884 | 0.9991 |
| Multinomial Naive Bayes | 0.9420 | 0.9392 | 0.9853 |

### Publisher-marker removal experiment (called source-neutral in the notebook)

| Classifier | Accuracy | F1-score | ROC-AUC | MCC |
| --- | ---: | ---: | ---: | ---: |
| XGBoost | 0.9887 | 0.9881 | 0.9993 | 0.9774 |
| Random Forest | 0.9871 | 0.9865 | 0.9993 | 0.9743 |

Random Forest leads the standard experiment by F1-score; XGBoost leads the publisher-marker removal experiment and is selected for the hash demonstration.

## Record verification

The final prediction export contains the processed news text, true label, predicted label, estimated probability of the real class, and confidence (the larger of the two class probabilities). The notebook uses SHA-256 on a UTF-8 encoded processed news record and repeats hashing after modifying text. Confidence is scaled to an integer by multiplying by 1,000,000 and rounding.

This is a Python-side hash demonstration only. The provided notebook does not compile, deploy or call a Solidity smart contract, register records on a blockchain, or record transaction receipts. Separate Solidity source, deployment details, and on-chain verification evidence are needed to reproduce those parts of the paper.

## Reproducibility notes

- The data split is fixed by random seed 42. There is one recorded split, not a repeated-run evaluation.
- Exact duplicates across all input columns are removed before splitting; near-duplicate or event-level leakage is not ruled out.
- The marker-removal function removes the token Reuters. Its uppercase dateline pattern is applied after lowercasing and punctuation removal, so the experiment cannot establish that all publisher clues were removed.
- Model selection uses the reported test-set experiments. The supplied code has no independent validation split; results should be interpreted accordingly.
- Some plotting cells use fixed recorded values; the displayed confusion matrix refers to standard XGBoost, not the publisher-marker removal model. When rerunning experiments, regenerate plots using the new result tables.
- Serialized models should only be loaded from a trusted source.

## Citation and data access

If using this framework, cite the associated research paper once the authors have added its final bibliographic details. The authors should provide the original dataset citation and authorized access link, and check its redistribution terms before making raw text or prediction exports containing news text public.
