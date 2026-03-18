# 🌐 Day 21 - The Backend Engineer: Wajiha's AI REST API

Welcome to **Wajiha's AI Engine API**! This project demonstrates how to build a **local REST API** using **FastAPI**, allowing any software (mobile app, web app, or other services) to interact with your AI model.

---

## 🚀 Features

- **FastAPI-based REST API** – industry-standard, modern Python backend framework  
- **Rule-based AI Prediction** – simple AI logic to predict customer behavior  
- **Interactive Swagger UI** – automatic API documentation for testing  
- **Live Local Server** – test endpoints on your machine before deployment  
- **JSON Response Format** – standard data format for APIs  

---

## 🛠 Installation & Setup

1. **Clone the repository** (or navigate to project folder):

```bash
cd C:\Users\ASC\Documents\Day21_API

Create Virtual Environment (recommended):

python -m venv venv

Activate Virtual Environment:

PowerShell:

.\venv\Scripts\Activate.ps1

⚠️ If blocked, use:

venv\Scripts\activate.bat

Install Dependencies:

pip install fastapi uvicorn
🧩 Project Structure
Day21_FastAPI_Backend/
│
├── api.py            # Main FastAPI application
├── requirements.txt  # Dependencies
└── README.md         # Project documentation
⚡ Running the Server
python -m uvicorn api:app --reload

Server will run at: http://127.0.0.1:8000

Automatic reload enabled for code changes (--reload)

🌟 Testing the API
1️⃣ Home Route
http://127.0.0.1:8000/

Response:

{
  "message": "Welcome to the Wajiha AI Server! System is 100% Online."
}
2️⃣ Prediction Endpoint
http://127.0.0.1:8000/predict?age=30&minutes_on_site=15

Response:

{
  "customer_age": 30,
  "time_spent": 15,
  "ai_prediction": "Customer WILL BUY ✅"
}
3️⃣ Swagger UI (Interactive API Docs)
http://127.0.0.1:8000/docs

Test endpoints with buttons

Enter parameters (age, minutes_on_site)

View live JSON response

💡 Pro Tips

--reload flag → automatic server refresh on code changes

JSON format → standard for integrating with mobile apps or web apps

Swagger UI → professional way to show your API to clients
