PROJECT TRAP – Detect the Scam Before It Traps You
Project TRAP is an educational scam-awareness prototype. It checks suspicious
messages, internship offers, emails, URLs, and screenshots for recognizable
warning signs, then explains those signals in plain language.
> **Safety disclaimer:** This prototype is for educational and scam-awareness
> demonstration purposes only. Do not use it to make real cybersecurity,
> legal, emergency, or financial decisions. A low-risk result does not prove a
> sender, offer, or link is legitimate.
Features
Deterministic checks for free-mail recruiter addresses, unsafe or unusual
links, money requests, urgency, and requests for sensitive information.
Screenshot text extraction for PNG and JPEG files with EasyOCR.
Optional Gemini-generated summary and safe next steps. Rule-based analysis
works without a Gemini key and remains authoritative when Gemini is enabled.
Local SQLite scan history.
Streamlit interface with a scanner, side-by-side demo, and history page.
FastAPI endpoints for health checks and message analysis.
Requirements
Python 3.10 or later
Dependencies listed in `requirements.txt`
Optional: a Google Gemini API key for AI-generated explanations
Setup
From the project directory, create and activate a virtual environment, then
install dependencies:
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```
Set `GEMINI_API_KEY` in the environment to enable the optional explainer. The
Streamlit sidebar also accepts a key for the current session. Without a key,
the app automatically uses offline explanations. EasyOCR may download its
language model the first time screenshot analysis is used.
Run the application
Start the Streamlit interface:
```powershell
streamlit run app.py
```
In another terminal, start the FastAPI backend:
```powershell
uvicorn api:app --reload
```
The API health check is `GET /health`. `POST /analyze` accepts JSON fields
`sender`, `subject`, `message`, and `url`. For screenshot analysis, include
`image_base64` and optionally `image_filename` in the JSON body. The API docs
are available at `/docs`.
Architecture
`samples.py` contains the legitimate-style and fabricated scam examples.
`analyzer.py` extracts screenshot text, applies deterministic rules, scores
findings, and optionally requests Gemini wording.
`database.py` creates and accesses the local `project_trap.db` scan history.
`app.py` provides the three-tab Streamlit UI.
`api.py` exposes the analysis engine over FastAPI.
The score only reflects the configured rules. No result validates a sender,
company, website, or job offer with an external authority.
