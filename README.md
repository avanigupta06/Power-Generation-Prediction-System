# 🏭 Power Generation Prediction & Optimization System – NTPC Internship Project  

This project was developed during my internship at **NTPC (National Thermal Power Corporation)**, where I worked with real power plant data to build a **machine learning system** that not only predicts power generation (**GG4_MW**) but also **optimizes plant parameters** to achieve target outputs.  

---

## 🔍 Project Overview  

- **🧠 Goal**: Predict and optimize power generation (GG4_MW) using real-time plant sensor data.  
- **📊 Data**: 744 samples × 108 operational features (temperatures, pressures, flow rates, etc.)  
- **⚙️ Models**:  
  - Random Forest Regressor ✅ (Best performer – **R² = 0.9977, RMSE = 0.9, MAE = 0.61**)  
  - Compared with XGBoost and SVR  
- **🛠 Optimization**: Integrated **Bayesian Optimization** to recommend the best parameter settings for a **target power output range**.  

---

## 🧹 Data Preprocessing  

- Converted object columns → **numeric (float/int)**  
- Handled **missing values** (mean imputation)  
- Removed **duplicates, infinities, and noise**  
- Performed **feature selection** (reduced from 108 → 11 critical features)  
- Visualized using **heatmaps, boxplots, and histograms**  
- Train-test split (80-20)  

---

## 🤖 Model Training & Evaluation  

- Trained **RandomForestRegressor** as final model  
- Evaluation Metrics:  
  - **R² Score**: 0.9977  
  - **RMSE**: 0.9  
  - **MAE**: 0.61  
- Feature importance analysis revealed key drivers like **ECO IN FW Temp, Furnace Pressure, FW Flow**  

---

## 🎯 Optimization Framework  

- **Why Optimization?**  
  Operators often want to achieve a **specific generation band** (e.g., 75 ± 0.5 MW), not just maximize output.  

- **How It Works?**  
  Used **Bayesian Optimization** to minimize the error between predicted and target output:  

  \[
  X_{best} = \arg\min_{X} | f(X) - Y_{target} |
  \]  

- **Outcome**: Suggested realistic combinations of input parameters that bring the output close to target values.  
- Supports **efficiency improvements** and reduces trial-and-error adjustments.  

---

## 📁 Repository Structure  

├── Power Generation Prediction & Optimization.ipynb # Jupyter Notebook with full ML + Optimization pipeline
├── README.md # Project summary and documentation


---

## 📌 Future Work  

- ✅ Deploy as a **Streamlit Dashboard** or Flask API for operator use  
- ✅ Add **real-time SCADA integration** for continuous predictions  
- 🔄 Extend optimization to **multi-objective tasks** (e.g., output + emissions + cost)  
- 🤖 Explore **deep learning (LSTM/NNs)** for time-series forecasting  

---

## 🧰 Technologies Used  

- **Python** (Pandas, Numpy, Scikit-learn, Scikit-optimize)  
- **Visualization**: Matplotlib, Seaborn  
- **Notebook Development**: Jupyter Notebook  

---

👉 This project demonstrates the dual application of ML in **prediction** and **optimization**, making it a step toward **AI-assisted smart power plant operations**.  
