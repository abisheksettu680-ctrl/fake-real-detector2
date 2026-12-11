# Real vs Fake Image Detector

Full-stack app: upload a photo, get told whether it's **real** or **AI-generated / fake**,
with an explanation and confidence score.

```
fake-real-detector/
├── backend/     FastAPI + Hugging Face + Gemini + OpenRouter + NLTK/spaCy/scikit-learn + MongoDB
└── frontend/    React (Vite) upload UI
```

## ⚠️ About the API keys
No real API keys are (or should ever be) hard-coded in this project. You listed
**Gemini, OpenRouter, and Hugging Face** as the providers to use — the backend is wired
up to call all three, but it reads the actual key values from environment variables
(`backend/.env`), which you fill in yourself from:

- Hugging Face: https://huggingface.co/settings/tokens
- Gemini: https://aistudio.google.com/app/apikey
- OpenRouter: https://openrouter.ai/keys

`backend/.env.example` shows exactly which variables to set. Never commit your real `.env`.

## How detection works
1. **Hugging Face** deepfake-detection model classifies the raw image → REAL/FAKE + score.
2. **Gemini** (vision) looks at the image and explains *why* it looks real or fake
   (texture, lighting, symmetry, hands, etc). If Gemini errors out, **OpenRouter**
   is used as an automatic fallback with the same prompt.
3. **NLTK + spaCy** parse that explanation to pull out forensic keywords, and
   **scikit-learn** (TF-IDF) turns those into a numeric "text confidence" signal.
4. All three signals are blended (weighted ensemble) into one final verdict + % confidence.
5. Result is logged to **MongoDB** for history (optional — app works fine without it).

## Quick start

**Backend**
```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
cp .env.example .env      # then paste in your real keys
uvicorn app:app --reload --port 8000
```

**Frontend** (new terminal)
```bash
cd frontend
npm install
cp .env.example .env      # VITE_API_URL=http://localhost:8000
npm run dev
```

Open http://localhost:5173, upload a photo, click **Analyze Image**.

## Deployment
- **Backend** → Render Web Service (Docker) or AWS (ECS/App Runner/Elastic Beanstalk). See `backend/README.md`.
- **Frontend** → Render Static Site / Netlify / Vercel. See `frontend/README.md`.
- **Database** → MongoDB Atlas free tier works great; just set `MONGODB_URI` in the backend env.

## Tech stack (as requested)
| Layer      | Tech |
|------------|------|
| Frontend   | React, HTML, CSS, JS (Vite) |
| Backend    | Python, FastAPI |
| AI Models  | Hugging Face deepfake classifier + Gemini/OpenRouter vision LLMs |
| NLP        | NLTK, spaCy, scikit-learn (explanation parsing + text confidence scoring) |
| Database   | MongoDB (via pymongo) |
| Deployment | Render / AWS (Docker) |
