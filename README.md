# PG Management – Python (FastAPI)

Same PG Management application as the Next.js version, built with **FastAPI** and **Jinja2 templates** for the frontend. Uses the same MongoDB database and collections. Uses **sync pymongo** (`MongoClient`) so it works on **Vercel** and other serverless platforms.

## Requirements

- Python 3.12+
- MongoDB (same as the Next.js app; can share `.env` / `MONGODB_URI`)

## Setup

1. Create a virtual environment and install dependencies:

   ```bash
   cd pgm
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   # source venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy environment variables:

   ```bash
   copy .env.example .env
   # Edit .env and set MONGODB_URI and SESSION_SECRET (same as root .env.local if sharing DB)
   ```

   Or use a `.env` file in `pgm/` with:

   - `MONGODB_URI` – MongoDB connection string (e.g. `mongodb://localhost:27017`)
   - `SESSION_SECRET` – Secret for signing session cookies (use a long random string in production)

## Run

From the **pgm** directory:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then open: **http://localhost:8000**

- **Login:** http://localhost:8000/login  
- **Register:** http://localhost:8000/register  

After login you are redirected to the main dashboard. If no building config exists, you are sent to **Config** first.

## Features (same as Next.js app)

- **Auth:** Register, login, logout (session cookie)
- **Config:** Floors and rooms per floor, max people per room, optional ground floor
- **Main:** Dashboard with room occupancy by floor
- **Rooms:** Add/remove occupants per room, vacancy and progress
- **Rent:** Per-month rent list, mark paid/unpaid
- **Advance Booking:** Add/remove advance bookings
- **History:** Activity logs with date/name/type filters

## Project layout

```
pgm/
  app/
    main.py          # FastAPI app, all routes and page/action handlers
    config.py        # Settings (env)
    database.py      # MongoDB (motor)
    auth.py          # Session cookie, password hashing
    activity_log.py  # Activity logging
    indexes.py       # MongoDB indexes
    templates/       # Jinja2 HTML templates
    static/          # CSS (style.css)
  requirements.txt
  .env.example
  README.md
```

## Database

Uses the same database name (`pg_management`) and collections as the Next.js app (`users`, `config`, `rooms`, `occupants`, `rentRecords`, `advanceBookings`, `activityLogs`). You can run either the Next.js app or this Python app against the same MongoDB; user accounts and data are shared.
