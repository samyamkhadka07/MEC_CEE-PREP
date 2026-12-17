# MEC CEE Preparation — Flask Quiz App

A Flask web application for Medical Education Commission CEE practice. The repository contains pages for login, signup, quizzes, results, leaderboard, and administration, with question, user, and score data stored in JSON files.

## Features reflected in the source
- Login and registration pages.
- Subject-wise practice for Physics, Chemistry, Botany, Zoology, and Mental Agility Test.
- Quiz scoring, results, and leaderboard.
- Administrative question-bank management and CSV upload.

## Requirements
- Python 3.10 or newer.
- Dependencies listed in requirements.txt.

## Run locally
```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open the Flask URL printed in the terminal, normally http://127.0.0.1:5000.

## Local data
The application reads and writes questions.json, users.json, and scores.json in the application directory. Back up these files before testing CSV imports or modifying the question bank.

CSV imports use:
```csv
subject,question,optA,optB,optC,optD,answer,difficulty,explanation
```

This is the Flask/JSON implementation. It is separate from the newer Next.js/Supabase MyQuiz repositories. Runtime behavior has not been independently verified as part of this README update.
