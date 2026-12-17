# MEC CEE Preparation — Flask Quiz App

A Flask application intended for Medical Education Commission CEE practice. The repository contains HTML files for login, signup, quizzes, results, leaderboard, and administration, plus question, user, and score JSON data.

## Technology
- Python and Flask
- Jinja2 templates
- JSON-file persistence
- Werkzeug password hashing

## Local setup

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The Flask development server is configured for port 5000 by default.

## Data files
- questions.json — question bank.
- users.json — user records.
- scores.json — quiz scores.

Back up these files before testing CSV imports or editing the question bank. The admin CSV workflow expects:

```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

## Known runtime blocker

The Flask app is configured with `template_folder="templates"`, but the repository currently stores its HTML files at the repository root and has no `templates/` directory. A live request to `/login` therefore returns a Jinja `TemplateNotFound` error. The application needs a template-path correction or a proper templates directory before its UI can be documented with a valid runtime screenshot.

This README describes the committed source and explicitly does not claim that the current app runs successfully.