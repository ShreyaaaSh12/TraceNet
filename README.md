# TraceNet — Detect. Cluster. Investigate.

**An AI-assisted Bitcoin wallet investigation system combining machine learning, behavioural clustering and adaptive investigation insights.**

## Overview

TraceNet identifies potentially suspicious Bitcoin wallet behaviour and helps investigators explore behavioural patterns through machine learning and unsupervised learning.

Built using the Elliptic++ Actors Dataset, the system combines XGBoost-based wallet risk prediction, DBSCAN clustering and Adaption-powered investigation assessments.

## Key Features

- **Wallet Risk Prediction:** XGBoost classifier estimates the likelihood of a wallet belonging to the illicit class.
- **Behavioural Clustering:** DBSCAN groups wallets with similar behavioural characteristics.
- **AI-assisted Investigation:** Adaption generates enhanced, structured investigation assessments from wallet features and model predictions.
- **Interpretable Results:** Provides model scores and cluster-level insights to support investigation prioritisation.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Unsupervised Learning | DBSCAN |
| Dimensionality Reduction | PCA |
| AI Adaptation | Adaption |
| Model Hosting | Hugging Face |
| Notebook Platform | Google Colab, Kaggle |

## Dataset

**Elliptic++ Actors Dataset**

The project uses wallet-level behavioural features and associated labels.

Classes:
- `1` — Illicit
- `2` — Licit
- `3` — Unknown

The current supervised experiment uses labelled licit and illicit wallets.

## Model Performance

Preliminary results on a random stratified train-test split:

| Metric | Result |
|---|---:|
| PR-AUC | 0.9322 |
| ROC-AUC | 0.9925 |
| Illicit-class Recall | 95% |
| Illicit-class Precision | 56% |

The model prioritises recall, helping identify potentially suspicious wallets, while acknowledging the associated false-positive rate.

## Clustering Results

DBSCAN was applied to a 20,000-wallet sample after feature scaling and PCA dimensionality reduction.

- Number of detected clusters: 40
- Noise points: 1,668
- Largest notable cluster: 2,145 wallets
- Illicit proportion in that cluster: 28.48%

Clustering indicates behavioural similarity and does not establish common ownership or criminal activity.

## Adaption Integration

TraceNet uses Adaption to generate enhanced wallet investigation assessments.

- Prepared and uploaded 200 structured examples.
- Completed the dataset adaptation workflow.
- Retrieved 200 processed examples containing enhanced investigation assessments.

This workflow complements the XGBoost classifier; it does not replace or retrain the classifier.

## Project Resources

- **GitHub:** https://github.com/ShreyaaaSh12/NitiShastra
- **Kaggle:** https://www.kaggle.com/code/rheaam/tracenet
- **Hugging Face:** https://huggingface.co/RheaaaaM/TraceNet-XGBoost

## Limitations

- Evaluation currently uses a random train-test split rather than temporal or external validation.
- False-positive predictions require human review.
- DBSCAN results are based on a sampled subset.
- Model predictions are risk indicators, not proof of illicit activity.
- The prototype is intended for investigation support, not autonomous enforcement.

## Future Scope

- Temporal validation and broader model evaluation.
- Transaction graph analysis and wallet relationship exploration.
- Interactive investigation dashboard.
- Integration of additional blockchain intelligence sources.
- Improved explanation of individual wallet risk predictions.

## Disclaimer

TraceNet is an experimental research prototype. Its predictions should be treated as investigative leads and must not be interpreted as definitive evidence of criminal activity.
