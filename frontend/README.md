# House Price Prediction web client

[Project overview](../README.md) · [FastAPI setup](../backend/README.md) · [Request schema](../backend/schemas.py)

This React 19 and TypeScript client was built for an ITI machine learning graduation project. It collects eleven property details, submits them to the local prediction service and displays the returned estimate in rupees.

![Property entry form with location, listing details and numeric measurements](../screenshots/filled-form.png)

*The form separates categorical choices from measurements. Location values must match the backend vocabulary.*

## Run locally

Start the backend first. From the repository root, use a current Node.js LTS installation with npm.

```bash
cd frontend
npm ci
npm run dev
```

Open the address printed by Vite. The API base URL defaults to `http://127.0.0.1:8000`. For another local endpoint, set `VITE_API_BASE_URL` in `frontend/.env.local` and restart Vite. Keep secrets out of client configuration.

## Follow a submission

1. [useBackendHealth](src/hooks/useBackendHealth.ts) requests `GET /health` when the component mounts. The header reflects that check. Reload after restarting an offline API.
2. The form draws options from [formOptions.ts](src/constants/formOptions.ts). If a supported city is missing, compare the client list with [locations.json](../backend/locations.json).
3. [usePrediction](src/hooks/usePrediction.ts) clears the previous error, sets the loading state and submits a typed request through [the Axios client](src/services/api.ts).
4. A successful response supplies `predicted_price`. On failure the hook clears the previous result and exposes a normalized error. The client timeout is 15 seconds.

## Verify a change

From `frontend/` run the following checks.

```bash
npm run lint
npm run build
npm run preview
```

The build runs TypeScript before Vite bundles the app. Preview serves the compiled client and still needs the API. Check a valid listing, a rejected input and an unavailable backend. If a request fails, compare the submitted keys against [the backend contract](../backend/README.md#input-constraints), including upper- and lowercase field names.
