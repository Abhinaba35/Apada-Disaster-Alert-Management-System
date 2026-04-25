# Disaster Alert System

A cross-platform disaster alert system with real-time notifications, device registration, and multilingual support. This project consists of a **backend** (Node.js/Express) and a **frontend** (React Native/Expo for mobile, Vite/React for admin dashboard).

---

## Backend (`aapada-backend/`)

A Node.js backend for a disaster alert system with message queue and feedback mechanism.

### Tech Stack
- **Node.js** + **Express.js** - API Server
- **MongoDB** - Database
- **Redis** + **BullMQ** - Message Queue

### Setup

#### Prerequisites
- Node.js v18+
- MongoDB running locally or connection string
- Redis running locally

#### Installation
```bash
npm install
```

#### Configuration
Copy `.env.example` to `.env` and update values:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/disaster_alert
REDIS_HOST=localhost
REDIS_PORT=6379
```

#### Run
```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/health` | Health check |
| POST | `/api/v1/devices/register` | Register a device |
| GET | `/api/v1/devices` | List all devices |
| POST | `/api/v1/alerts` | Create new alert |
| GET | `/api/v1/alerts` | List all alerts |
| GET | `/api/v1/alerts/:id` | Get alert with stats |
| POST | `/api/v1/alerts/feedback` | Submit receipt feedback |
| GET | `/api/v1/alerts/:id/feedback` | Get feedback for alert |
| GET | `/api/v1/queue/status` | Queue status |

### Project Structure
```
aapada-backend/
├── src/
│   ├── config/      # DB and Redis config
│   ├── models/      # Mongoose schemas
│   ├── routes/      # API routes
│   ├── services/    # Business logic
│   ├── workers/     # Queue workers
│   ├── app.js       # Express app
│   └── server.js    # Entry point
├── .env
└── package.json
```

### Deployment to Netlify

This project is configured to run on Netlify Functions.

- **MONGODB_URI**: Set this environment variable in the Netlify Dashboard.
- **Background Workers**: BullMQ and Redis-related background tasks won't run continuously on Netlify. Use a persistent server or cloud-based Redis/worker setup for production.

#### Steps to Deploy
1. Install Netlify CLI: `npm install -g netlify-cli`
2. Login: `netlify login`
3. Run `netlify init` or `netlify deploy`

---

## Frontend (`aapada-frontend/`)

A cross-platform mobile app (React Native/Expo) for users to receive disaster alerts, view alert history, and manage their profile. Includes multilingual support and push notifications.

### Tech Stack
- **React Native** (Expo) - Mobile app
- **React** (Vite) - Admin dashboard
- **Tailwind CSS** - Styling (admin dashboard)
- **i18next** - Internationalization

### Features
- Real-time disaster alerts with sound and notifications
- Device registration and profile management
- Alert history and feedback
- Multilingual UI (English, Hindi, Bengali, Punjabi)
- Admin dashboard for alert management

### Setup

#### Prerequisites
- Node.js v18+
- Expo CLI (`npm install -g expo-cli`)

#### Installation
```bash
cd aapada-frontend
npm install
```

#### Run (Mobile App)
```bash
expo start
```

#### Run (Admin Dashboard)
```bash
cd aapada-backend/admin-dashboard
npm install
npm run dev
```

### Project Structure
```
aapada-frontend/
├── src/
│   ├── screens/        # App screens
│   ├── services/       # API, notifications, etc.
│   ├── store/          # State management
│   ├── theme/          # Theme and colors
│   └── i18n/           # Translations
├── assets/             # Images, icons, sounds
├── App.js
└── package.json

admin-dashboard/
├── src/
│   ├── components/     # UI components
│   ├── pages/          # Dashboard pages
│   ├── lib/            # Utilities
│   └── services/       # API calls
├── public/
├── index.html
└── package.json
```

### Environment Variables
- See `.env.example` for required variables for backend and frontend.

---

## License

MIT License. See `LICENSE` file for details.
