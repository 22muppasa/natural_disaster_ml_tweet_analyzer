# Disaster Tweet Triage

A research prototype that ranks disaster-related social posts and plots reports with known locations on a map. Try the simulation locally without API keys.

- **Classification:** TF-IDF features and logistic regression; keyword matching is a fallback when model files are missing.
- **Ranking and map:** Classification confidence, urgency signals, and location data inform prioritization. The React dashboard uses Leaflet to show geolocated results.
- **Evaluation:** The original project reports **75.9% F1**. This is a historical result, not a current benchmark or a claim about emergency-response reliability.

## Run the local demo

Use Python 3.11+, Node.js 18+, and Git. From the repository root:

```bash
git clone https://github.com/22muppasa/natural_disaster_ml_tweet_analyzer.git
cd natural_disaster_ml_tweet_analyzer
python -m venv .venv
source .venv/bin/activate
python -m pip install fastapi uvicorn requests tweepy scikit-learn
SIMULATION_MODE=true python -m uvicorn enhanced_realtime_server_with_real_api:app --host 127.0.0.1 --port 8002
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1` and set `$env:SIMULATION_MODE = "true"` before starting Uvicorn. Run the backend from the repository root so it can find the checked-in model files. Only load pickle files from a trusted checkout.

In a second terminal, from the repository root:

```bash
cd disaster-heatmap-dashboard
npm ci
npm run dev
```

Some npm versions report a React peer-dependency conflict in the existing lockfile. A clean production build was not verified in this pass.

Open [the dashboard](http://localhost:5173) and [the API docs](http://localhost:8002/docs). The dashboard expects **port 8002**, so use the Uvicorn command above rather than the Python file's standalone default port.

```bash
curl --fail http://localhost:8002/health
```

## Design and limits

```text
Simulated or API posts → text classification → priority + geolocation → FastAPI → React / Leaflet
```

Simulation is the default path for a local demo. Live mode requires provider credentials and has not been reverified for this documentation update. Keep the prototype on localhost; do not expose its configuration or ingestion endpoints to a public network as-is. Simulated reports and model predictions are not verified incidents.

- [Architecture and API notes](FINAL_SYSTEM_DOCUMENTATION.md)
- [Heatmap behavior](HEATMAP_FEATURES.md)
- [Historical live API setup notes](REAL_TWITTER_API_SETUP_GUIDE.md)

Dataset: Kaggle's NLP with Disaster Tweets dataset, as credited in the original project documentation.
