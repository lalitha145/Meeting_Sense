<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1bUDnkQBAanweUKqLsyD54AHu2oAYOwe7

## Run Locally

**Prerequisites:**  Node.js 14.18+ (frontend), Python 3.10+ (backend)

### Frontend
1. `npm install`
2. Set `VITE_BACKEND_URL` in `.env.local` to your backend URL (e.g. `http://localhost:8000` when running backend locally). The app uses **Azure OpenAI only** (no Google API).
3. Optional: set `VITE_LOGIN_PASSWORD` in `.env.local` to require a shared password before using the app. If unset, no login page is shown.
4. `npm run dev`

### Backend (Azure OpenAI)
1. `cd backend && pip install -r requirements.txt`
2. Copy `backend/.env.example` to `backend/.env` and set Azure env vars: `AZURE_ENDPOINT`, `AZURE_OPENAI_API_KEY`, `AZURE_DEPLOYMENT_NAME`, `AZURE_API_VERSION`.
3. `uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000` (from repo root) or `python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000` from `backend/`.

## Deploy: Backend on Render + Frontend on Vercel

Yes, this setup works. Deploy backend first, then frontend, and set the frontend env to point to the backend.

### 1. Backend on Render

1. [Render](https://render.com) → **New** → **Web Service**.
2. Connect your repo, then set:
   - **Root Directory:** `backend`
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
3. **Environment** (add in Render dashboard; do not commit real keys):
   - `AZURE_GPT_MINI_ENDPOINT` (or `AZURE_ENDPOINT`)
   - `AZURE_GPT_MINI_OPENAI_API_KEY` (or `AZURE_OPENAI_API_KEY`)
   - `AZURE_GPT_MINI_DEPLOYMENT_NAME` (or `AZURE_DEPLOYMENT_NAME`)
   - `AZURE_GPT_MINI_API_VERSION` (or `AZURE_API_VERSION`)
   - `WHISPER_API_URL` (Azure Whisper endpoint for transcription)
   - `WHISPER_API_KEY`
4. Deploy. Copy your service URL (e.g. `https://your-app-name.onrender.com`).

### 2. Frontend on Vercel

1. [Vercel](https://vercel.com) → **Add New** → **Project** → import your repo.
2. **Settings:**
   - **Root Directory:** leave default (repo root)
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
3. **Environment Variables:** add **`VITE_BACKEND_URL`** = your Render backend URL (e.g. `https://your-app-name.onrender.com`) — no trailing slash. Optional: **`VITE_LOGIN_PASSWORD`** to protect the app with a shared password.
4. Deploy. After the first deploy, if you add or change env vars, redeploy so the build picks them up.

### 3. Check it works

- Open the Vercel app URL, upload an audio file. The frontend will call the Render backend; you should get transcript + summary + action items + email.
- If you see “Backend not configured” or upload fails, confirm `VITE_BACKEND_URL` is set on Vercel and matches the Render URL, then redeploy the frontend.
