# Commodity Derivatives Intelligence

## Project Overview
Commodity Derivatives Intelligence is a full-stack financial analytics dashboard designed to track, normalize, and compare MCX gold futures contracts (`GOLDM`, `GOLDTEN`, `GOLDGUINEA`, and `GOLDPETAL`).
The platform uses a Node/Express proxy server paired with a Python Flask backend and an interactive React + Vite web dashboard to provide real-time contract monitoring, physical-weight normalization, rolling-window comparisons, and price trend visualization.

## Features
- Interactive contract comparison dashboard for `GOLDM`, `GOLDTEN`, `GOLDGUINEA`, and `GOLDPETAL`.
- Physical weight normalization mode for apples-to-apples gold futures comparison.
- Rolling-window analytics (e.g., 20-day window) via `/api/comparison`.
- Contract metadata and data status tracking via `/api/contracts` and `/api/data/status`.
- Historical price retrieval and visualization via `/api/prices`.
- Dual-server architecture with Express proxying requests seamlessly to the Python Flask analytical engine.
- Responsive, modern web UI built with React 19 and Vite.
- Local SQLite database support for storing commodity intelligence records.

## Technologies Used
- React 19
- TypeScript
- Vite
- Node.js & Express (`tsx server.ts`)
- Python 3.12
- Flask & Flask-CORS
- Gunicorn
- SQLite (`backend/commodity_intelligence.db`)
- HTML5 / CSS3

## Project Structure
The project contains the React/Vite frontend, the Express proxy server (`server.ts`), the Python Flask backend (`backend/app.py`), configuration files (`package.json`, `tsconfig.json`, `vite.config.ts`, `requirements.txt`), and environment templates required to run the Commodity Derivatives Intelligence application.

## Installation
1. **Install Python**
Install Python 3.12 (or 3.10+) and verify that Python is available.
python --version

2. **Open the project folder**
Open the Commodity Derivatives Intelligence project folder in Visual Studio Code.

3. **Install dependencies**
Run these commands in the terminal:
npm install
py -3.12 -m pip install -r requirements.txt

4. **Run the application**
npm run dev

5. **Open the website**
https://commodity-derivatives-intelligence.onrender.com
*(For local testing: http://localhost:3000)*

## How to Use
1. Start the Commodity Derivatives Intelligence application using `npm run dev`.
2. Wait for both the Express server (port `3000`) and the Python Flask API (port `5001`) to initialize.
3. Open `http://localhost:3000` (or the live Render link) in your web browser.
4. View active MCX gold futures contracts and live data status.
5. Select two contracts (e.g., `GOLDM` and `GOLDTEN`) to run a side-by-side comparison.
6. Adjust the rolling window and normalization mode (`physical_weight`) to inspect relative price movements.
7. Explore the price history and charts displayed on the dashboard.
8. Use the data management workflow to take a bulk copy of the dataset, investigate anomalies or missing values, and validate the records before relying on them for analysis.

## Important Notes
- Keep the terminal running while using the application (`Ctrl + C` stops both servers).
- The frontend/Express server runs on port `3000` and the Python Flask backend runs on port `5001` by default.
- Ensure `server.ts` spawns `"python"` (instead of `"python3"`) when running on Windows.
- Never upload `.env`, `GEMINI_API_KEY`, passwords, or sensitive credentials to a public repository.
- Both Node.js and Python dependencies must be installed before starting the application.
- For production deployment on platforms like Render, configure both the Node build/start flow and the Python Flask service (or containerize them together) and set `GEMINI_API_KEY` and `APP_URL` in Environment Variables.

## Project Details
- Project Name: Commodity Derivatives Intelligence
- Project Type: Commodity Futures Analytics and Comparison Dashboard
- Application: MCX Gold Derivatives Intelligence Dashboard
- Frontend / Proxy: React 19, Vite, Node.js / Express (`server.ts`)
- Backend: Python Flask (`backend/app.py`)
- Database: SQLite (`backend/commodity_intelligence.db`)
