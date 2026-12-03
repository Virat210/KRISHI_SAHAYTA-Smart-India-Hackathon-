# 🌱 KRISHI SAHAYTA – Smart Farming Assistant

A project developed for **Smart India Hackathon (SIH)** to empower farmers with **AI-driven crop yield prediction and advisory support**.

The platform helps farmers make data-driven decisions about crop selection, irrigation, and fertilizer management, ultimately increasing productivity and sustainability.

---

## 🚩 Problem Statement

Farmers often face challenges like:
- Lack of reliable data on crop yield predictions.
- Dependence on traditional practices leading to reduced productivity.
- Difficulty in accessing modern farming insights due to language and accessibility barriers.

---

## 💡 Our Solution

**KRISHI SAHAYTA** provides a one-stop AI-powered web application that:

- 📊 Predicts crop yield using **Machine Learning models** trained on agricultural datasets.
- 🌦️ Considers soil parameters, weather conditions, and crop-related features.
- 💻 Offers a farmer-friendly interface for easy input and instant insights.
- 🌍 Supports multiple languages for inclusivity.
- 🚀 Can be scaled and integrated with government schemes and agricultural databases.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** Python, FastAPI
- **API Communication:** REST API, JSON
- **Machine Learning:** Scikit-learn
- **ML Algorithm:** Random Forest Regressor
- **Data Processing:** Pandas, NumPy
- **Model Persistence:** Joblib (Pickle-based model artifacts)
- **Dataset:** CSV
- **Frontend Deployment:** Vercel
- **Backend Deployment:** Render

---

## 📂 Repository Structure

```text
KRISHI-SAHAYTA/
│
├── app.py                      # FastAPI backend and API routes
├── train_model.py              # ML model training script
├── requirements.txt             # Python dependencies
│
├── data/
│   └── Sample_Data.csv         # Agricultural dataset
│
├── models/
│   └── model_features.pkl      # Saved model feature information
│
├── crop_yield_model.pkl        # Trained ML model artifact
│
├── index.html                  # Frontend entry page
├── CSS files                   # Frontend styling
├── JavaScript files            # Frontend functionality
│
└── README.md                   # Project documentation
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Virat210/KISAN_SAHAYTA.git

cd KISAN_SAHAYTA
```

### 2. Backend Setup (FastAPI and ML Model)

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI backend:

```bash
uvicorn app:app --reload
```

Backend will run on:

`http://127.0.0.1:8000`

FastAPI interactive API documentation:

`http://127.0.0.1:8000/docs`

### 3. Frontend Setup

The frontend is developed using HTML, CSS, and JavaScript.

- Open the project's `index.html` file in your browser.
- Alternatively, use the VS Code Live Server extension to run the frontend locally.

---

## 🎯 Features

- ✅ AI-powered crop yield prediction.
- ✅ Machine Learning-based agricultural insights.
- ✅ Soil and weather parameter-based analysis.
- ✅ Farmer-friendly web interface.
- ✅ Multilingual support for accessibility.
- ✅ REST API integration between frontend and backend.
- ✅ Scalable architecture for future agricultural integrations.

---

## 🤖 Machine Learning Pipeline

The project follows a structured Machine Learning workflow:

1. **Data Collection:** Acquiring agricultural data containing relevant input features and crop yield information.
2. **Data Preprocessing:** Cleaning and preparing the dataset for model training.
3. **Feature Engineering:** Preparing relevant features for the prediction model.
4. **Model Training:** Training the Random Forest Regressor using Scikit-learn.
5. **Model Evaluation:** Evaluating model performance using appropriate regression metrics.
6. **Model Persistence:** Saving the trained model and required feature information using Joblib.
7. **Prediction:** Using the trained model to generate crop yield predictions through the FastAPI backend.

---

## 🚀 Future Scope

- Integration of **IoT-based sensors** for real-time soil data.
- Mobile application development for wider accessibility.
- Direct linkage with government subsidy schemes.
- AI chatbot assistant for farmer queries.
- Integration with additional agricultural and weather databases.

---

## 👥 Team – HackersInc

- Vishnukant Bajpai
- Naman Kumar Bansal
- Saad Khan
- Virat Singh
- Nikita
- Ankit Singh

---

**Built with ❤️ for smarter and more sustainable agriculture.**
