# Task 3 - Model Deployment API

## Objective
Deploy trained model using Flask API.

## Endpoints
GET / → check API  
POST /predict → get prediction  

## How to Run
pip install -r requirements.txt  
python app.py  

## Example Request
{
  "input": [0.1, 0.2, 0.3]
}

## Output
{
  "prediction": 3
}
