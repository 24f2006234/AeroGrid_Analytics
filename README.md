# AeroGrid Analytics

A full-stack flight-tracking dashboard for Indian airspace and the surrounding region. AeroGrid plots live ADS-B telemetry on an interactive 3D globe, enriches selected flights with route and schedule data, and estimates time to arrival with a neural network.

**Stack** · React · TypeScript · Vite · Three.js · Express · FastAPI · PyTorch · NumPy

## Dashboard preview

![Light-mode flight tracking dashboard showing Indian airspace and an IndiGo flight from Bagdogra to Hyderabad](assets/dashboard-light.png)

*Light mode showing the surveillance feed, altitude filters, and details for the selected flight.*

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
| API gateway | Express and TypeScript in [`backend/`](backend/) | Fetches regional state vectors from OpenSky, looks up route data by callsign through AirLabs, and forwards ETA requests to the ML service. Caches telemetry and matched routes to limit upstream calls. |
| ETA service | FastAPI and NumPy in [`python-ml-service/`](python-ml-service/) | Loads exported model weights and feature scaling parameters once per process and returns predicted time remaining in seconds and minutes. |

### How the ETA model works

The preprocessing script groups historical ADS-B observations into flights and labels them by the time until the first observed point below 1,000 m at a non-positive vertical rate. This threshold serves as a proxy for arrival. The model uses ground speed, altitude, heading, vertical rate, and distance to an airport as inputs. At inference time, the dashboard uses distance to the destination when coordinates are available and falls back to the nearest configured hub.

The multilayer perceptron is trained with PyTorch. The export script writes the weights to `eta_model.npz` and scaling parameters to `scaler.json`. FastAPI serves the exported model with a NumPy forward pass, so the inference service can run on a CPU with the serving dependencies alone. [Preprocessing](python-ml-service/preprocess.py) · [Training](python-ml-service/train.py) · [Export](python-ml-service/export_model.py)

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
