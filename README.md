# Crop Recommendation AI

A web platform for farmers that recommends which crop to grow based on soil nutrients and weather. It also has a crop library, live market (mandi) prices and a community Q&A board.

## Features

- **Crop recommendation:** Enter the soil's nitrogen, phosphorus and potassium levels along with temperature, humidity and rainfall, and a machine learning model suggests the best of 22 crops.
- **Crop library:** Search crops by name and see each crop's scientific name, growing season, water needs and soil type.
- **Mandi prices:** Look up current market prices for a crop. Prices come live from the Government of India's open data portal ([data.gov.in](https://data.gov.in)).
- **Community:** Farmers can post questions and answer each other's questions.

## Architecture

The app has three parts that run at the same time:

```
React frontend (port 5173)
        │
        ▼
Express backend (port 5000) ──► PostgreSQL (community Q&A)
        │                  └──► data.gov.in API (mandi prices)
        ▼
Flask ML API (port 5001) ──► saved_model/crop_model.pkl
```

| Part | Folder | Built with |
|------|--------|------------|
| Frontend | `frontend/` | React 19, React Router, Vite, Axios |
| Backend | `backend/` | Node.js, Express 5, `pg`, Axios |
| ML API | `model/` | Python, Flask, scikit-learn |
| Database | — | PostgreSQL |

The frontend only talks to the Express backend. The backend sends prediction requests on to the Flask ML API.

## The model

`model/train_model.py` trains five classifiers on `dataset/Crop_recommendation.csv` (2,200 rows, 22 crops) and saves whichever scores highest on the test set:

- Random Forest
- Decision Tree
- K-Nearest Neighbours
- Support Vector Machine
- Gradient Boosting

The data is split 80/20 into training and test sets. If the best model is tree-based, the script also prints and plots how much each input contributed to its predictions.

The model uses six inputs. The dataset also has a pH column, which is deliberately left out.

| Input | Range in the training data |
|-------|----------------------------|
| Nitrogen (N) | 0–140 |
| Phosphorus (P) | 5–145 |
| Potassium (K) | 5–205 |
| Temperature (°C) | 8.8–43.7 |
| Humidity (%) | 14.3–100 |
| Rainfall (mm) | 20.2–298.6 |

Values outside these ranges still get a prediction, but it is less reliable.

The model can recommend these crops: apple, banana, blackgram, chickpea, coconut, coffee, cotton, grapes, jute, kidney beans, lentil, maize, mango, moth beans, mung bean, muskmelon, orange, papaya, pigeon peas, pomegranate, rice and watermelon.

## Requirements

- Node.js 20 or later, with npm
- Python 3.9 or later
- PostgreSQL 13 or later
- An API key from [data.gov.in](https://data.gov.in) (only needed for the mandi prices page)

## Setup

Run every command from the repository's root folder unless it says otherwise.

### 1. Set up the database

Create a database called `farm_ai`:

```bash
psql -U postgres -c "CREATE DATABASE farm_ai;"
```

The backend connects as the `postgres` user on `localhost:5432`. The password is written into the code, so change it to your own in these files:

- `backend/server.js`
- `backend/routes/communityRoutes.js`
- `backend/routes/createCommunityTables.js`

Then create the tables for the community board:

```bash
cd backend
npm install
node routes/createCommunityTables.js
cd ..
```

### 2. Start the ML API

```bash
pip install flask flask-cors joblib numpy pandas scikit-learn matplotlib
python model/ml_api.py
```

The API runs at `http://127.0.0.1:5001`. It loads the trained model from `saved_model/crop_model.pkl`, so start it from the root folder.

### 3. Start the backend

In a new terminal:

```bash
cd backend
npm start
```

The backend runs at `http://localhost:5000`.

To use the mandi prices page, put your data.gov.in API key in `API_KEY` in `backend/routes/mandiRoutes.js`.

### 4. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Retraining the model

A trained model is already included. To train a new one:

```bash
python model/train_model.py
```

This prints each model's training and test accuracy, saves the best one to `saved_model/crop_model.pkl` and opens a feature importance chart. Restart the ML API afterwards so it loads the new model.

## API

All backend routes start with `http://localhost:5000/api`.

| Method | Route | What it does |
|--------|-------|--------------|
| `POST` | `/predict` | Recommends a crop. Send `nitrogen`, `phosphorus`, `potassium`, `temperature`, `humidity` and `rainfall`. Returns `{ "crop": "rice" }`. |
| `GET` | `/plants?search=` | Lists crops in the library, optionally filtered by name |
| `GET` | `/mandi?crop=` | Gets up to 20 market prices for a crop from data.gov.in |
| `GET` | `/questions` | Lists community questions with their answer counts, newest first |
| `POST` | `/questions` | Posts a question. Send `name` and `question`. |
| `GET` | `/questions/:id` | Gets a question and its answers |
| `POST` | `/answers` | Posts an answer. Send `question_id`, `name` and `answer`. |

Example prediction request:

```bash
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"nitrogen": 90, "phosphorus": 42, "potassium": 43, "temperature": 20.9, "humidity": 82, "rainfall": 202.9}'
```

## Project layout

```
crop-recommendation-ai/
├── dataset/
│   └── Crop_recommendation.csv   # training data
├── model/
│   ├── train_model.py            # trains and saves the best model
│   └── ml_api.py                 # Flask prediction API
├── saved_model/
│   └── crop_model.pkl            # trained model used by the API
├── backend/
│   ├── server.js                 # Express app
│   ├── routes/                   # predict, plants, mandi and community routes
│   ├── data/                     # crop library and sample price data
│   └── importData.js             # (not used, see below)
└── frontend/
    └── src/
        ├── pages/                # home, recommendation, library, mandi, community
        └── components/           # navbar and footer
```

## Known limitations

- Database credentials and the data.gov.in API key are written directly in the code. Moving them into environment variables (for example, with a `.env` file) would keep them out of the repository.
- The frontend calls `http://localhost:5000` directly, so it only works when the backend runs on the same computer.
- The crop library and the recommendation model cover different crop lists, so some recommended crops may not have a library entry.
- `backend/importData.js` doesn't work as written: the tables it fills are never created, and its field names don't match the JSON files. The app doesn't need it.
