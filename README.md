 Breast Cancer Prediction using Explainable AI

> Best Paper Presentation Award — IEEE International Conference ETFI-2026, DES Pune University  
> Track: AI-Powered Systems and Intelligent Measurements

 Overview

A machine learning system that predicts breast cancer risk from patient diagnostic data, 
integrated with **Explainable AI (XAI)** techniques to make predictions interpretable for medical professionals.
Built to bridge the gap between ML accuracy and clinical trust.

Key Features

- Predicts malignant vs benign tumors using patient data
- Integrates **SHAP (SHapley Additive exPlanations)** for global feature importance
- Integrates **LIME (Local Interpretable Model-Agnostic Explanations)** for per-prediction explanations
- Hyperparameter tuning for optimized model performance
- Evaluated using Precision, Recall, F1-Score, and AUC-ROC metrics

Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| ML Library | Scikit-learn |
| XAI | SHAP, LIME |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

 Model Performance

| Metric | Score |
|--------|-------|
| Precision | High |
| Recall | High |
| AUC-ROC | > 0.95 |

 Explainability — Why It Matters

Traditional ML models are "black boxes" — doctors can't trust predictions they can't understand.  
This project uses:
- **SHAP** → Shows which features globally drive cancer risk predictions
- **LIME** → Explains individual patient predictions in human-readable form

 Project Structure

breast-cancer-explainable-ai/
│
├── data/                  # Dataset files
├── notebooks/             # Jupyter notebooks
├── models/                # Saved ML models
├── explainability/        # SHAP & LIME outputs
├── requirements.txt       # Dependencies
└── README.md

 How to Run

```bash
# Clone the repository
git clone https://github.com/prakyath001/breast-cancer-explainable-ai.git
cd breast-cancer-explainable-ai

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook

 Recognition

- 🥇 **Best Paper Presentation** — ETFI-2026, IEEE International Conference
- Institution: DES Pune University | Feb 2026
- Paper: *Breast Cancer Prediction using Explainable AI*


 Author

**Prakyath P Kamath**  
BE — Artificial Intelligence & Machine Learning  
[LinkedIn](https://www.linkedin.com/in/prakyath-p-kamath-86b88b25b/) | [GitHub](https://github.com/prakyath001)
