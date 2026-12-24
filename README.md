# 🏙️ NYC Airbnb Room Type Predictor

An end-to-end Machine Learning application that predicts the room type of an Airbnb listing in New York City using property characteristics, pricing, geographical location, and booking activity.

🌐 **Live Demo:** [House Price Predictor](https://house-price-predictor-sia.netlify.app/)

---

## 📌 Project Overview

This project uses supervised machine learning to classify Airbnb listings into three room categories:

- Entire home/apt
- Private room
- Shared room

The application takes listing attributes as input and returns a predicted room type along with class probabilities.

The project covers the complete ML lifecycle, from exploratory data analysis and preprocessing to model selection, hyperparameter tuning, evaluation, API development, and deployment.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Preprocessing | ColumnTransformer, Pipeline |
| Model Serialization | Joblib |
| Backend | FastAPI, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render, Netlify |

## 📊 Dataset

**New York City Airbnb Open Data (2019)**

- Source: [Kaggle – NYC Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)
- Total records: 48,895
- Total original features: 16
- Target variable: `room_type`

The dataset contains information about Airbnb listings, including geographical coordinates, neighbourhood, pricing, minimum nights, reviews, and availability.

## ⚙️ Machine Learning Workflow

### 1. Exploratory Data Analysis (EDA)
- Analyzed missing values and data distributions.
- Performed univariate and bivariate analysis.
- Examined correlations between numerical features.
- Investigated outliers and geographical distributions.
- Identified class imbalance in the target variable.

### 2. Data Cleaning & Feature Engineering
- Removed irrelevant identifiers and free-text columns.
- Handled missing values in `reviews_per_month`.
- Applied percentile-based clipping to extreme price and minimum-night values.
- Separated independent features and the target variable.

### 3. Preprocessing Pipeline

Implemented a reusable preprocessing pipeline using `ColumnTransformer`.

**Numerical features:**
- Median imputation
- Standard scaling

**Categorical features:**
- Most-frequent imputation
- One-hot encoding with unknown-category handling

### 4. Model Comparison

Evaluated multiple classification algorithms using stratified 3-fold cross-validation.

| Algorithm | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 65.9% | 0.522 |
| Decision Tree | 78.2% | 0.647 |
| Random Forest | 85.1% | 0.715 |
| Gradient Boosting | 85.0% | 0.705 |

Random Forest emerged as the strongest candidate based on the cross-validation results.

### 5. Hyperparameter Tuning

Used hyperparameter search to optimize the Random Forest classifier.

Best parameters:

- `n_estimators`: 200
- `min_samples_split`: 10
- `max_depth`: None

Best cross-validation Macro F1: **0.730**

### 6. Final Model Evaluation

Evaluated the tuned model on a held-out test set.

| Metric | Score |
|---|---:|
| Accuracy | 85.59% |
| Macro F1 Score | 0.741 |

Macro F1 was used alongside accuracy to account for the imbalance between room categories.

### 7. Model Serialization

Saved the complete preprocessing and classification pipeline as a single artifact:

`Model_Pipeline.pkl`

This allows new listing data to pass through the same preprocessing transformations before prediction.

## 🏗️ Application Architecture

```text
          User Input
              |
              v
      HTML / CSS / JS
              |
              v
        FastAPI Backend
              |
              v
       Pydantic Validation
              |
              v
      Model_Pipeline.pkl
              |
              v
      Room Type Prediction
              |
              v
       Prediction + Probability
```

## 🚀 Deployment

The application is deployed using separate frontend and backend services.

- **Frontend:** Netlify
- **Backend:** Render
- **API Framework:** FastAPI

🌐 [Open Live Application](https://house-price-predictor-sia.netlify.app/)

## 📂 Project Structure

```text
NYC-Airbnb-Room-Type-Predictor/
│
├── index.html
├── style.css
├── script.js
├── main.py
├── Model_Pipeline.pkl
├── requirements.txt
│
└── nyc_airbnb_room_type_classification.ipynb
```

## 💻 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Sayani-sia1609/House_price_predictor.git
cd House_price_predictor
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the FastAPI backend

```bash
uvicorn main:app --reload
```

### 5. Access the application

- API: `http://127.0.0.1:8000`
- Interactive API documentation: `http://127.0.0.1:8000/docs`

Open `index.html` using a local development server to access the frontend. Ensure its API URL points to the local backend.

## 🔮 Future Improvements

- Improve classification performance for minority classes.
- Add more detailed model explainability using feature importance or SHAP.
- Introduce interactive geographical visualizations.
- Add automated model monitoring and retraining.
- Improve input validation and prediction insights.

---

## 👩‍💻 Author

**Sayani Das**

B.Tech Computer Science Engineering | AI & ML

- GitHub: [@Sayani-sia1609](https://github.com/Sayani-sia1609)
- LinkedIn: [Sayani Das](https://www.linkedin.com/in/sayani-das-16sept2004/)

---

⭐ If you find this project interesting, consider giving the repository a star!
