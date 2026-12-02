# The Literary Bloom – Your English Growth Journal

A Flask + SQLite English-learning web application with individual accounts, vocabulary tracking, comprehension quizzes, an essay library, and data-driven progress charts.

## Requirements
- Python 3.10+
- Internet connection for Chart.js (loaded from CDN) and Google Fonts (optional)

## Run in VS Code

### Windows (PowerShell)
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

If PowerShell blocks activation, run:
```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open http://127.0.0.1:5000

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

## First use
Register an account. The app creates its SQLite database (`instance/wordly.db`) and seeds the original comprehension and essay library automatically. Sample content is available to every user, but it is not counted as completed until the user completes it.

## Main features
- Secure password hashing and session-based authentication
- User-specific vocabulary, essay favourites, reading history and quiz attempts
- Vocabulary status/category management
- Original comprehension passages and multiple-choice quizzes
- 100 original essay entries generated from curated topic templates
- Weekly/monthly/yearly dashboard filters and charts based on real database activity
- Weekly progress report and streak calculation
- Responsive pastel yellow/pink interface

## Notes
- This is a local development project. Before public deployment, set a strong `SECRET_KEY` environment variable, enable HTTPS, configure production hosting, and add rate limiting / email verification.
- SQLite is appropriate for a student/local project. Back up `instance/wordly.db` regularly.
