# 🏠 Real Estate AI – Tamil Nadu

An AI-powered house price prediction web app for Tamil Nadu, built with **Streamlit**. It predicts property prices with an Optuna-tuned **CatBoost + XGBoost ensemble**, and adds **Climate Risk** scoring, a **Liveness Score**, **SHAP-based explanations**, and a **bias / fairness audit** across cities.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Price Prediction** | Weighted ensemble of CatBoost (hyperparameters tuned with Optuna) and XGBoost, trained on 30 engineered features |
| 🌧️ **Climate Risk Score** | Flood, cyclone and heat risk estimated from latitude/longitude, rated LOW / MEDIUM / HIGH |
| 📍 **Liveness Score** | Index (grade A–D) based on population, occupancy, rooms and price premium |
| 🔍 **SHAP Explainability** | Shows which features push the predicted price up or down |
| ⚖️ **Bias Detection** | City-wise prediction error audit, accuracy bands (within 5% / 10% / 20%) |
| 🔬 **Optuna Dashboard** | Best hyperparameters and optimization history plot |
| 🔐 **User Authentication** | Register / Login with SHA-256 hashed passwords stored in `users.json` |

---

## 🗂️ Project Structure

```
.
├── app.py          # Main Streamlit application
├── dataset.csv     # Training dataset (required)
├── users.json      # Auto-created on first registration
├── home.jpg/png    # Optional hero image for the home page
└── README.md
```

---

## 📊 Dataset

`dataset.csv` must be in the same folder as `app.py` and contain these columns:

`city`, `area_name`, `property_type`, `house_age`, `area_sqft`, `bedrooms`, `avg_rooms`, `bathrooms`, `population`, `avg_occupancy`, `latitude`, `longitude`, `price`, `price_per_sqft`, `distance_to_city_center`

- `house_age` values: `0-1`, `1-5`, `5-10`, `10+`
- Rows with missing values are dropped during loading.

---

## ⚙️ Installation

**1. Clone / download the project**

```bash
git clone <your-repo-url>
cd <project-folder>
```

**2. (Recommended) Create a virtual environment**

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install streamlit pandas numpy matplotlib scikit-learn catboost xgboost optuna shap
```

---

## ▶️ Run the App

```bash
streamlit run app.py
```

Then open the URL shown in the terminal (usually `http://localhost:8501`).

> ⏳ On the first prediction/bias page visit, the models are trained and Optuna tuning runs (~30–50 seconds). The result is cached, so later loads are instant.

---

## 🔑 Login

Accounts are stored in `users.json`, which is created automatically when the first user registers.

1. Open **Login / Register** from the sidebar.
2. Go to the **Register** tab and create an account (username ≥ 3 chars, password ≥ 6 chars, valid email).
3. Log in with your credentials.

> The login page shows a demo hint (`demo` / `demo123`), but this account is **not created automatically**. Register it yourself once, or add it to `users.json`.

---

## 🧠 How It Works

### 1. Feature Engineering
Besides the raw columns, the model uses derived features such as `room_density`, `pop_density`, `bed_bath_ratio`, `dist_score`, `luxury_score`, `space_per_person`, log-transformed area and population, `price_zone` (distance quartiles), and median-price encodings per city, area and city-type combination.

### 2. Model Training
- **Optuna** tunes CatBoost (10 trials, 2-fold CV, R² objective) on a 70% sample of the data for speed.
- The final **CatBoost** model is trained on the full training split with the best parameters.
- **XGBoost** is trained alongside it (400 estimators, early stopping).
- Ensemble weights are proportional to each model's R² on the test set.

### 3. Climate Risk
A weighted score (flood 40%, cyclone 35%, heat 25%) computed from coordinates:
- **LOW** < 45, **MEDIUM** 45–70, **HIGH** ≥ 70

### 4. Liveness Score
A weighted score (population 35%, occupancy 20%, rooms 15%, price per sqft 30%) mapped to grades:
- **A** ≥ 70, **B** ≥ 50, **C** ≥ 30, **D** < 30

### 5. Explainability & Fairness
- SHAP (`TreeExplainer` on CatBoost) explains each individual prediction.
- The bias page reports mean prediction error per city; cities beyond ±10% are flagged as over- or under-estimated.

---

## 📱 App Pages

1. **Home** – Overview and features
2. **Login / Register** – Authentication
3. **Predict Price** – Enter property details and get a valuation
4. **Results** – Predicted price, climate risk, liveness, SHAP explanation
5. **Bias Detection** – Model metrics, Optuna results, city-wise fairness audit

---

## 🛠️ Tech Stack

- **Frontend / App:** Streamlit
- **ML:** CatBoost, XGBoost, scikit-learn
- **Tuning:** Optuna
- **Explainability:** SHAP
- **Data / Plots:** Pandas, NumPy, Matplotlib

---

## ⚠️ Notes & Limitations

- Predictions are estimates and should not replace a professional property valuation.
- Climate risk and liveness scores are heuristic formulas, not official risk assessments.
- Authentication uses unsalted SHA-256 hashing and a local JSON file, which is fine for demos but not recommended for production.

---

## 📄 License

Add your preferred license here (e.g. MIT).
