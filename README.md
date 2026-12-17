Markdown
# AI Interviewer

**Practise a real job interview with an AI video interviewer — in about 5 minutes.**

AI Interviewer is a Streamlit web app that helps students and job seekers rehearse interviews in a safe, low-pressure environment. You type your name and target role, upload your resume (PDF), and the app generates three tailored interview questions. You can then answer either:

- **Video mode** — a realistic AI avatar interviewer (Beyond Presence) speaks the questions out loud and listens to your spoken answers, or  
- **Text mode** — the same three questions, answered by typing.

At the end you receive a clear scorecard: an interview score out of 100, how well your resume fits the role, the skills you are missing, and one practical project idea you can add to your resume.

No external database is required for the interview flow itself. Optional local accounts (email + password) are stored in a small SQLite file so users can sign up / log in. Session data lives only in the browser tab and disappears on refresh.

---

## Features

- **Premium landing page** with clear call-to-action and product explanation
- **Optional authentication** (sign up / log in) with secure password hashing (PBKDF2)
- **Demo mode** so visitors can try the interview without creating an account
- **Personalized questions** generated from the user’s role + resume text (via Groq)
- **Two interview modes**
  - Video interview with a Beyond Presence avatar (mic required)
  - Text interview (type your answers)
- **Resume analysis** — extract text from PDF, score fit, surface missing skills, suggest a project
- **Detailed scorecard** with per-question feedback, overall score, resume-fit percentage, and actionable next steps
- **Friendly error handling** — no raw Python tracebacks; clear messages for common problems
- **Mobile-friendly** centred layout
- **Privacy-conscious** — resume text is sent only to the AI service for the current session; nothing is permanently stored by the interview logic

---

## Tech Stack

| Layer            | Technology                          |
|------------------|-------------------------------------|
| Frontend / UI    | Streamlit                           |
| LLM              | Groq (`openai/gpt-oss-120b`)        |
| Video avatar     | Beyond Presence API                 |
| PDF parsing      | pypdf                               |
| Auth storage     | SQLite (local `users.db`)           |
| Config / secrets | python-dotenv + Streamlit secrets   |
| Language         | Python 3.10+                        |

**Python packages** (see `requirements.txt`):
streamlit>=1.40.0
groq>=0.30.0
pypdf>=5.0.0
python-dotenv>=1.0.0
requests>=2.31.0

Text

---

## Project Structure
ai-interviewer-main/
├── app.py # Main Streamlit entry point & interview screens
├── landing.py # Marketing / landing page
├── auth.py # Sign-up, login, SQLite user storage
├── ai_helpers.py # Groq calls (generate questions + score answers)
├── avatar.py # Beyond Presence agent creation & transcript fetch
├── utils.py # Shared helpers (API keys, PDF reading, cleaning)
├── PRD.md # Full product requirements document
├── requirements.txt
├── .env.example # Template for API keys
├── .gitignore
└── .streamlit/
└── config.toml # Theme + upload size limits

Text

---

## Prerequisites

