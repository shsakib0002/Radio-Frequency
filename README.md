# Radio-Frequency

FastAPI-based NOC inventory and radio-monitoring tool. It keeps a radio inventory in a JSON file, checks link health with ping and SNMP, and serves a small web UI for diagnosis.

## What it does

- Stores the radio inventory in `inventory.json` (`GET /api/inventory`, `POST /api/inventory`).
- Diagnoses a link (`POST /api/diagnose`): pings the client radio, base radio and gateway, samples signal strength (RSSI) and stability over SNMP, and reports a status such as LINK UP, CLIENT DOWN, SECTOR DOWN or POP ISSUE.
- Serves the UI from `static/` (see `static/script.js`).

## Tech stack

- Python, FastAPI, Uvicorn
- `fping` and `snmpget` system tools for ping and SNMP checks

## Structure

```
Radio-Frequency/
├── main.py            # FastAPI app, inventory API, diagnosis logic
├── inventory.json     # Radio inventory data (created on first run if missing)
└── static/
    └── script.js      # Frontend logic
```

## How to run

```bash
pip install fastapi uvicorn
python main.py
```

The app listens on port `8000` — open http://localhost:8000. `fping` and `snmpget` must be installed on the machine for the health checks to work.
