# Start here (Windows, PowerShell)

Open PowerShell **inside this folder** (the one that contains `requirements.txt`), then run these one at a time.

## 1. One-time setup

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m playwright install chromium
copy .env.example .env
notepad .env
```

You do not need to "activate" the environment. Always start commands with `.venv\Scripts\python.exe` (this avoids the
"running scripts is disabled on this system" error).

In `.env`, fill in at least:

- `ADMIN_PASSWORD` a long password of your choice (you log in to the website with it)
- `SECRET_KEY` 32+ random characters. Make one with: `.venv\Scripts\python.exe -c "import secrets;print(secrets.token_urlsafe(32))"`
- `RAPIDAPI_KEY`, `ADZUNA_APP_ID` + `ADZUNA_APP_KEY`, `JOOBLE_KEY`: job-search keys. Add at least one; without them results for India are thin
- `SMTP_USER` + `SMTP_PASSWORD`: your Gmail address and a Google **App Password** (not your normal password), needed for cold email

## 2. Check before you run

```powershell
.venv\Scripts\python.exe -m lodestar check
.venv\Scripts\python.exe -m lodestar resume
.venv\Scripts\python.exe -m lodestar selftest --phrases 14 --any-date
.venv\Scripts\python.exe -m lodestar test-email
```

## 3. Start the website

```powershell
.venv\Scripts\python.exe -m lodestar serve
```

Open http://127.0.0.1:8000, log in, open **Where to look** and make sure **India** is ticked, then press **Start search**.
Keep **Practice run** ON until the results look right.

## Moving from an older copy

Copy `.env` and the `data` folder from the old folder into this one. Do not copy the old `.venv`: create a new one (step 1).

More detail: README.md. Risks before you turn Practice run off: RISK_NOTE.md. Putting it on a server: DEPLOY.md.
