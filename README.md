# 💰 Expenzo — Full-Stack MERN Expense Tracker

A production-ready expense tracker built with **MongoDB, Express, React, and Node.js**.

---

## ✨ Features

### Frontend (React)
- 🔐 **Authentication** — JWT-based register/login with protected routes
- 📊 **Dashboard** — Monthly overview, balance, income/expense stats, recent transactions
- 💸 **Transactions** — Full CRUD, filter by type/category/date, pagination, recurring support
- 🎯 **Budgets** — Set spending limits per category, track progress, color-coded alerts
- 📈 **Analytics** — Area charts, bar charts, pie charts via Recharts; category breakdown
- ⚙️ **Settings** — Profile management, currency selection
- 🎨 **Design** — Dark theme, Syne + DM Sans fonts, smooth animations, fully responsive

### Backend (Node.js + Express)
- 🔑 **JWT Auth** — Secure token-based authentication
- 🗄️ **MongoDB** — Mongoose ODM with optimized indexes
- 📦 **REST API** — Full CRUD for transactions and budgets
- 📊 **Aggregations** — Monthly trends, category breakdowns, summary stats
- 🛡️ **Validation** — express-validator on all inputs
- 🔒 **Security** — bcryptjs password hashing, route protection middleware

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB (local or MongoDB Atlas)

### 1. Clone & Install
```bash
git clone <repo-url>
cd expense-tracker

# Install all dependencies at once
npm run install:all
```

### 2. Configure Environment
```bash
cd server
cp .env.example .env
```

Edit `server/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/expense-tracker
JWT_SECRET=your_super_secret_key_here
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

### 3. Run Development Servers
```bash
# From root — runs both client & server
npm run dev

# Or separately:
npm run dev:server   # Backend on :5000
npm run dev:client   # Frontend on :3000
```

### 4. Open the App
Visit **http://localhost:3000** → Register an account → Start tracking!

---

## 📁 Project Structure

```
expense-tracker/
├── package.json              # Root scripts (concurrently)
│
├── server/                   # Express + MongoDB backend
│   ├── index.js              # App entry point
│   ├── .env.example          # Environment template
│   ├── models/
│   │   ├── User.js           # User schema
│   │   ├── Transaction.js    # Transaction schema
│   │   └── Budget.js         # Budget schema
│   ├── routes/
│   │   ├── auth.js           # /api/auth/*
│   │   ├── transactions.js   # /api/transactions/*
│   │   └── budgets.js        # /api/budgets/*
│   └── middleware/
│       └── auth.js           # JWT protect middleware
│
└── client/                   # React frontend
    ├── public/index.html
    └── src/
        ├── App.js            # Router + providers
        ├── index.css         # Global design system
        ├── context/
        │   └── AuthContext.js
        ├── utils/
        │   ├── api.js        # Axios instance + API methods
        │   └── constants.js  # Categories, currencies
        ├── components/
        │   ├── Layout.js     # Sidebar navigation
        │   └── TransactionModal.js
        └── pages/
            ├── Login.js
            ├── Register.js
            ├── Dashboard.js
            ├── Transactions.js
            ├── Budgets.js
            ├── Analytics.js
            └── Settings.js
```

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |

### Transactions
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/transactions` | List (with filters + pagination) |
| GET | `/api/transactions/summary` | Aggregated stats + trends |
| POST | `/api/transactions` | Create transaction |
| PUT | `/api/transactions/:id` | Update transaction |
| DELETE | `/api/transactions/:id` | Delete transaction |

**Query params for GET /transactions:**
- `type` — `income` or `expense`
- `category` — category name
- `startDate`, `endDate` — ISO date strings
- `page`, `limit` — pagination
- `sortBy`, `order` — sorting

### Budgets
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/budgets` | List budgets with spending |
| POST | `/api/budgets` | Create budget |
| PUT | `/api/budgets/:id` | Update budget |
| DELETE | `/api/budgets/:id` | Delete budget |

---

## 🔧 Deployment

### MongoDB Atlas (Production)
1. Create cluster at [atlas.mongodb.com](https://atlas.mongodb.com)
2. Get connection string
3. Set `MONGODB_URI` in server `.env`

### Deploy Backend (e.g. Render / Railway)
- Build command: `cd server && npm install`
- Start command: `node server/index.js`
- Set all env vars in dashboard

### Deploy Frontend (e.g. Vercel / Netlify)
- Build command: `cd client && npm run build`
- Output dir: `client/build`
- Set `REACT_APP_API_URL=https://your-backend.com/api`

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Database | MongoDB + Mongoose |
| Backend | Node.js + Express |
| Auth | JWT + bcryptjs |
| Validation | express-validator |
| Frontend | React 18 + React Router v6 |
| Charts | Recharts |
| HTTP Client | Axios |
| Notifications | react-hot-toast |
| Date Utilities | date-fns |
| Fonts | Syne + DM Sans (Google Fonts) |

---

## 📝 License
MIT — free to use and modify.
