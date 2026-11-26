# AI-Powered Airline Customer Support Agent

A full-stack AI chatbot for airline customer support, built with FastAPI (Python) and React (Vite). It answers flight, baggage, and travel questions using:
- Local sample airline data (demo flights, prices, baggage policies)
- Grok API for function-calling AI responses
- OpenRouter API for general travel support
- Optional AirLabs API for live flight status

---

## Features
- **Flight Search:** Find flights, prices, and schedules between cities
- **Flight Status:** Get live or sample status for specific flights
- **Baggage Policies:** Ask about baggage rules for supported airlines
- **General Travel Q&A:** Visa, documents, check-in, and more (via OpenRouter)
- **Conversational UI:** Modern chat interface with voice input/output (if supported)
- **API-first:** Backend exposes REST endpoints for all features

---

## Architecture

```
[React Frontend]  <---->  [FastAPI Backend]  <---->  [Grok API | OpenRouter API | AirLabs API]
```
- **Frontend:** React (Vite), communicates with backend via REST
- **Backend:** FastAPI, handles chat, flight, and baggage endpoints, calls AI APIs
- **Data:** Sample flight/baggage data in Python; AirLabs for live status if API key is set

---

## Folder Structure

- `backend/` — FastAPI app, AI/data logic, requirements.txt
- `frontend/` — React app (Vite), UI components, package.json
- `README.md` — Project documentation (this file)

---

## Setup Instructions

### Prerequisites
- Python 3.10+
- Node.js 18+
- (Optional) Grok, OpenRouter, and/or AirLabs API keys

### 1. Backend Setup
1. Copy `.env.example` to `.env` in `backend/` and fill in your API keys:
   ```env
   GROK_API_KEY=your_grok_api_key
   OPENROUTER_API_KEY=your_openrouter_api_key
   AIRLABS_API_KEY=your_airlabs_api_key
   ```
   > Only the backend needs API keys. Never commit `.env` to Git.
2. Install dependencies and start the server:
   ```powershell
   cd backend
   python -m pip install -r requirements.txt
   python -m uvicorn main:app --reload
   ```
   - API docs: http://localhost:8000/docs

### 2. Frontend Setup
1. Install dependencies and start the dev server:
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```
   - App runs at: http://localhost:5173 (default)

---

## Usage Examples

- **Find flights:**
  > Find flights from Delhi to Paris
- **Flight price:**
  > What's the price of a flight from Delhi to Paris?
- **Flight status:**
  > Check flight AI202
- **Baggage policy:**
  > What is the baggage allowance for Air India?
- **Travel docs:**
  > What documents do I need for international travel?

---

## API Overview

- `POST /api/chat` — Main chat endpoint (AI-powered)
- `GET /api/flights` — List all sample flights
- `GET /api/flights/{flight_number}` — Get status/details for a flight
- `GET /api/baggage/{airline}` — Get baggage policy for an airline
- `GET /api/health` — Health check

See `/docs` (Swagger UI) when backend is running for full details.

---

## Data & AI Integration
- **Sample Data:** Demo flights, prices, and baggage policies are hardcoded for realism
- **Grok API:** Used for function-calling AI responses (requires key)
- **OpenRouter API:** Handles general travel questions (requires key)
- **AirLabs API:** (Optional) Live flight status if key is set; otherwise, sample data is used

---

## Security & Best Practices
- **API keys** must only be stored in `backend/.env` (never in frontend or committed to Git)
- `.env` is gitignored by default
- Never share your API keys publicly

---

## Troubleshooting
- If the backend won’t start, check Python version and that all dependencies are installed
- If the frontend can’t connect, ensure the backend is running at `localhost:8000`
- For CORS errors, make sure both servers are running locally
- If flight status returns only sample data, check your AirLabs API key and quota

---

## Extending the Project
- Add more sample flights or airlines in `backend/airline_data.py`
- Customize chat logic in `backend/ai_agent.py`
- Add new endpoints in `backend/main.py`
- Update UI in `frontend/src/components/`

---

## License
This project is for demonstration and educational purposes only. Not for production use or live airline bookings.

