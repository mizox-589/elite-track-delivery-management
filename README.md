# ELITE TRACK — Delivery Management & Real-Time GPS Tracking System

A full-stack web application for optimizing delivery operations with real-time GPS location sharing, role-based dashboards, and automated client notifications.

## Problem Statement

Local merchants and delivery teams often lack a unified, lightweight tool to assign orders, monitor driver locations in real time, and keep customers informed without requiring customers to install an app or create an account. **ELITE TRACK** solves this by connecting merchants, drivers, and customers through a single real-time platform.

## Key Features

| Feature | Merchant | Driver | Customer |
| :--- | :---: | :---: | :---: |
| Analytics dashboard (order statistics) | Yes | — | — |
| Real-time GPS map (Leaflet + OpenStreetMap) | Yes | — | Yes |
| Create and assign delivery orders | Yes | — | — |
| Manage driver accounts (create, enable/disable) | Yes | — | — |
| Toggle live GPS location sharing | — | Yes | — |
| View assigned deliveries & confirm completion | — | Yes | — |
| Public order tracking via unique token link | — | — | Yes |
| Automated email notifications | Yes | — | Yes |

## Tech Stack

- **Frontend:** React 18, React Router v6, Axios, Socket.io Client, Leaflet / React-Leaflet, React Hot Toast
- **Backend:** Node.js, Express.js, Socket.io, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`
- **Database:** PostgreSQL (`pg`)
- **Email Service:** Resend API (`resend`)
- **Project Methodology:** Agile / Scrum (academic team project)

## Architecture

```text
ELITE-TRACK/
├── elitetrack-backend/            # Node.js + Express + Socket.io API
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js              # PostgreSQL connection pool
│   │   │   └── migrate.js         # Database schema migration script
│   │   ├── controllers/
│   │   │   ├── authController.js  # Registration, login, JWT profile
│   │   │   ├── orderController.js # Order CRUD, stats, email notifications
│   │   │   └── userController.js  # Driver management & notifications
│   │   ├── middleware/
│   │   │   └── auth.js            # Role-based JWT authentication middleware
│   │   ├── routes/
│   │   │   └── index.js           # REST API route definitions
│   │   └── server.js              # Express app & Socket.io real-time server
│   ├── .env.example
│   └── package.json
│
└── elitetrack-frontend/           # React.js SPA
    ├── public/
    │   └── logo.png
    └── src/
        ├── context/
        │   └── AuthContext.js     # Global authentication & JWT state
        ├── pages/
        │   ├── Landing.js         # Public landing page
        │   ├── Login.js           # User login
        │   ├── Register.js        # Merchant registration
        │   ├── MerchantDashboard.js
        │   ├── DriverApp.js       # Driver mission & GPS sharing interface
        │   └── TrackingPage.js    # Public client tracking page
        └── services/
            ├── api.js             # Axios instance & interceptors
            └── socket.js          # Socket.io client setup
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [PostgreSQL](https://www.postgresql.org/) database (local or hosted, e.g., Railway)
- [Git](https://git-scm.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/mizox-589/elite-track-delivery-management.git
cd elite-track-delivery-management
```

### 2. Backend Setup

```bash
cd elitetrack-backend
npm install
cp .env.example .env
```

Configure `elitetrack-backend/.env` with your PostgreSQL connection string (`DATABASE_URL`), `JWT_SECRET`, `FRONTEND_URL`, and email credentials, then run the database migration and start the server:

```bash
npm run db:migrate
npm run dev
```

The backend API runs on `http://localhost:5000`.

### 3. Frontend Setup

```bash
cd ../elitetrack-frontend
npm install
cp .env.example .env
```

Configure `elitetrack-frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
```

Start the React development server:

```bash
npm start
```

The application runs on `http://localhost:3000`.

## API Endpoints

### Authentication
- `POST /api/auth/register` — Register a new merchant account
- `POST /api/auth/login` — Authenticate user and issue JWT
- `GET /api/auth/me` — Get current authenticated user profile

### Orders
- `GET /api/orders` — List merchant orders
- `GET /api/orders/stats` — Get merchant dashboard statistics
- `GET /api/orders/driver` — List orders assigned to the authenticated driver
- `POST /api/orders` — Create a new order
- `PATCH /api/orders/:id/assign` — Assign a driver to an order
- `PATCH /api/orders/:id/status` — Update order status
- `GET /api/orders/track/:token` — Public order tracking by token

### Users & Notifications
- `GET /api/users/drivers` — List drivers
- `POST /api/users/drivers` — Create a driver account
- `PATCH /api/users/drivers/:id/toggle` — Enable or disable a driver
- `GET /api/users/notifications` — Get user notifications
- `PATCH /api/users/notifications/read` — Mark notifications as read

## Real-Time Socket.io Events

- **Client → Server:** `driver:location`, `driver:sharing`, `track:join`, `order:delivered`
- **Server → Client:** `driver:location:update`, `driver:sharing:update`, `order:status:update`, `order:delivered`

## Contributors

Developed as an academic team project (*Management de Projets SI*, Scrum methodology).  
Original repository contributors preserved in Git history:
- **Noureddine Zaroual (`Z4R0U4L`)** — Initial architecture, backend/frontend integration, repository setup
- **Hamza (`mizox-589`)** — Portfolio transfer, documentation, and `.gitignore` configuration

## License

Academic project — for educational and portfolio demonstration purposes.
