# Interactive Story Generator

An AI-powered choose-your-own-adventure story generator. Enter a theme, and the app generates a branching narrative with multiple paths and endings using Google's Gemini AI.

## 🔗 Live Demo

- **Frontend:** [https://cozy-sunshine-b96b21.netlify.app](https://cozy-sunshine-b96b21.netlify.app)
- **Backend API docs:** [https://story-generator-backend-9ge3.onrender.com/docs](https://story-generator-backend-9ge3.onrender.com/docs)

> Note: The backend is hosted on a free-tier instance and may take 30–60 seconds to wake up if inactive.

## Tech Stack

**Backend**
- FastAPI
- SQLAlchemy + SQLite
- LangChain
- Google Gemini API
- Pydantic

**Frontend**
- React
- Vite

**Deployment**
- Backend: Render
- Frontend: Netlify

## Features

- Generate a unique branching story from any theme
- Multiple story paths with winning and losing endings
- Progress persists across page refreshes
- Clean, responsive UI

## Running Locally

### Backend
```bash
cd backend
uv sync
uv run main.py
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Create a `.env` file in `backend/` with: