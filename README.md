# 🏥 Community Clinic Resource Optimizer: ER Wait Time Prediction

## 📌 Project Overview
Overcrowding and unpredictable wait times in emergency rooms and community clinics lead to severe resource strain and patient walkouts. Bridging the gap between clinical operations and data science, this project uses machine learning to predict patient wait times based on admission metrics. 

By anticipating peak bottlenecks, facility managers can proactively optimise staffing, prioritize patient flow, and ultimately improve healthcare access.

## 🧰 Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Random Forest Regressor)
* **Environment:** Jupyter Notebook / Google Colab

## 📊 The Dataset
This project utilises a simulated ER patient flow dataset. Even it is synthetic, it mirrors real-world triage and staffing dynamics. 
* **Key Features:** `TriageLevel` (1-5), `Shift` (Morning, Afternoon, Night), `Age`, `StaffOnDuty`, `Walkout_YN`.
* **Target Variable:** `WaitTime_Mins`

## ⚙️ Methodology & Pipeline
1. **Data Cleaning & Preprocessing:** * Validated data integrity (0 null values).
   * Converted text-based arrival times into machine-readable numeric formats.
   * Applied One-Hot Encoding and categorical mapping to prepare features for the algorithm.
2. **Exploratory Data Analysis (EDA):**
   * Visualized the correlation between clinical Triage Levels and Wait Times to validate the dataset against real-world medical logic (e.g., Triage 1 patients experiencing near-zero wait times).
3. **Model Training:** * Implemented an 80/20 train-test split.
   * Trained a `RandomForestRegressor` to capture the complex, non-linear relationships between staffing, time of day, and patient acuity.

## 🏆 Results & Performance
The model was evaluated using **Mean Absolute Error (MAE)** to determine the average variance between predicted wait times and actual wait times.

* **Final MAE:** `1.17 minutes`
* **Interpretation:** The model can predict a patient's wait time with a margin of error of just over 1 minute. While real-world clinical data introduces more noise, this pipeline successfully demonstrates the ability to accurately forecast operational bottlenecks based on intake symptoms and shift data.

## 🚀 Future Scope
* **Frontend Integration:** Build a responsive web interface where triage nurses can input patient data and receive live wait-time predictions.
* **Real-World Data Testing:** Retrain the model using anonymised, real-world hospital operational data to test robustness against higher variance.
