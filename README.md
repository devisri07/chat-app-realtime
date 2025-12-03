# Deeref — Real-time Chat App

A full-stack, WhatsApp-like real-time chat application built with a React + Vite frontend and a Flask backend (Flask-SocketIO) with persistent messages stored via SQLAlchemy. This repo contains the frontend, backend, and scripts to initialize default channels and run the app locally.

**Status:** Development — run locally for testing. See the sections below for setup and how the system works.

**Table of contents**
- **Overview**
- **Features**
- **Tech Stack**
- **Repository Structure**
- **Quick Start (Development)**
- **Environment Variables**
- **Database & Initialization**
- **API Endpoints (summary)**
- **Socket.IO Events (summary)**
- **Build & Production Notes**
- **Troubleshooting**
- **Contributing**

**Overview**
- Deeref is a small chat application that supports authentication, channel creation, real-time messaging via Socket.IO, presence/online tracking, message persistence, cursor-based pagination, channel membership, and basic channel management (create, delete, join/leave).

**Features**
- User authentication (JWT access tokens + refresh tokens)
- Create / join / leave / delete channels
- Real-time messaging with optimistic UI and message deduplication
- Presence: online user tracking per-channel
- Cursor-based message pagination (load earlier messages)
- WhatsApp-style layout: left sidebar (channels) + right chat view

**Tech Stack**
- Frontend: React 18 + Vite, axios, socket.io-client
- Backend: Flask + Flask-SocketIO, SQLAlchemy, PyJWT, bcrypt
- DB (dev): SQLite; (prod): PostgreSQL recommended
- Real-time transport: WebSocket (Socket.IO)

**Repository Structure**
- `backend/` — Flask app, models, routes, Socket.IO events, startup script
  - `app/` — main Flask package (models, routes, socketio_events, auth)
  - `run.py` — development server
  - `init_default_channels.py` — script to create default channels
- `frontend/` — React app (Vite)
  - `src/pages/Channels/ChannelsList.jsx` — sidebar and main container
  - `src/pages/Channels/ChannelView.jsx` — messages and input
  - `src/lib/` — API client and socket manager
- `README.md` — this file

**Quick Start (Development)**

Prerequisites
- Python 3.10+ (or compatible 3.x)
- Node.js 16+ / npm (or pnpm)
- (Optional) PostgreSQL for production

Backend (Windows PowerShell example)
```powershell
cd "c:\Users\srini\OneDrive\Desktop\deeref\backend"
python -m venv .venv
.\.venv\Scripts\Activate
pip install -r requirements.txt
# Set environment variables (see Environment Variables section)
# Initialize default channels (runs once or when you want to reset defaults)
python init_default_channels.py
# Run the dev server
python run.py
```

Frontend
```powershell
cd "c:\Users\srini\OneDrive\Desktop\deeref\frontend"
npm install
npm run dev
# Open the Local URL shown (e.g. http://localhost:5173 or similar)
```

Open browser: frontend (Vite) usually runs at `http://localhost:5173` (or a nearby port); backend runs at `http://127.0.0.1:5000` by default.

**Environment Variables**
The backend reads configuration from environment variables. Example `.env` entries (do not commit these):

```env
FLASK_ENV=development
SECRET_KEY=change-me
DATABASE_URL=sqlite:///deeref.db  # or your PostgreSQL URL
JWT_SECRET=change-this-secret
ACCESS_TOKEN_EXPIRES_MINUTES=15
REFRESH_TOKEN_EXPIRES_DAYS=30
# Optional (for scaling with message queue/broker)
# SOCKETIO_MESSAGE_QUEUE=redis://localhost:6379/0
```

- `SECRET_KEY` or `JWT_SECRET`: secret used to sign tokens — keep private.
- `DATABASE_URL`: SQLAlchemy DB URL.

**Database & Initialization**
- By default the dev DB is SQLite. If using PostgreSQL, set `DATABASE_URL` accordingly.
- There is an `init_default_channels.py` script to create default channels like `general`, `random`, `ai`, etc.
- If you use Flask-Migrate in the project, run migration commands (if present). If not, the app may create tables on first run depending on configuration.

**API Endpoints (summary)**
All endpoints requiring authentication expect a valid access token. The frontend uses cookies for refresh tokens and `Authorization: Bearer <token>` for access tokens.

- `POST /api/auth/signup` — create account (email/username & password)
- `POST /api/auth/login` — login, returns access token (and sets refresh cookie)
- `POST /api/auth/refresh` — exchange refresh cookie for new access token
- `POST /api/auth/logout` — logout and revoke refresh token

Channels
- `GET /api/channels` — list channels (user memberships + public channels)
- `POST /api/channels` — create channel
- `DELETE /api/channels/<channel_id>` — delete channel (owner only)
- `POST /api/channels/<channel_id>/join` — join channel
- `POST /api/channels/<channel_id>/leave` — leave channel

Messages
- `GET /api/channels/<channel_id>/messages` — fetch messages (supports `limit` and `before` cursor)
- `POST /api/channels/<channel_id>/messages` — post message (also sent via Socket.IO)

**Socket.IO Events (summary)**
Socket messages are used for real-time updates. The socket connect should include auth (token) in the `auth` object.

Client → Server
- `join_channel`: { channel_id } — join room
- `leave_channel`: { channel_id } — leave room
- `send_message`: { channel_id, content, temp_id } — send message; `temp_id` used for optimistic UI
- `typing`: { channel_id, is_typing } — typing indicators (optional)

Server → Client
- `message`: full message object when a message is persisted (includes `user` with display name)
- `presence_update`: { user_id, display_name, action: 'joined'|'left' } — when users join/leave
- `online_users_list`: { users: { user_id: { display_name, sid } } } — initial list for a channel

Notes
- The client performs optimistic message creation and deduplicates messages when the server sends the confirmed saved message (using `temp_id`).
- Presence is tracked per-channel using an in-memory mapping of sockets to users; for multi-worker production, a centralized store (Redis) + message queue is recommended.

**Build & Production Notes**
- Frontend: `npm run build` → serve static files via Nginx or any static host.
- Backend: Prefer a production WSGI server like `gunicorn` and a message queue/broker for Socket.IO scaling (e.g., `gunicorn --worker-class geventwebsocket.gunicorn.workers.GeventWebSocketWorker -w 1 run:app`), and configure `SOCKETIO_MESSAGE_QUEUE` (Redis URL) when running multiple backend processes.

**Troubleshooting**
- If frontend fails to load, check Vite port conflicts — Vite will try adjacent ports.
- If sockets don't connect, open browser console to see transport or CORS errors; verify `ACCESS_TOKEN` sent by socket auth.
- If messages duplicate, deduplication relies on `temp_id` — ensure client includes `temp_id` when emitting `send_message`.
- For online lists to work across multiple processes, configure a message queue (Redis) and the `SOCKETIO_MESSAGE_QUEUE` env var.

**Contributing**
- Fork the repo and open PRs. Keep changes small and focused.
- Run linters and tests (if present) before submitting.

**License**
- This repo follows the project's license (add LICENSE file if needed).

---

If you'd like, I can also:
- Add a short `backend/.env.example` and `frontend/.env.example` with the minimal variables.
- Add a `Makefile` / `ps1` scripts to start both servers concurrently for easier testing.

File created: `c:\Users\srini\OneDrive\Desktop\deeref\README.md`
