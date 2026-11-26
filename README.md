# 🧠 StockMind

> **Autonomous AI trading agent for xStocks.** Powered by Kraken CLI + Gemini 2.5 Flash, featuring a real-time React dashboard.

## 🛠️ Tech Stack

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge)](https://recharts.org/)
[![Kraken](https://img.shields.io/badge/Kraken-5741D9?style=for-the-badge)](https://www.kraken.com/)

![Trading Mode](https://img.shields.io/badge/Mode-Paper%20%2F%20Live-22c55e?style=for-the-badge)

---

## 🚀 Features

- **AI-Powered Decisions:** Uses Google Gemini 2.5 Flash to generate intelligent trading decisions.
- **Technical Analysis:** RSI, MACD, and SMA indicators for market signals.
- **Real-Time Dashboard:** React frontend with live WebSocket updates.
- **Paper & Live Trading:** Switch between simulation and real trading modes.
- **News Sentiment:** Integrates NewsAPI for market sentiment analysis.
- **Kraken Integration:** Executes trades through Kraken CLI.
- **SQLite Database:** Persistent decision history and tracking.
- **Dynamic Configuration:** Adjust leverage and position size in real time through the dashboard.
- **Risk Management:** Automatic take profit (+5%) and stop loss (-3%) on every trade.

---

## 📋 Requirements

- **Python 3.11+**
- [Kraken CLI](https://github.com/krakenfx/kraken-cli) installed and available in `PATH`.
- **Node.js 18+** (for the frontend).
- Google AI Studio [API Key](https://aistudio.google.com/app/apikey) (Gemini).
- NewsAPI [API Key](https://newsapi.org/) (optional, for sentiment analysis).

---

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/pablomg-dev/stock-mind.git
cd stock-mind
```

### 2. Environment Configuration

Copy the example environment file and add your API keys.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Linux/macOS:**

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
GEMINI_API_KEY=your_gemini_key
KRAKEN_API_KEY=your_kraken_key
KRAKEN_API_SECRET=your_kraken_secret
NEWS_API_KEY=your_news_api_key
TICKER=PF_NVDAXUSD
INTERVAL_MINUTES=15
MODE=paper
```

### 3. Python Dependencies (Virtual Environment Recommended)

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> **Note:** If activation fails on Windows due to execution policy, run:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

### 4. Frontend Dependencies

**Windows PowerShell:**

```powershell
cd frontend
npm install
cd ..
```

**Linux/macOS:**

```bash
cd frontend
npm install
cd ..
```

---

## 🎮 Running the Application

### Quick Start (WSL/Linux)

Use the provided startup script to launch all components at once:

```bash
chmod +x start.sh
./start.sh
```

This starts:

- Trading Agent
- FastAPI Backend (`http://localhost:8000`)
- React Frontend (`http://localhost:5173`)

Press `Ctrl+C` to stop all services.

### Manual Startup (3 Terminals)

If you prefer to run each component separately:

**Terminal 1: Trading Agent**

```bash
# Activate the virtual environment first
source .venv/bin/activate  # Linux/macOS
# or
.\.venv\Scripts\Activate.ps1  # Windows

# Run the agent
python -m agent.main
```

**Terminal 2: FastAPI Backend**

```bash
# Activate the virtual environment first
source .venv/bin/activate  # Linux/macOS
# or
.\.venv\Scripts\Activate.ps1  # Windows

# Start the API server
uvicorn api.server:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 3: React Frontend**

```bash
cd frontend
npm run dev
```

The frontend will be available at `http://localhost:5173`.

---

## 📊 Architecture

```text
StockMind/
├── agent/                  # Trading agent logic
│   ├── brain.py            # Gemini AI decision engine
│   ├── signals.py          # Technical indicators (RSI, MACD, SMA)
│   ├── executor.py         # Kraken CLI execution + dynamic config
│   ├── db.py               # SQLite database operations
│   └── main.py             # Main trading loop + TP/SL
├── api/                    # FastAPI backend
│   └── server.py           # REST API + WebSocket + config endpoints
├── frontend/               # React dashboard
│   ├── src/
│   │   ├── components/
│   │   │   ├── ConfigPanel.jsx
│   │   │   ├── ReasoningFeed.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   └── PnLChart.jsx
│   │   ├── App.jsx
│   │   └── api.js
│   └── public/
│       └── favicon.svg
├── start.sh                # Quick startup script (WSL/Linux)
├── .env.example            # Environment template
├── requirements.txt        # Python dependencies
└── package.json            # Node.js dependencies
```

---

## 🔧 Configuration

### Trading Mode

Set `MODE` in your `.env` file:

- `paper` — Simulation mode (no real trades).
- `live` — Real trading through Kraken.

The dashboard displays a **Paper** or **Live** badge according to this setting.

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/decisions` | Retrieve recent trading decisions |
| GET | `/config` | Get current trading mode, leverage, and maximum position percentage |
| POST | `/config` | Update leverage (1–10) and maximum position percentage (1–25%) |
| GET | `/balance` | Retrieve current portfolio balance |
| WS | `/ws` | WebSocket connection for real-time updates |

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `GEMINI_API_KEY` | Google Gemini API key | Required |
| `KRAKEN_API_KEY` | Kraken API key | Required |
| `KRAKEN_API_SECRET` | Kraken API secret | Required |
| `NEWS_API_KEY` | NewsAPI key for sentiment analysis | Optional |
| `TICKER` | Trading pair ticker | `PF_NVDAXUSD` |
| `INTERVAL_MINUTES` | Trading loop interval | `15` |
| `MODE` | Trading mode (paper/live) | `paper` |
| `FUTURES_LEVERAGE` | Default leverage (1–10) | `5` |
| `MAX_POSITION_PCT` | Maximum position percentage (1–25) | `10` |
| `API_BASE_URL` | FastAPI backend URL for the agent | `http://localhost:8000` |
| `STOCKMIND_DB_PATH` | SQLite database path | `stockmind.db` |

---

## 🧰 Technology Overview

### Backend

- **FastAPI** — Modern Python web framework.
- **Uvicorn** — ASGI server.
- **SQLite** — Lightweight database.
- **Google Gemini 2.5 Flash** — AI decision engine.
- **Kraken CLI** — Trade execution.
- **pandas & pandas-ta** — Technical analysis.

### Frontend

- **React 18** — UI library.
- **Vite** — Development and build tool.
- **Tailwind CSS** — Utility-first styling.
- **Recharts** — Data visualization.
- **WebSocket API** — Real-time updates.

---

## ⚠️ Risk Disclaimer

StockMind supports both simulated and live trading. Live mode involves real financial risk, and automated trading decisions can result in losses. Always review your configuration and understand the risks before enabling live trading.

---

## 📝 License

This project is open source and available under the MIT License.

---

## 🤝 Contributing

Contributions are welcome! Feel free to submit a Pull Request.

---

## 📧 Contact

For questions or support, please open an issue on GitHub.
