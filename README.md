# AeroGrid Analytics

A full-stack flight-tracking dashboard for Indian airspace and the surrounding region. AeroGrid plots live ADS-B telemetry on an interactive 3D globe, enriches selected flights with route and schedule data, and estimates time to arrival with a neural network.

**Stack** · React · TypeScript · Vite · Three.js · Express · FastAPI · PyTorch · NumPy

## Project results

| Metric | Result |
| --- | --- |
| Historical telemetry | 29,888 ADS-B observations from 1,557 aircraft |
| Labeled dataset | 6,157 pre-arrival observations with time-to-arrival targets |
| Validation mean absolute error (MAE) | 9.13 min, 55.3% lower than the mean-target baseline of 20.41 min |
| Validation predictions within 5 minutes | 52.2% |
| Validation R² | 0.673 |

The evaluation uses 1,232 observations from a seeded 80/20 row-level split. The baseline predicts the mean remaining time from the training partition. Observations from the same flight can appear in both partitions, which limits what these results say about performance on unseen flights.

## Dashboard preview

![Light-mode flight tracking dashboard showing Indian airspace and an IndiGo flight from Bagdogra to Hyderabad](assets/dashboard-light.png)

*Light mode showing a snapshot of 308 tracked aircraft, with 163 targets in view after altitude filtering.*

![Dark-mode flight tracking dashboard showing an Oman Air flight from Muscat to Singapore and its route arc](assets/dashboard-dark.png)

*Dark mode showing a selected flight's route, predicted time remaining, and schedule difference.*

## What you can do

- **Explore live traffic.** Rotate and zoom the globe, search by callsign or ICAO24 address, and filter aircraft by altitude or status.
- **Inspect a flight.** Select a marker or a feed entry to see its position, altitude, ground speed, heading, and squawk. When AirLabs returns a match, the inspector also shows the airline, departure and arrival airports, and schedule. Airport coordinates enable the route arc.
- **Estimate time to arrival.** The flight inspector requests a model prediction from the latest telemetry. When a scheduled arrival is available, it can show how early or late the flight is expected to arrive.

## Architecture

| Component | Implementation | Responsibility |
| --- | --- | --- |
| Dashboard | React, TypeScript, Vite, Tailwind CSS, react-globe.gl, Three.js | Renders the globe, surveillance feed, filters, and flight inspector. |
| API gateway | Express and TypeScript in [`backend/`](backend/) | Fetches regional state vectors from OpenSky, looks up route data by callsign through AirLabs, and forwards ETA requests to the ML service. Caches telemetry for 120 seconds by default and matched routes for 30 minutes. Falls back to cached telemetry when OpenSky omits state vectors or a request fails and cached data is available. |
| ETA service | FastAPI and NumPy in [`python-ml-service/`](python-ml-service/) | Loads exported model weights and feature scaling parameters once per process and returns predicted time remaining in seconds and minutes. |

### ETA data pipeline

1. **Segment aircraft tracks.** Sort observations by ICAO24 address and timestamp. Start a new track segment when the gap between observations exceeds 30 minutes.
2. **Build features and labels.** Compute vectorized Haversine distances to four configured airport hubs and retain the nearest distance. Label each preceding observation by the time until the segment first appears below 1,000 m with a non-positive vertical rate, which serves as a proxy for arrival.
3. **Train the regression model.** Fit a PyTorch multilayer perceptron using ground speed, altitude, heading, vertical rate, and distance to the nearest hub as inputs. During live prediction, the dashboard uses distance to the destination airport when coordinates are available and falls back to the nearest hub.
4. **Export and serve predictions.** Export the weights and scaler to `eta_model.npz` and `scaler.json`. FastAPI loads both once per process and serves predictions on CPU with NumPy.

A local timing check measured **0.010 ms per prediction** for the NumPy calculation, using the median of seven runs with 10,000 predictions each. This timing covers standardization and the forward pass. HTTP and upstream requests are outside the measurement.

[Preprocessing](python-ml-service/preprocess.py) · [Training](python-ml-service/train.py) · [Export](python-ml-service/export_model.py)

## Run locally

Use Node.js 22 or newer with npm and Python 3.12. Open three terminals and start each set of commands from the repository root. The commands below use Windows PowerShell.

### 1. Start the ETA service

```powershell
cd python-ml-service
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m uvicorn main:app --port 8000
```

The repository includes the exported model and scaler. On macOS or Linux, use `./venv/bin/python` for the virtual environment commands.

### 2. Configure and start the API gateway

```powershell
cd backend
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
npm.cmd ci
```

| Variable in `backend/.env` | Purpose |
| --- | --- |
| `OPENSKY_CLIENT_ID`, `OPENSKY_CLIENT_SECRET` | Set both for authenticated telemetry requests. Leave both blank to try anonymous access. |
| `AIRLABS_API_KEY` | Enables route, airline, and schedule lookups. The inspector can show `N/A → N/A` and `Unknown` when route data is unavailable. |
| `ML_SERVICE_URL` | Points to the ETA service. The local example uses `http://localhost:8000`. |

Start the gateway after saving the environment file.

```powershell
npm.cmd run dev
```

### 3. Start the dashboard

```powershell
npm.cmd ci
npm.cmd run dev
```

Open `http://localhost:5173` or the URL printed by Vite. The development server proxies `/api` requests to Express on port `5000`. On macOS or Linux, use `npm` in place of `npm.cmd`.

## API reference

| Endpoint | Purpose |
| --- | --- |
| `GET /api/telemetry` | Returns regional aircraft telemetry from OpenSky. |
| `GET /api/route/:callsign` | Returns available route, airline, airport coordinates, and arrival metadata from AirLabs. |
| `POST /api/predict-eta` | Forwards the flight's telemetry features to the model and returns estimated time remaining. |
| `GET /api/health` | Reports gateway status, telemetry cache age, and whether the ETA service is reachable and has loaded its model. |

For environment-file safeguards, see the [security documentation](SECURITY.md).

## License

Proprietary software. All rights reserved.
