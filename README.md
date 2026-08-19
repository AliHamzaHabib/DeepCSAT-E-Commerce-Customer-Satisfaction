# DeepCSAT: E-Commerce Customer Satisfaction Score Prediction

## 🚀 Project Overview
In the highly competitive e-commerce sector, Customer Satisfaction (CSAT) is the cornerstone of brand loyalty and retention. Traditionally, businesses rely on post-interaction surveys, which suffer from low response rates and time lags that prevent timely service recovery. 

This project implements a robust, end-to-end **Deep Learning Artificial Neural Network (ANN)** to forecast CSAT scores in real-time based on customer support interaction metadata. By transitioning from reactive feedback to proactive intelligence, the model empowers operations teams to flag at-risk customer relationships instantly.

---

## 📊 Key Features & Methodology
- **Data Integrity & Cleaning:** Managed missing values across features, verified zero duplicate rows, and parsed datetime markers.
- **Feature Engineering & Preprocessing:** Extracted handling durations, normalized skewed numerical variables (`Item_price`, `connected_handling_time`), and applied custom class weights to mitigate heavy target polarization.
- **Deep Learning Architectures:** Developed, tuned, and compared multiple ANN architectures incorporating Dropout regularizations, Batch Normalization, and Softmax output layers for multi-class classification (CSAT scores 1–5).
- **Rigorous Validation:** Assessed performance using multi-class classification reports, confusion matrices, and **Stratified K-Fold Cross-Validation** to ensure generalizability on unseen data.

---

## 🛠️ Tech Stack & Libraries
- **Programming Language:** Python
- **Core Libraries:** Pandas, NumPy, Scikit-Learn
- **Deep Learning:** TensorFlow / Keras
- **Visualization:** Matplotlib, Seaborn

---

## 📁 Repository Contents
- `DeepCSAT_E_Commerce_Customer_Satisfaction_Score_Prediction.ipynb`: The complete end-to-end Jupyter notebook.
- `eCommerce_Customer_support_data.csv`: The underlying customer support dataset.
- `best_deep_csat_model.h5`: The saved weights and architecture of the optimized production ANN model.
- `DOCUMENTATION.md`: Comprehensive technical documentation detailing the data evaluation process, model architecture, metrics, and business impact.
