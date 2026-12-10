# Healthcare Awareness RAG Chatbot

FastAPI + RAG (ChromaDB + Claude) + multilingual translation middleware + Telegram bot, containerised with Docker.

## Flow
Telegram -> bot -> POST /chat -> detect language -> translate to English -> emergency check
-> retrieve top-k chunks -> Claude answers from context only (with citations) -> translate back -> reply + sources

## Run
1. `cp .env.example .env` and fill in ANTHROPIC_API_KEY and TELEGRAM_BOT_TOKEN (create the bot with @BotFather)
2. Add trusted documents (.md/.txt) to `data/docs/` (start with `# Title` and a `Source: <url>` line)
3. `docker compose up --build`
4. Test the API: `curl -X POST localhost:8000/chat -H "Content-Type: application/json" -d '{"message":"डेंगू के लक्षण क्या हैं?"}'`
5. Re-index after adding docs: `curl -X POST localhost:8000/ingest`

## Local (no Docker)
```
pip install -r requirements.txt
python -m scripts.ingest
uvicorn app.main:app --reload
python -m bot.telegram_bot   # in another terminal, API_URL=http://localhost:8000
```
