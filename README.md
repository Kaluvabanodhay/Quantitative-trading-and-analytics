# Quantitative Trading and Analytics

A stock simulator and paper trading platform for Indian (NSE) stocks. Users get virtual money to buy and sell stocks, track their portfolio and profit/loss in real time, and get alerts when a chart pattern is detected. It also has an admin panel for controlling the market and spotting suspicious trading.

- Live demo: https://stock-simulator-production.vercel.app/

![Sign up page](images/Screenshot%202026-04-24%20154607.png)

## Features

**Trading**
- Buy and sell stocks with virtual money at the current simulated price
- Stop loss and target price (take profit) on orders
- Portfolio with holdings, average buy price and live P/L
- Transaction history and watchlist
- Prices update live over WebSockets (Socket.io)

**Pattern detection**
- A separate Python (FastAPI) service checks price data for Double Bottom, Double Top and Head and Shoulders patterns
- Each signal comes with a Buy/Sell direction and a confidence score
- Patterns are shown on candlestick charts
- A background job scans stocks regularly and sends alerts for stocks in the user's watchlist (or all stocks, if turned on)

**Admin panel**
- Change stock prices manually or add volatility spikes to simulate crashes and rallies
- Fraud detection that flags unusual activity such as very high win rates
- Analytics with KPIs, trading volume and sector breakdown

## Screenshots

| Pattern analysis | Order placed |
|---|---|
| ![Analysis](images/Screenshot%202026-04-24%20154828.png) | ![Order](images/Screenshot%202026-04-24%20154858.png) |

| Admin dashboard | Admin traders view |
|---|---|
| ![Admin](images/Screenshot%202026-04-24%20154944.png) | ![Traders](images/Screenshot%202026-04-24%20155026.png) |

## Tech stack

- Frontend: React, Tailwind CSS, Recharts, Lightweight Charts, Socket.io client
- Backend: Node.js, Express, Socket.io, JWT authentication, bcrypt
- Database: PostgreSQL (Supabase)
- Pattern detection service: Python, FastAPI, Pandas, NumPy

## How it is structured

```
frontend/     React app
backend/      Express API, WebSocket server, alert engine, fraud detection
ml-service/   FastAPI service for pattern detection
database/     SQL schema
images/       Screenshots
```

The frontend talks to the backend through a REST API and Socket.io. The backend stores data in PostgreSQL and calls the Python service to detect patterns. When the alert engine finds a pattern, it pushes a notification to the user over Socket.io.

## Running locally

You need Node.js, Python 3.10+ and a PostgreSQL database (local or Supabase).

**1. Database**

```bash
psql "<your database url>" -f backend/database_setup.sql
```

**2. Pattern detection service**

```bash
cd ml-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```

**3. Backend**

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (see `backend/.env.example`):

```
DATABASE_URL=postgresql://postgres:your_password@your-host:5432/postgres
JWT_SECRET=your_jwt_secret
ML_API_URL=http://localhost:8000/predict
FRONTEND_URL=http://localhost:3000
```

Then run:

```bash
npm start
```

To add sample stocks and users, run `node seed_data.js`. To create an admin account, run `node create_admin.js`.

**4. Frontend**

```bash
cd frontend
npm install
npm start
```

Open http://localhost:3000.

## License

For educational and demonstration purposes.
