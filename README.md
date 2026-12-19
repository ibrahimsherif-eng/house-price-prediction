![House Price Prediction project cover](docs/assets/cover.svg)

# House Price Prediction

![scikit-learn, FastAPI, React and TypeScript](docs/assets/stack.svg)

Estimate a property's price from its location, floor area, furnishing, parking and other listing details. The project connects a training notebook to an interactive form through an API that validates the model inputs.

[How an estimate is made](#how-an-estimate-is-made) · [Run locally](#run-locally) · [Verify the integration](#verify-the-integration) · [From raw listings to model inputs](#from-raw-listings-to-model-inputs) · [Model comparison](#model-comparison) · [Request contract](#request-contract) · [Training and scope](#training-and-scope)

![Property form](screenshots/filled-form.png)

*The client groups location, listing details and measurements before submitting the eleven model inputs.*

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

## From raw listings to model inputs

The [training notebook](house_price_prediction_done.ipynb) handles inconsistent listings before fitting the estimators. This distinction matters for clients because the API accepts clean fields and cannot interpret arbitrary listing text.

| Raw data problem | Notebook operation | API expectation |
| --- | --- | --- |
| Amounts use Lac or Cr suffixes | Convert to numeric rupees and remove rows missing the target | The target never appears in a request. |
| Area appears in two columns | Extract a number, prefer carpet area and fall back to super area | Positive `area_sqft` |
| Floor and parking fields contain text | Extract floor counts and parking count | Separate numeric fields |
| Categorical values vary | Fill missing categories and encode them | Use the schema’s enum spelling and a known location. |

After cleaning, the saved split has 16,000 training rows and 4,000 test rows with 11 predictors. The random split uses seed 42. A `ColumnTransformer` applies median imputation and standardization to numeric fields, and most-frequent imputation and one-hot encoding to categorical fields. The encoder ignores unknown values, while the API explicitly rejects unknown locations.

## Model comparison

![Test R squared for linear regression 0.6154, gradient boosting 0.8291 and random forest 0.8958](docs/assets/regression.svg)

*Saved notebook outputs on the same holdout. R² measures explained variation. The currency errors below show the scale of residuals.*

| Regressor | MAE in ₹ | RMSE in ₹ | R² |
| --- | ---: | ---: | ---: |
| Linear regression | 4,469,653 | 6,862,553 | 0.615426 |
| Gradient boosting, 100 stages, depth 3 | 2,732,632 | 4,575,338 | 0.829056 |
| Random forest, 100 trees, depth 12 | 1,457,309 | 3,571,682 | 0.895827 |

The notebook selected the forest by test R². Its separate five-fold check over the full feature matrix reports mean R² **0.9035** with standard deviation **0.0115**. Since the holdout informed model selection, reserve new listings for a final independent estimate. These saved figures have not been recomputed against the deployed pickle.

## Request contract

The following request uses the example in [schemas.py](backend/schemas.py). Keep the original casing of the field names.

```python
import httpx

listing = {
    "location": "pune", "area_sqft": 1200,
    "Transaction": "New Property", "Furnishing": "Semi-Furnished",
    "facing": "East", "Ownership": "Freehold",
    "Bathroom": 2, "Balcony": 2, "car_parking_count": 1,
    "current_floor": 3, "total_floors": 10,
}
response = httpx.post("http://127.0.0.1:8000/predict", json=listing)
response.raise_for_status()
print(response.json()["predicted_price"])
```

| Form before entry | Estimate returned |
| --- | --- |
| ![Empty property inputs grouped by listing details and measurements](screenshots/home.png) | ![Result panel showing the estimated price in rupees and lakhs](screenshots/prediction.png) |
| The client checks API health separately. | This archived UI capture uses its own form values, independent of the example above. |

If a request fails, distinguish an unsupported city (400) from a missing or invalid field (422). Check [the client service](frontend/src/services/api.ts) for URL configuration and error translation. [Backend tests](backend/tests) cover successful requests, missing fields, negative area, enum validation and unknown locations.

## Training and scope

The [training notebook](house_price_prediction_done.ipynb) explores the [House Price dataset by Juhi Bhojani](https://www.kaggle.com/datasets/juhibhojani/house-price). Treat estimates as experimental. The location vocabulary limits coverage, and the API returns a point estimate without an uncertainty interval.

A next step is to version the fitted pipeline and its location list together and verify them against a held-out evaluation set on each release.

Ibrahim Sherif · [Backend](backend/README.md) · [Frontend](frontend/README.md) · [License](LICENSE)
