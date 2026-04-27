# IntrusionZero: Network Intrusion Detection System

**IntrusionZero** is an end-to-end Machine Learning pipeline designed to identify and classify network security threats with high precision. By leveraging the **NSL-KDD dataset**, this project implements a multi-model ensemble to detect anomalies in network traffic, optimized for real-time performance through PCA dimensionality reduction and a Flask-based deployment.

## Key Features
- **High-Accuracy Classification:** Achieved **99.17% accuracy** using XGBoost and Random Forest.
- **Dimensionality Optimization:** Reduced feature space from **122 to 20 principal components** using PCA, maintaining high variance with low latency.
- **Production Ready:** Pre-trained models and preprocessing scalers exported via `joblib` for instant inference.
- **Web Interface:** A Flask-powered dashboard for uploading traffic logs and receiving instant "🚨 ATTACK" or "✅ NORMAL" classification.

## Performance Benchmark
| Model | Accuracy | ROC-AUC |
| :--- | :--- | :--- |
| **XGBoost** | **99.17%** | **0.999** |
| Random Forest | 99.12% | 0.998 |
| Voting Classifier | 99.10% | 0.998 |

## Installation & Setup
1. **Clone the Repo:** `git clone https://github.com/Sameer-Hashemi/IntrusionZero.git`
2. **Install Deps:** `pip install -r requirements.txt`
3. **Run App:** `python app_flask.py`
4. **Test:** Upload `data/sample_traffic.csv` to the dashboard.

## Authors
* **Ahmed Sameer Hashemi** & **Abdul Hadi**
* Riphah International University