1. **Python 3.10 or newer**
2. **API keys**
   - [Groq](https://console.groq.com/) — for question generation and scoring  
   - [Beyond Presence](https://bey.dev/) — for the video avatar interviewer  
3. A modern browser that can grant microphone permission (for video mode)

---

## Setup & Installation

### 1. Clone or unzip the project

```bash
# If you have the zip:
unzip "ai-interviewer-main 1.zip"
cd ai-interviewer-main
2. Create a virtual environment (recommended)
Bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
3. Install dependencies
Bash
pip install -r requirements.txt
4. Configure API keys
Copy the example environment file and fill in your keys:

Bash
cp .env.example .env
Edit .env:

Properties
GROQ_API_KEY="your_groq_api_key_here"
BEY_API_KEY="your_beyond_presence_api_key_here"
Never commit the .env file. It is already listed in .gitignore.

When deploying on Streamlit Community Cloud (or similar), you can put the same keys in Secrets instead of a .env file. The app looks for both.

5. Run the app
Bash
streamlit run app.py
The app opens in your browser (usually http://localhost:8501).

How to Use the App
Landing page
Visit the root URL → polished marketing page explaining the product.
Click Get started, Sign up, Log in, or try the Demo.
Authentication (optional)
Sign up — name, email, password (8–128 characters). Passwords are hashed with PBKDF2 (600 000 iterations) and stored only in local SQLite (users.db).
Log in — email + password.
Demo mode — skip account creation (?demo=1) and go straight to the interview.
Interview flow
Name — type your name.
Role — e.g. “AI Engineer”, “Software Developer”.
Resume — upload a text-selectable PDF (max 5 MB). The app extracts the text.
Choose mode
Start video interview — creates a Beyond Presence agent, embeds the avatar, asks for microphone access. The avatar greets you and asks the questions one by one.
Use text mode — type answers to the same three questions.
Scoring — the app retrieves the conversation (video) or uses your typed answers, then asks Groq to score them.
Scorecard — overall interview score, resume-fit %, per-question feedback, missing skills, and one project idea.
Start a new interview — clears the session and returns to the beginning.
A Start over control is available after the first screen.

Environment & Configuration
Variable / Setting	Purpose
GROQ_API_KEY	Required for LLM calls
BEY_API_KEY	Required for video avatar
.streamlit/config.toml	Theme (light blue), max upload size 5 MB
users.db	Local SQLite file created on first sign-up
The free-avatar-minutes counter is fetched from Beyond Presence on first load. If the check fails or the key is missing, the UI shows “unknown” and still allows the user to try video mode (or fall back to text).

Architecture Overview
Text
User browser
    │
    ▼
Streamlit (app.py)
    ├── landing.py          → marketing page
    ├── auth.py             → login / signup / SQLite
    ├── utils.py            → PDF text extraction, key loading
    ├── ai_helpers.py       → Groq (questions + scoring)
    └── avatar.py           → Beyond Presence (create agent, fetch transcript)
Data flow (simplified)

User uploads PDF → read_resume() extracts up to ~6 000 characters of text.
Role + resume text → Groq → 3 short, role-specific questions.
Video mode → Beyond Presence creates a temporary agent with a carefully crafted system prompt that forces it to ask only those questions.
After the interview, the transcript (or typed answers) + resume + questions → Groq → structured scorecard (JSON schema enforced).
Scorecard is rendered; session state is cleared when the user starts over.
All risky operations are wrapped in try/except and surface friendly messages instead of stack traces.

Error Handling Philosophy
The app never shows a Python traceback to the end user. Every external call (PDF parsing, Groq, Beyond Presence) is guarded. Error messages are written in plain language (see the full list in PRD.md section 11). Common situations include:

Empty name / role
Non-PDF or scanned / encrypted PDF
Missing API keys
Rate limits or temporary AI failures
Insufficient free avatar minutes
Empty answers in text mode
Transcript not ready yet
Most recoverable errors offer a Try again button or a fallback to text mode.

Security & Privacy Notes
Passwords are never stored in plain text (PBKDF2-HMAC-SHA256).
Resume text is held only in st.session_state for the current browser tab and is sent only to Groq for the current request.
API keys are read from environment variables or Streamlit secrets; they are never hard-coded.
The SQLite user database stays on the machine running the app (or the deployment host). It is listed in .gitignore.
Video conversations are handled by Beyond Presence; the app only requests the transcript after the user finishes.
Development Notes
The original product requirements live in PRD.md. The implemented code has grown beyond the absolute minimum (landing page, auth, richer styling) while keeping the core interview flow intact.
Functions are kept relatively short and documented with plain-English comments.
The UI uses a modern light theme with the Manrope font and a consistent blue accent.
Sidebar is hidden in the interview experience so the focus stays on the chat / video card.
Deployment Tips
Streamlit Community Cloud

Push the repo (without .env).
In the app settings → Secrets, add:
TOML
GROQ_API_KEY = "..."
BEY_API_KEY = "..."
Deploy. The app will pick the keys up via st.secrets.
Self-hosting

Keep the .env file on the server (never in version control).
Make sure the process has write permission if you want the local users.db to persist.
For production you may want to place a reverse proxy (nginx, Caddy, etc.) in front of Streamlit.
Limitations (Version 1)
Session data is lost on browser refresh (by design — no permanent interview history).
Video mode depends on Beyond Presence free-tier minutes and microphone access.
PDF must contain selectable text (scanned image-only PDFs are rejected).
Scoring is AI-generated and should be treated as practice feedback, not an official evaluation.
Local SQLite auth is suitable for demos and small deployments; larger production systems would typically use a managed identity provider.
Roadmap Ideas (not implemented)
Persistent interview history per user
Multiple avatar styles / languages
Downloadable PDF scorecard
Practice mode with timed answers
Integration with LinkedIn or job boards
License
This project is provided as-is for educational and personal practice use. Check any third-party service terms (Groq, Beyond Presence) before commercial deployment.

Acknowledgements
Built with [Streamlit](https://streamlit.io/)
LLM powered by [Groq](https://groq.com/)
Video avatars by [Beyond Presence](https://bey.dev/)
Product requirements originally captured in PRD.md
Happy practising!
Open the app, upload a resume, and take a short mock interview whenever you need a confidence boost.

Text

---

The file is already saved in the project at:

**`/home/workdir/artifacts/ai-interviewer-main/README.md`**
