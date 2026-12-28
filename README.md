# Algorise

Algorise is a stock forecasting web app with a React frontend and a FastAPI backend. The backend retrieves stock data from Twelve Data when configured, can generate simulated data otherwise, and uses a PyTorch LSTM model to produce forecasts. User accounts and authentication are backed by MongoDB.

> Forecasts are experimental and for informational purposes only. They are not financial advice.

## Project structure

- `frontend/` — React application
- `backend/` — FastAPI API, stock-data fetching, and forecasting model

## Requirements

- Node.js and npm
- Python 3.9 or later
- MongoDB, for sign-up, login, and authenticated API requests
- A Twelve Data API key is optional; without one, forecasts use simulated stock data

## Configure environment

Create local environment files from the examples:

```powershell
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env
```

On macOS or Linux, use `cp backend/.env.example backend/.env` and `cp frontend/.env.example frontend/.env`.

Edit `backend/.env`:

| Variable | Required | Description |
| --- | --- | --- |
| `MONGODB_URI` | For authentication | MongoDB connection string. The example uses a local MongoDB database named `algorise`. |
| `JWT_SECRET_KEY` | Recommended | Replace the example value with a long, random secret used to sign access tokens. |
| `TWELVE_DATA_API_KEY` | No | Twelve Data API key for live symbol search and stock data. Leave empty to use simulated stock data. |

`frontend/.env` contains `REACT_APP_API_URL`, the base URL for the backend API. For local development, it is set to `http://localhost:8000`. It may be left empty to use the development proxy configured in `frontend/package.json`.

Never commit `.env` files or real API keys. The `.env.example` files contain placeholders only.

## Run locally

Start the backend from the `backend/` directory:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

On macOS or Linux, activate the virtual environment with `source .venv/bin/activate`.

In a second terminal, start the frontend:

```powershell
cd frontend
npm install
npm start
```

The React development server opens at `http://localhost:3000`. The FastAPI server is at `http://localhost:8000`; its interactive API documentation is at `http://localhost:8000/docs`.

MongoDB must be reachable at the URI configured in `backend/.env` for sign-up, login, and authenticated requests to work.

## API overview

- `POST /api/auth/signup` — create an account
- `POST /api/auth/login` — log in
- `GET /api/auth/me` — retrieve the authenticated user
- `GET /api/search?q=<company>` — search for a company
- `POST /api/predict` — generate a stock forecast

The search and prediction endpoints require a bearer token. Prediction requests accept a company name and one of these tenures: `1h`, `1d`, `2d`, `1w`, or `1m`.
