# WealthMind AI

A Flask-based personalized investment advisor for Indian market users.

## Overview

`WealthMind AI` is a rule-based advisory web app that helps users build a customized investment plan based on age, income, savings, expenses, debt, risk tolerance, investment experience, goal, and horizon.

It combines:
- A Flask backend with a recommendation engine
- Market data, news, and charting using `yfinance`, RSS feeds, and India-focused utilities
- A modern frontend experience built with HTML/CSS/JavaScript

## Features

- Personalized portfolio allocation across instruments such as:
  - Equity Stocks
  - Equity Mutual Funds
  - SIP
  - ELSS
  - Fixed Deposits
  - PPF
  - NPS
  - Gold / SGBs
  - Debt Mutual Funds
  - Real Estate / REITs
  - Recurring Deposits
- Profile-based risk, goal, and horizon assessment
- Market news headlines and sentiment
- NIFTY / index chart data
- Live-style market tracker and market brief endpoints
- Educational insights, priority actions, and planning guidance

## Requirements

- Python 3.11+ recommended
- Windows, macOS, or Linux
- Internet access for market data and news features

## Installation

1. Open a terminal in the project root.
2. (Optional) Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```

## Run the app

### Option 1: Using `run.bat`

```powershell
run.bat
```

This script installs dependencies if needed and starts the Flask app.

### Option 2: Directly with Python

```powershell
python app.py
```

Then open:

```text
http://127.0.0.1:5000/
```

## Project structure

- `app.py` - Flask application routes and API endpoints
- `investment_engine.py` - core investment recommendation engine and market utilities
- `indian_market_data.py` - India-specific market snapshot and chart utilities (optional)
- `live_market_scraper.py` - live market scraper and RSS aggregation (optional)
- `templates/index.html` - single-page frontend UI
- `static/app.js` - frontend logic for form handling and API calls
- `static/style.css` - app styling
- `requirements.txt` - Python dependencies
- `data/live_market_cache.json` - cached live market payload

## API Endpoints

- `GET /` - render main app UI
- `POST /api/recommend` - request a personalized investment recommendation
- `GET /api/options` - retrieve dropdown option lists for the frontend
- `GET /api/news` - fetch market headlines
- `GET /api/market-chart` - fetch daily chart series data
- `GET /api/market-tracker` - fetch watchlist tracker data
- `GET /api/live-market-scrape` - fetch RSS + snapshot live market payload
- `GET /api/market-brief` - fetch daily India market summary links and context

## Notes

- This app is educational only and is not financial advice.
- The recommendation engine uses heuristic scoring and should not replace professional guidance.
- Some endpoints depend on optional modules and network access:
  - `indian_market_data.py` may require `requests` and additional setup
  - `yfinance` powers market charts and news if available

## Troubleshooting

- If the UI shows a connection error, ensure the Flask server is running and you are visiting `http://127.0.0.1:5000/`.
- For browser warnings when opening the HTML directly, use the Flask route instead of `file://`.

## License

Use this project for educational purposes. Modify and extend it as needed.
