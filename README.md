# House Price Prediction

![Python](https://img.shields.io/badge/Python-scikit--learn-306998) ![API](https://img.shields.io/badge/API-FastAPI-00796B) ![UI](https://img.shields.io/badge/UI-React%20%2B%20TypeScript-2563EB)

Estimate a property's price from its location, floor area, furnishing, parking and other listing details. The project connects a training notebook to an interactive form through an API that validates the model inputs.

![Property form](screenshots/filled-form.png)

## How an estimate is made

```mermaid
flowchart LR
  A[React form] --> B[POST /predict]
  B --> C[Pydantic validation]
  C --> D{Known location?}
  D -->|Yes| E[Single-row pandas DataFrame]
  D -->|No| F[HTTP 400]
  E --> G[scikit-learn pipeline]
  G --> H[predicted_price]
```

[backend/app.py](backend/app.py) constructs the input columns. [model_loader.py](backend/model_loader.py) reads the pickle and location list **inside backend** at startup. Updating only the root copies will leave the served model unchanged.

## Run locally

Use Python 3.11 in a fresh virtual environment and a recent Node.js LTS release with npm. Only start the backend with a trusted model file. Loading a pickle can execute code.

From the repository root, start the API in one terminal.

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
```

Start the web client in another terminal from the repository root.

```bash
cd frontend
npm ci
npm run dev
```

Open the URL printed by Vite. The client defaults to `http://127.0.0.1:8000`. Set `VITE_API_BASE_URL` in `frontend/.env.local` to change it.

## Verify the integration

- Visit [GET /health](http://127.0.0.1:8000/health) and inspect [the interactive schema](http://127.0.0.1:8000/docs).
- Choose a supported location, fill in the form and submit it. See the [result view](screenshots/prediction.png).
- From `backend` run `python -m pytest` to exercise the API tests.

## Training and scope

The [training notebook](house_price_prediction_done.ipynb) explores the [House Price dataset by Juhi Bhojani](https://www.kaggle.com/datasets/juhibhojani/house-price). Treat estimates as experimental. The location vocabulary limits coverage, and the API returns a point estimate without an uncertainty interval.

A next step is to version the fitted pipeline and its location list together and verify them against a held-out evaluation set on each release.

Ibrahim Sherif · [Backend](backend/README.md) · [Frontend](frontend/README.md) · [License](LICENSE)
