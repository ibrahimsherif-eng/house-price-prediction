# House Price Prediction API

[Project overview](../README.md) · [Web client](../frontend/README.md) · [Training notebook](../house_price_prediction_done.ipynb)

This FastAPI service accepts structured property details and returns an estimate in rupees. It loads the fitted scikit-learn pipeline and supported location list during startup. It does not train a model when a request arrives.

## Start the service

Run the following from the repository root in a fresh Python 3.11 virtual environment. Review the provenance of `backend/house_price.pkl` first. Deserializing an untrusted pickle can execute code.

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
```

Keep `house_price.pkl` and `locations.json` beside `app.py`. The loader resolves paths relative to its own module. The [requirements](requirements.txt) pin scikit-learn 1.6.1. A startup failure before the health route becomes available may indicate missing files or incompatible package versions.

## Request lifecycle

| Component | Responsibility |
| --- | --- |
| [model_loader.py](model_loader.py) | Read the fitted pipeline and location vocabulary. |
| [schemas.py](schemas.py) | Validate numeric bounds, field names and categorical values. |
| [app.py](app.py) | Check the location, construct a one-row DataFrame and return the numeric prediction. |
| [tests](tests) | Exercise health, valid predictions and rejected inputs. |

Check `GET /health` at `http://127.0.0.1:8000/health`. A healthy process returns `{"status":"ok"}`. Open `/docs` on the same server for the interactive schema.

## Try a request

The example below uses the values from the request schema. Run it in a second terminal with the server running.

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

### Input constraints

All eleven fields are required. Use the exact casing shown above.

| Fields | Accepted values |
| --- | --- |
| `location` | An exact entry from [locations.json](locations.json) |
| `area_sqft` | Positive number in square feet |
| `Transaction`, `Furnishing`, `facing`, `Ownership` | One of the corresponding enum strings in [schemas.py](schemas.py) |
| `Bathroom`, `Balcony` | Integers from 0 to 11 |
| `car_parking_count` | Integer from 0 to 10 |
| `current_floor`, `total_floors` | Nonnegative integers |

### Troubleshooting

| HTTP status | Check |
| --- | --- |
| 400 | The location is absent from the vocabulary. Compare spelling and case. |
| 422 | Read the validation details for a missing field, out-of-range number or unsupported category. |
| 500 | Inspect the server locally for a model inference failure. |

From `backend/` run `python -m pytest` before changing the contract. Keep the frontend options in sync with the schema and the fitted model. The API is configured for local development with permissive CORS. Restrict origins and review exception messages before hosting it.
