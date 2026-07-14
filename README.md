# Business Lead Manager (BLM)

[![JavaScript](https://img.shields.io/badge/language-JavaScript-F7DF1E?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![React](https://img.shields.io/badge/frontend-React-61DAFB?logo=react)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/backend-Node.js-339933?logo=nodedotjs)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/scraper-Python-3776AB?logo=python)](https://python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Deployed on Vercel](https://img.shields.io/badge/deployed%20on-Vercel-000000?logo=vercel)](https://blm-two.vercel.app)

Business Lead Manager (BLM) is a custom, local-first CRM application designed to automate and manage your sales lead generation effortlessly. It incorporates an automated Google Maps data scraper, robust CSV import functionality, and an intuitive frontend for effective lead tracking.

## Features

- **Local-First Environment:** A secure, API-free CRM environment running completely on your local machine.
- **Automated Google Maps Scraping:** A dedicated Python scraping service powered by Playwright for extracting local business leads automatically.
- **Bulk CSV Importing:** Seamless capabilities to import external datasets directly into the CRM.
- **Lead Tracing & Tagging:** Powerful search keyword tagging applied to all scraped leads, for meticulous categorization and easier outreach follow-ups.
- **🔒 Security Hardened:** Automated vulnerability scanning via [Sentinel](.jules/sentinel.md) — patches for JWT secret handling, authentication middleware, IDOR prevention, and proxy endpoint protection have been applied.

## Stack Overview

| Layer | Technology |
|-------|-----------|
| **Frontend** | React + Vite |
| **Backend** | Node.js, Express, Prisma ORM |
| **Scraper** | Python, FastAPI, Playwright |
| **Deployment** | [Vercel](https://blm-two.vercel.app) |

## Project Structure

```
BLM/
├── frontend/         # React single-page application
├── backend/          # Express server, REST API, Prisma schemas
├── python-scraper/   # FastAPI app + Playwright scraping scripts
├── .jules/           # Sentinel security journal
├── .gitignore
├── start_project.bat # One-click launcher (Windows)
└── README.md
```

## Prerequisites

- **Node.js**: v18 or newer recommended.
- **Python**: v3.9 or newer.

## Setup Instructions

### Backend Dependencies
```bash
cd backend
npm install
npx prisma generate
```

### Frontend Dependencies
```bash
cd frontend
npm install
```

### Python Scraper Setup
```bash
# Create a virtual environment in the root directory
python -m venv .venv

# Activate the virtual environment
# On Windows:
.venv\Scripts\activate

# Install requirements
cd python-scraper
pip install fastapi uvicorn playwright

# Install playwright browsers
playwright install
```

## Running the Application

### The Easy Way (Windows)
Double-click the `start_project.bat` file located in the root directory.
This batch script will automatically spawn three terminal windows and start all required services:

1. React Frontend — http://localhost:5173
2. Node.js Backend Server — Port 3001
3. Python Web Scraper API — Port 8000

> To stop the project, simply close the three terminal windows.

### The Manual Way (macOS / Linux)
Open three terminals and run the following commands:

**Terminal 1 (Backend):**
```bash
cd backend
npm run dev
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
```

**Terminal 3 (Scraper):**
```bash
cd python-scraper
# Ensure your virtual environment is activated
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

## Deployment

The app is deployed on Vercel at [blm-two.vercel.app](https://blm-two.vercel.app).

## Security

This repository uses **Sentinel** — an automated security analysis tool — to identify and fix vulnerabilities. Key security improvements include:

- ✅ Dynamic JWT secret validation (no hardcoded fallbacks)
- ✅ Authentication middleware on all API proxy endpoints
- ✅ Insecure Direct Object Reference (IDOR) prevention
- ✅ Input sanitization on proxy parameters

See [`.jules/sentinel.md`](.jules/sentinel.md) for the full security journal.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
