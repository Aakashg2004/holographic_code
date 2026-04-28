# 🔮 AI-Powered Holographic Code Visualization System

A futuristic web application that analyzes source code with AI and renders it as interactive 3D holographic graphs — functions as glowing nodes, dependencies as animated edges, all navigable in real-time 3D.

---

## 📁 Project Structure

```
holographic-code-viz/
├── backend/                   # Python FastAPI backend
│   ├── main.py                # App entry point + WebSocket
│   ├── requirements.txt       # Python dependencies
│   ├── routers/
│   │   ├── auth.py            # Login / register endpoints
│   │   ├── code.py            # Code analysis endpoints
│   │   └── visualization.py   # Visualization data endpoints
│   ├── models/
│   │   ├── user.py            # User MongoDB model
│   │   ├── snippet.py         # Code snippet model
│   │   └── analysis.py        # Analysis result model
│   ├── services/
│   │   ├── ast_parser.py      # AST-based code parser
│   │   ├── ai_service.py      # AI analysis (Claude API)
│   │   └── graph_builder.py   # Build 3D graph metadata
│   └── core/
│       ├── config.py          # Environment config
│       ├── database.py        # MongoDB connection
│       └── security.py        # JWT auth utilities
├── frontend/                  # React frontend
│   ├── package.json
│   ├── tailwind.config.js
│   ├── index.html
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── components/
│       │   ├── auth/          # Login / Register forms
│       │   ├── editor/        # Code editor component
│       │   ├── visualization/ # Three.js 3D visualizer
│       │   └── dashboard/     # Main dashboard layout
│       ├── hooks/             # Custom React hooks
│       ├── services/          # API service layer
│       └── store/             # Zustand state management
├── sample-data/               # Sample code files for testing
└── docs/                      # Architecture diagrams
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+
- MongoDB (local or Atlas)
- Anthropic API key (for AI features)

---

### 1. Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# Edit .env with your keys

uvicorn main:app --reload --port 8000
```

**Backend `.env` file:**
```env
MONGODB_URL=mongodb://localhost:27017
DB_NAME=holographic_viz
SECRET_KEY=your-super-secret-jwt-key-change-this
ANTHROPIC_API_KEY=sk-ant-...
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
```

---

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

App runs at: **http://localhost:5173**

---

## 🧩 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Create new account |
| POST | `/auth/login` | Login, returns JWT |
| POST | `/code/analyze` | Analyze code, store results |
| GET | `/code/history` | Get user's past analyses |
| POST | `/code/save` | Save code snippet |
| GET | `/visualization/{id}` | Get 3D graph data for analysis |
| WS | `/ws/{client_id}` | WebSocket for live updates |

---

## 🎮 Features

- **3D Graph** — Functions/classes as glowing nodes, calls as animated beams
- **Zoom / Rotate / Pan** — Full Three.js OrbitControls
- **Click Nodes** — See function code, line numbers, dependencies
- **AI Analysis** — Bug detection, improvement suggestions, code summary
- **AST Parsing** — Python, JavaScript, Java supported
- **Auth** — JWT-based login/register system
- **History** — All past analyses saved in MongoDB
- **WebSocket** — Real-time progress updates during analysis

---

## 🔬 MongoDB Collections

### `users`
```json
{ "_id": ObjectId, "email": "...", "username": "...", "hashed_password": "...", "created_at": Date }
```

### `code_snippets`
```json
{ "_id": ObjectId, "user_id": "...", "language": "python", "raw_code": "...", "filename": "...", "created_at": Date }
```

### `analysis_results`
```json
{
  "_id": ObjectId,
  "snippet_id": "...",
  "user_id": "...",
  "ast_structure": { "functions": [], "classes": [], "variables": [], "imports": [] },
  "ai_analysis": { "summary": "...", "bugs": [], "suggestions": [], "complexity": "medium" },
  "graph_data": { "nodes": [], "edges": [] },
  "created_at": Date
}
```
