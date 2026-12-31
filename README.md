<p align="center">
  <img src="docs/media/banner.webp" width="100%" alt="Zerodha Clone banner: a trading dashboard, end to end">
</p>

# Zerodha Clone

<p>
  <img src="https://img.shields.io/badge/React-18_and_19-2f7fd1?style=flat-square&logo=react&logoColor=white" alt="React 18 and 19">
  <img src="https://img.shields.io/badge/Express-5-334155?style=flat-square&logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/MongoDB-Mongoose_9-3f8f4a?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB Mongoose 9">
  <img src="https://img.shields.io/badge/Project-educational-c2512a?style=flat-square" alt="Project educational">
</p>

A full-stack clone of the Zerodha stock-broking website and its Kite-style trading dashboard, built as a learning project with React, Node.js/Express and MongoDB. It is made of three apps: a landing site with sign-up and login, a trading dashboard, and a REST API. Orders are simulated in MongoDB; there is no live market data and no broker connection.

> Educational project. Not affiliated with or endorsed by Zerodha.

## See it

<table>
  <tr>
    <td width="50%"><img src="docs/media/landing.webp" width="100%" alt="Landing page of the clone"><br><b>Landing site</b><br>Home, products, pricing and support pages.</td>
    <td width="50%"><img src="docs/media/signup.webp" width="100%" alt="Sign-up form"><br><b>Sign-up</b><br>Passwords are hashed with bcrypt.</td>
  </tr>
</table>

<img src="docs/media/holdings.webp" width="100%" alt="Holdings page with four simulated holdings">

**Holdings**, filled by simulated Buy orders through the API.

## Architecture

```mermaid
flowchart LR
    subgraph sgFront["frontend - React landing site - port 3001"]
        LAND["Home, About, Products,<br/>Pricing, Support pages"]
        AUTH["Signup and Login forms<br/>show or hide password"]
    end
    subgraph sgDash["dashboard - React trading UI - port 3000"]
        DATA["data.js<br/>sample watchlist and positions"]
        WL["WatchList<br/>hover actions, doughnut chart"]
        BUY["Buy window<br/>quantity, price, margin"]
        VIEWS["Holdings and Orders pages"]
    end
    subgraph sgApi["backend - Express API - port 3002"]
        RAUTH["POST /signup, POST /login<br/>bcrypt password hashing"]
        RORDER["POST /newOrder<br/>save order, update holdings"]
        RREAD["GET /allHoldings<br/>GET /allOrders"]
    end
    DB[("MongoDB<br/>users, orders, holdings")]

    LAND -->|navbar| AUTH
    AUTH -->|axios| RAUTH
    AUTH -->|redirect on success| WL
    DATA --> WL
    WL -->|click Buy| BUY
    BUY -->|axios| RORDER
    VIEWS -->|axios| RREAD
    RAUTH --> DB
    RORDER --> DB
    RREAD --> DB

    classDef cFront fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D2A4A
    classDef cDash fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B3D1E
    classDef cApi fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#4A2C00
    classDef cDb fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#1F1147
    class LAND,AUTH cFront
    class DATA,WL,BUY,VIEWS cDash
    class RAUTH,RORDER,RREAD cApi
    class DB cDb
```

## Features

### Landing site (`frontend/`)

- Home, About, Products, Pricing and Support pages, plus a 404 page, using React Router
- Sign-up form (username, email, password) and login form (email, password), each with a show/hide password button
- Error messages from the API are shown above the form; on success the browser goes to the dashboard at http://localhost:3000

### Trading dashboard (`dashboard/`)

- Top bar with NIFTY 50 and SENSEX placeholders and a menu: Dashboard, Orders, Holdings, Positions, Funds, Apps
- Watchlist of 9 sample stocks from `src/data/data.js`, with Buy, Sell, Analytics and More buttons on hover and a Chart.js doughnut chart of their prices
- Buy window: enter quantity and price, see the margin required (quantity x price), and place the order through the API
- Holdings page (quantity, average cost, last price, current value, P&L) and Orders page, both loaded from MongoDB through the API
- Summary, Positions and Funds pages that show sample or hard-coded numbers

### API (`backend/`)

- Sign-up checks that all fields are filled and that the email is not taken, then saves the user. A Mongoose pre-save hook hashes the password with bcrypt (`bcryptjs`, 10 salt rounds)
- Login finds the user by email and compares the password with bcrypt
- Every order is saved to the `orders` collection. A BUY adds to the holding and recomputes the weighted average cost; a SELL lowers the quantity, or removes the holding when you sell all of it

## API endpoints

The API runs on `http://localhost:3002` by default.

| Method | Path | What it does |
|---|---|---|
| POST | `/signup` | Body `{ username, email, password }`. Creates a user with a bcrypt-hashed password |
| POST | `/login` | Body `{ email, password }`. Returns the user's id, username and email when the password matches |
| POST | `/newOrder` | Body `{ name, qty, price, mode }` with `mode` = `BUY` or `SELL`. Saves the order and updates holdings |
| GET | `/allHoldings` | All holdings |
| GET | `/allOrders` | All orders |
| GET | `/allPositions` | All positions (not used by the dashboard yet) |
| GET | `/allWatchlist` | A fixed list of 9 sample stocks (not used by the dashboard yet) |

## Tech stack

| Part | Folder | Built with |
|---|---|---|
| Landing site | `frontend/` | React 19, React Router 7, Axios, Bootstrap 5.3 and Font Awesome from CDNs, Create React App |
| Dashboard | `dashboard/` | React 18, React Router 6, Material UI 5, Chart.js 4 with react-chartjs-2, Axios, Create React App |
| API | `backend/` | Node.js, Express 5, Mongoose 9, bcryptjs, cors, body-parser, dotenv |
| Database | | MongoDB (local server or MongoDB Atlas) |

## Project structure

```text
Zerodha-Clone/
├── backend/                  # Express API, port 3002
│   ├── index.js              # routes and MongoDB connection
│   ├── model/                # Mongoose models: Holdings, Orders, Positions, User
│   ├── schemas/              # Mongoose schemas
│   └── package.json
├── dashboard/                # React trading dashboard, port 3000
│   ├── public/
│   └── src/
│       ├── components/       # TopBar, Menu, WatchList, Summary, Orders, Holdings,
│       │                     # Positions, Funds, Apps, Buy and Sell windows, charts
│       ├── data/data.js      # sample watchlist, holdings and positions
│       └── index.js
└── frontend/                 # React landing site with signup and login, port 3001
    ├── public/images/
    └── src/landing_page/     # home, about, products, pricing, support, signup
```

## Run it locally

You need Node.js 20.19 or newer (required by Mongoose 9 and React Router 7), npm, and MongoDB: either a local server or a MongoDB Atlas connection string.

Use three terminals, one per app.

**1. API** on http://localhost:3002

```bash
git clone https://github.com/KaranDevda/Zerodha-Clone.git
cd Zerodha-Clone/backend
npm install
echo "MONGO_URL=mongodb://127.0.0.1:27017/zerodha" > .env   # or your Atlas connection string
node index.js
```

`MONGO_URL` is required. `PORT` is optional and defaults to 3002. `.env` is git-ignored, so your connection string stays out of the repo.

**2. Dashboard** on http://localhost:3000. Start it first so it gets port 3000, because the login page redirects there.

```bash
cd Zerodha-Clone/dashboard
npm install
npm start
```

The dashboard calls `http://localhost:3002` unless you set `REACT_APP_API_URL`.

**3. Landing site** on http://localhost:3001

```bash
cd Zerodha-Clone/frontend
npm install
PORT=3001 npm start          # Windows (cmd): set PORT=3001 && npm start
```

The database starts empty and there is no seed script: Holdings and Orders fill up as you place Buy orders from the watchlist.

## Not built yet

- Watchlist prices are static sample data, not live quotes, and the search box does not filter yet.
- The watchlist's Sell button is not connected. `SellActionWindow` and the API's SELL logic exist, but nothing opens the Sell window.
- Login does not create a session or token, so the dashboard does not know who is logged in and every user sees the same holdings and orders. `express-session` and `passport` are installed but not used.
- The dashboard reads positions and the watchlist from `data.js` instead of the `/allPositions` and `/allWatchlist` endpoints.
- The Apps page is a placeholder.
- `npm start` in `backend/` runs `nodemon`, which is not listed in `package.json`. Use `node index.js`, or `npx nodemon index.js` for auto-reload.
