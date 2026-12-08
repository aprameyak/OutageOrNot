# OutageOrNot

A rough read on whether the weather could cause a power outage in a U.S. state.

## Overview

OutageOrNot pulls the current National Weather Service forecast and active alerts for a state and asks GPT-3.5 Turbo to label the outage risk as very unlikely, unlikely, likely or very likely. It was built for the Google Solution Challenge 2025. The label is a language model's judgment from a prompt, not a trained or validated prediction model.

## Features

- Accepts any of the 50 state codes and maps each to a point near the state's center
- Fetches the NWS 7-day forecast, hourly forecast and active alerts
- Sends temperature, wind, precipitation probability and alert details to `gpt-3.5-turbo`
- Next.js page with a state input and the result
- `/health` endpoint for uptime checks

## Tech Stack

- **Language:** Python, TypeScript
- **Framework:** Flask, Next.js
- **Tools:** OpenAI API, National Weather Service API, flask-cors, requests, Axios

## Architecture

A Flask API (`api.py`, `model.py`) exposes `POST /predict`. It resolves the state to a location, calls `api.weather.gov` and the OpenAI API, and returns the label. The Next.js frontend in `frontend/` calls it through `app/api/client.ts`.

## Getting Started

### Prerequisites

- Python 3 and pip
- Node.js and npm
- An OpenAI API key

### Installation

```sh
git clone https://github.com/aprameyak/OutageOrNot.git
cd OutageOrNot
pip install -r requirements.txt
cd frontend && npm install
```

### Usage

Set `OPENAI_API_KEY`, start the API, then the frontend (set `NEXT_PUBLIC_API_URL` to the API address):

```sh
python api.py
cd frontend && npm run dev
```

Or call the API directly:

```sh
curl -X POST http://localhost:5000/predict -H "Content-Type: application/json" -d '{"state": "TX"}'
```

## License

MIT. See [LICENSE](LICENSE).
