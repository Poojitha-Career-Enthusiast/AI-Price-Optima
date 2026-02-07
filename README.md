# AI Price Optimization System

An end-to-end AI-based dynamic pricing system using Machine Learning, FastAPI, and React.

## Tech Stack
- Python, FastAPI
- LightGBM
- React.js

## Project Structure
- main.py : FastAPI backend
- frontend/ : React frontend
- *.ipynb : Data analysis & model training notebooks
- *.csv : datasets used
- lgbm_model.pkl : trained model

## How to Run

### Backend
```bash
python -m venv myenv
myenv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload

### Frontend
cd frontend
npm install
npm start
