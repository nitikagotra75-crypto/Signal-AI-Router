# Signal – Smart AI Router

Signal is a full-stack application that **classifies every user query and routes it to the AI model best suited to answer it**. Coding questions go to a large code-capable model, creative requests go to a creative model, and everything else goes to a fast general-purpose model. Every request is logged to MongoDB and surfaced in an analytics dashboard.

The entire stack is designed to run on **free-tier APIs** (Groq, Google Gemini, OpenRouter), with automatic fallbacks so a single provider outage or rate limit does not break the app.

## Features

- **Automatic query classification** into `CODING`, `CREATIVE`, or `GENERAL`
- **Multi-provider routing** across Groq, OpenRouter, and Google Gemini
- **Cascading fallbacks** – if one provider fails, the next one answers
- **Short-query shortcut** – queries under 20 characters skip classification and are answered directly
- **Request validation** – type, emptiness, and a 4,000-character limit
- **Query history** persisted in MongoDB (query, category, engine, response, latency)
- **Analytics dashboard** – total queries, average latency, and usage by engine and category
- **Visual routing path** in the chat UI showing Query → Category → Engine

## How Routing Works

| Query type | Primary engine | Fallback chain |
| ---------- | -------------- | -------------- |
| Short (< 20 chars) | Llama 3.1 8B (Groq) | Gemini Flash |
| `CODING` | Llama 3.3 70B (Groq) | Gemini Flash |
| `CREATIVE` | Gemma 2 9B (OpenRouter) | Llama 3.3 70B (Groq) → Gemini Flash |
| `GENERAL` | Llama 3.1 8B (Groq) | Gemini Flash |

Classification is done by Llama 3.1 8B on Groq first, with Gemini Flash as a backup classifier. If the classifier returns anything unexpected, the query defaults to `GENERAL`.

## Architecture

```
┌──────────────────────┐        HTTP / JSON        ┌───────────────────────────┐
│  Frontend            │ ────────────────────────► │  Backend                  │
│  React 19 + Vite     │  POST /api/chat           │  Node.js + Express        │
│  (Chat, Analytics)   │  GET  /api/analytics      │                           │
└──────────────────────┘ ◄──────────────────────── │  routerService            │
                                                   │   ├─ Groq                 │
                                                   │   ├─ OpenRouter           │
                                                   │   └─ Gemini               │
                                                   │                           │
                                                   │  MongoDB (Mongoose)       │
                                                   └───────────────────────────┘
```

**Request flow**

1. The user submits a query in the React chat UI.
2. `frontend/src/api.js` sends `POST {VITE_API_BASE_URL}/api/chat` with `{ "query": "..." }`.
3. The backend validates the request, classifies the query, and routes it to the selected model.
4. The result is saved to MongoDB and returned as `{ category, engine, response, latency }`.
5. The UI renders the answer along with the routing path. The Analytics tab calls `GET /api/analytics` to display aggregated stats.

## Tech Stack

| Layer | Technologies |
| ----- | ------------ |
| Frontend | React 19, Vite |
| Backend | Node.js (ES modules), Express, Mongoose, CORS, dotenv |
| Database | MongoDB |
| AI providers | Groq (via OpenAI SDK), OpenRouter (via OpenAI SDK), Google Gemini (`@google/genai`) |

## Project Structure

```
Signal-AI-Router/
├── backend/
│   ├── server.js              # Entry point: connects DB, starts server
│   ├── app.js                 # Express app, CORS, routes, error handling
│   ├── config/                # Environment loading and MongoDB connection
│   ├── routes/                # /api/chat and /api/analytics
│   ├── controllers/           # Request handlers
│   ├── middleware/            # Request validation and error handlers
│   ├── models/Query.js        # Mongoose schema for logged queries
│   └── services/              # routerService + Groq / Gemini / OpenRouter clients
└── frontend/
    └── src/
        ├── App.jsx            # Chat / Analytics tabs
        ├── api.js             # Backend API client
        ├── routeTokens.js     # Colors and labels for categories and engines
        └── components/
            ├── ChatInterface.jsx
            └── Dashboard.jsx
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- A MongoDB instance (local or MongoDB Atlas)
- API keys for [Groq](https://console.groq.com), [Google AI Studio (Gemini)](https://aistudio.google.com), and [OpenRouter](https://openrouter.ai)

### 1. Clone the repository

```bash
git clone https://github.com/nitikagotra75-crypto/Signal-AI-Router.git
cd Signal-AI-Router
```

### 2. Configure and start the backend

```bash
cd backend
npm install
```

Create a `backend/.env` file:

```env
MONGODB_URI=mongodb://localhost:27017/signal-ai-router
GEMINI_API_KEY=your_gemini_key
GROQ_API_KEY=your_groq_key
OPENROUTER_API_KEY=your_openrouter_key

# Optional
PORT=5000
CLIENT_ORIGIN=http://localhost:5173
```

Then start the server:

```bash
npm start
```

The backend runs on `http://localhost:5000`. The app exits on startup if any required variable is missing.

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`. To point it at a different backend, create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000
```

## Environment Variables

**Backend**

| Variable | Required | Default | Description |
| -------- | -------- | ------- | ----------- |
| `MONGODB_URI` | Yes | – | MongoDB connection string |
| `GEMINI_API_KEY` | Yes | – | Google Gemini API key |
| `GROQ_API_KEY` | Yes | – | Groq API key |
| `OPENROUTER_API_KEY` | Yes | – | OpenRouter API key |
| `PORT` | No | `5000` | Server port |
| `CLIENT_ORIGIN` | No | `http://localhost:5173` | Allowed CORS origin (the frontend URL) |

**Frontend**

| Variable | Required | Default | Description |
| -------- | -------- | ------- | ----------- |
| `VITE_API_BASE_URL` | No | `http://localhost:5000` | Backend base URL |

## API Reference

### `GET /api/health`

Returns `{ "status": "ok" }`.

### `POST /api/chat`

**Request**

```json
{ "query": "Write a Python function to reverse a linked list" }
```

**Response**

```json
{
  "category": "CODING",
  "engine": "llama-3.3-70b-versatile",
  "response": "...",
  "latency": 1240
}
```

**Errors:** `400` for an invalid query (missing, not a string, empty, or over 4,000 characters), `502` when AI routing fails.

### `GET /api/analytics`

```json
{
  "totalQueries": 42,
  "averageLatency": 980,
  "engineUsage": [{ "engine": "llama-3.3-70b-versatile", "count": 20 }],
  "categoryUsage": [{ "category": "CODING", "count": 20 }]
}
```

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, and open a pull request.

## License

[Add your license here, e.g. MIT]

## Author

**Nitika Gotra** – [@nitikagotra75-crypto](https://github.com/nitikagotra75-crypto)
