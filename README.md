🏥 Predicting Hospital Readmissions Using Machine Learning
📌 Project Type
Supervised Machine Learning – Binary Classification

👤 Author
Sarathraj R

📄 Project Summary
Hospital readmissions within 30 days significantly burden healthcare systems, leading to increased costs and poorer patient outcomes. This project develops a machine learning model to predict 30-day hospital readmissions using patient demographics and clinical features. The solution supports healthcare providers in identifying high-risk patients and taking proactive steps to reduce readmissions.

🎯 Business Objective
To build a predictive model that flags patients at risk of 30-day readmission, enabling:

Hospitals to reduce avoidable readmissions and associated penalties (e.g., U.S. HRRP)

Clinicians to tailor post-discharge care

Patients to receive timely and focused interventions

🌍 Real-World Impact
Hospitals: Lower readmission rates, reduced costs, improved compliance

Healthcare Providers: Early identification of high-risk patients for proactive care

Patients: Better outcomes, reduced complications, fewer unnecessary readmissions

🧠 Key Skills Demonstrated
Data wrangling & cleaning (handling nulls, encoding clinical variables)

Exploratory Data Analysis (EDA) with visual insights

Feature engineering and selection (e.g., VIF, domain-driven selection)

Supervised learning using Logistic Regression, Random Forest, and XGBoost

Model evaluation (Precision, Recall, F1-Score, ROC-AUC)

Interpretation and communication of results for clinical relevance

📊 Model Highlights
Metric	Training Set	Testing Set
Accuracy	92%	90%
ROC-AUC	72%	66%
Readmission Class Recall	95%	81%
Readmission Class F1-Score	62%	49%
Best Model	✅ XGBoost	✅ XGBoost

🏆 XGBoost was selected as the final model due to its balance of accuracy, recall, and robustness on both training and testing data.

🧪 Technologies Used
Python (Pandas, NumPy, Matplotlib, Seaborn)

Scikit-learn (model building, metrics)

XGBoost

Jupyter Notebook

🚀 How to Run
Clone the repository

Install dependencies from requirements.txt (optional)

Run the Jupyter notebook: Predicting_Hospital_Readmissions.ipynb

📁 Folder Structure
Copy
Edit
📦Predicting_Hospital_Readmissions
 ┣ 📜Predicting_Hospital_Readmissions.ipynb
 ┗ 📜README.md
✅ Future Work
Improve precision for "Readmission" class via cost-sensitive learning

Deploy model using Flask or Streamlit

Integrate real-time EHR data (FHIR-compatible pipeline)
