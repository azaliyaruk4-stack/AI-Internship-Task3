# AI Internship Task 3 - Model Deployment using Flask API

## Objective
Deploy trained ML model using Flask API and expose prediction endpoint.

---

## API Endpoints

### GET /
Check if API is running

### POST /predict
Input:
{
  "input": [values]
}

Output:
{
  "prediction": 3
}

---

## Reproducibility (IMPORTANT)

### Install Dependencies
pip install flask==3.0.0 torch==2.0.1

### Python Version
Python 3.9+

---

## How to Run Locally

python app.py

---

## Docker (Optional)

docker build -t ai-api .
docker run -p 5000:5000 ai-api

---

## Files Included
- app.py
- model.pth
- requirements.txt
- Dockerfile
