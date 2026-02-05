# Business Scout AI

An AI-powered local business discovery and negotiation agent built with LangGraph and FastAPI.

---

## What We Built

### 🔍 Smart Business Discovery
- Natural language search for local businesses (e.g., "Find the best gym in Bangalore")
- Automated parsing of user intent to extract location, business type, and goals
- Integration with SerpStack API for fetching real business data with contact details

### 📊 Review Analysis & Recommendations
- Automated scraping of Google Maps reviews using WebScraping.AI
- Sentiment analysis on reviews using Llama 3.3 70B LLM (via Groq)
- AI-powered recommendation of the best business based on review insights

### 💬 Automated SMS Negotiation
- SMS-based deal negotiation with real shop phone numbers
- AI drafts negotiation messages using review insights for leverage
- Real-time chat interface with auto-polling for shop replies

### 🤝 Human-in-the-Loop Approval
- Every AI-generated message requires user approval before sending
- Users can review, edit, or cancel messages
- Full control over the negotiation process

### 🔄 Reflection Pattern Workflow
- Generate → Critique → Revise loop for high-quality message drafting
- Context-aware responses based on conversation history
- Strategy formulation using business data and user goals

### 📡 Real-Time Streaming Dashboard
- Live updates using Server-Sent Events (SSE)
- Step-by-step visualization of agent reasoning
- Interactive UI with Maps, Call, and Negotiate buttons

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **LLM** | Groq (Llama 3.3 70B) |
| **Agent Framework** | LangGraph + LangChain |
| **Backend** | FastAPI (Python) |
| **Frontend** | HTML, CSS, JavaScript |
| **Business Search** | SerpStack API |
| **Review Scraping** | WebScraping.AI |
| **SMS Gateway** | SMSMobileAPI |
| **Real-Time Updates** | Server-Sent Events (SSE) |

---

## Key Features

- ✅ Natural language business search
- ✅ Automated review extraction and sentiment analysis
- ✅ AI-powered business recommendations
- ✅ SMS negotiation with real businesses
- ✅ Human-in-the-loop message approval
- ✅ Real-time streaming dashboard
- ✅ Reflection pattern for message refinement

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/avinashreddy1235/langgraph-business-agent.git
cd langgraph-business-agent

# Create virtual environment
python -m venv .venv
.\.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r backend/requirements.txt

# Add your API keys in .env file

# Start the server
python -m uvicorn app.main:app --reload --port 8000

# Open browser
# http://localhost:8000/frontend/dashboard.html
```

---

## Project Structure

```
├── app/
│   ├── main.py              # FastAPI routes & SSE endpoints
│   ├── agent/
│   │   ├── graph.py         # LangGraph workflow definition
│   │   ├── nodes.py         # Workflow nodes (search, analyze, negotiate)
│   │   ├── state.py         # Agent state schema
│   │   └── tools.py         # API integrations
│   └── messaging/
│       └── smsmobileapi.py  # SMS provider implementation
├── frontend/
│   └── dashboard.html       # Real-time streaming UI
├── backend/
│   └── requirements.txt     # Python dependencies
└── README.md
```

---

## Authors

Developed as a Final Year Project demonstrating AI agent capabilities with LangGraph, LLM integration, and real-world API orchestration.

---
