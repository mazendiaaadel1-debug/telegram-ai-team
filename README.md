# 24/7 Multi-Agent AI Team on Telegram (FastAPI + Webhooks + Gemini 2.5 Flash)

A production-ready **FastAPI** backend that runs a **5-agent AI team** inside a single Telegram group using Telegram Webhooks and the official `google-genai` SDK (`gemini-2.5-flash`).

## The 5-Agent Team

| Agent Key | Arabic / English Triggers | Role | Built-in Tools |
| :--- | :--- | :--- | :--- |
| `omar` | عمر / Omar | General Manager & Coordinator | None (delegates tasks to the team) |
| `sara` | سارة / ساره / Sara | Social Media & Reels Creator | Auto-loads `sara_skill.md` |
| `adam` | آدم / ادم / Adam | R&D Technical Researcher | `search_github_repos` (GitHub API) |
| `ahmed` | أحمد / احمد / Ahmed | Web & Python Developer | `create_code_file` (sends code as Telegram file) |
| `mahmoud` | محمود / Mahmoud | Data Analyst & Reports | `create_excel_file` (styled RTL `.xlsx`), `create_text_report` |

## Key Capabilities

- **No `@username` Needed:** Call any agent naturally in Arabic or English (e.g., `يا سارة اعملي فكرة ريل`, `أحمد اعملي صفحة هبوط`, `Mahmoud build a sales sheet`), or simply **reply** to any agent's previous message.
- **Single-Transcription Voice Notes:** Send a `.ogg` voice note in the group; only the first active bot downloads and transcribes it once via `gemini-2.5-flash`, then routes it to the mentioned (or replied-to) agent.
- **Shared Group Context Memory:** Maintains a rolling 15-turn memory per `chat_id` so every agent sees recent group context.
- **Concurrency-Safe File Attachments:** Uses `contextvars.ContextVar` so simultaneous requests to Ahmed and Mahmoud never mix generated files.
- **Automatic Message Splitting:** Splits responses longer than 4,000 characters into clean sequential Telegram messages.

---

## 1. Telegram Setup (One-Time)

1. Open [@BotFather](https://t.me/BotFather) on Telegram and create 5 bots (Omar, Sara, Adam, Ahmed, Mahmoud). Save each bot token.
2. For **all 5 bots**, disable Group Privacy so they can read group messages without `@username`:
   - Send `/mybots` to `@BotFather` -> select bot -> **Bot Settings** -> **Group Privacy** -> **Turn off**.
3. Create a Telegram Group and add all 5 bots to it (granting them admin permissions is optional, but turning off Group Privacy is mandatory).

---

## 2. Local Development

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Fill in your tokens and GEMINI_API_KEY in .env
uvicorn main:app --host 0.0.0.0 --port 8000
```

> **Note:** For local webhook testing, expose port `8000` with `ngrok http 8000` and set `RENDER_EXTERNAL_URL` in `.env` to your ngrok HTTPS URL.

---

## 3. 24/7 Cloud Deployment on Render

1. Push these 5 files (`main.py`, `sara_skill.md`, `requirements.txt`, `.env.example`, `README.md`) to a GitHub repository.
2. Sign in to [Render](https://render.com) and click **New +** -> **Web Service**.
3. Connect your GitHub repository and configure:
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Open the **Environment** tab and add your secret variables:
   - `OMAR_TOKEN`
   - `SARA_TOKEN`
   - `ADAM_TOKEN`
   - `AHMED_TOKEN`
   - `MAHMOUD_TOKEN`
   - `GEMINI_API_KEY`
   - `GITHUB_TOKEN` *(optional)*
   - *(Render automatically injects `RENDER_EXTERNAL_URL` for Web Services; you only need to add it manually if using a custom domain or another host like Railway.)*
5. Click **Create Web Service**. On startup, the app automatically calls `getMe` and registers all 5 webhooks at `{RENDER_EXTERNAL_URL}/webhook/{agent_key}` with `drop_pending_updates=True`.
6. Verify deployment by opening `https://<your-service>.onrender.com/` in your browser—you should see:
   ```json
   {
     "status": "ok",
     "active_agents": ["omar", "sara", "adam", "ahmed", "mahmoud"],
     "voice_listener": "omar",
     "sara_skill_loaded": true
   }
   ```

---

## 4. Keep Alive 24/7 with UptimeRobot (Free Tier)

Render's free Web Service tier spins down after 15 minutes of inactivity. To keep your team awake 24/7:

1. Create a free account at [UptimeRobot](https://uptimerobot.com).
2. Click **Add New Monitor**:
   - **Monitor Type:** `HTTP(s)`
   - **Friendly Name:** `Telegram AI Team`
   - **URL:** `https://<your-service>.onrender.com/`
   - **Monitoring Interval:** `5 minutes`
3. Save the monitor. UptimeRobot will ping `GET /` (or `HEAD /`) every 5 minutes to prevent cold starts.
