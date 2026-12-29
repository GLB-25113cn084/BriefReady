# BriefReady
Turns a vague project request into a brief with confirmed, unclear and missing items.

## Run locally (Python 3.10+)
1. `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and add your Gemini key.
3. `uvicorn main:app --reload`, then open http://127.0.0.1:8000

## Deploy on Render
1. Push this folder to GitHub (never commit `.env`).
2. New > Web Service > choose the repository.
3. Build: `pip install -r requirements.txt`
4. Start: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add the environment variable `GEMINI_API_KEY`.
