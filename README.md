# Music Upload & Discovery Web App

A Django learning project for browsing, searching, uploading, and commenting on music submissions.

> **Project status:** This is an older educational project, not a production-ready music platform. Its dependencies and parts of the implementation need modernization before deployment.

## Implemented functionality

Based on the current Django views and models, the project includes:

- A home page that lists music entries.
- Detail pages for approved music entries.
- Search by artist, title, and description.
- A music submission form.
- A comment form on music detail pages.
- A user registration form.

Submitted music entries are intended to be approved before appearing in public detail and search results.

## Tech Stack

- Python
- Django 3.1.2
- SQLite
- Django CKEditor

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/bornaketabi/music_web_app.git
cd music_web_app
```

### 2. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

The Django settings expect these environment variables. Generate a new secret key and set it locally; never commit the real value.

**macOS / Linux**

```bash
export DJANGO_SECRET_KEY="your-new-secret-key"
export DJANGO_DEBUG=True
export DJANGO_ALLOWED_HOSTS="127.0.0.1,localhost"
```

**Windows PowerShell**

```powershell
$env:DJANGO_SECRET_KEY = "your-new-secret-key"
$env:DJANGO_DEBUG = "True"
$env:DJANGO_ALLOWED_HOSTS = "127.0.0.1,localhost"
```

The `.env.example` file documents the expected variable names. The current settings module reads environment variables directly; it does not automatically load a `.env` file.

### 5. Run migrations and start the server

The Django project is inside the `music/` directory:

```bash
cd music
python manage.py migrate
python manage.py runserver
```

Open the local address printed by Django in your terminal.

## Security and Maintenance Notes

- A Django secret key was previously committed in `music/src/settings.py`. The current settings now require `DJANGO_SECRET_KEY` from the environment. Treat the previously published key as compromised; rotate it anywhere it may have been used. Changing the current file does not erase the old value from Git history.
- A SQLite database file is currently tracked in this repository. Review it for personal or account data before deciding whether to remove it from version control. The updated `.gitignore` prevents future untracked database files from being added, but does not untrack an existing committed file.
- Django 3.1.2 is outdated and should be upgraded before any real deployment.
- Keep `DEBUG=False` in production and configure `DJANGO_ALLOWED_HOSTS` for the deployment domain.

## Known Limitations

This repository began as a learning project. Authentication flow, upload validation, comment ownership and moderation, interface design, automated tests, and deployment configuration need further work.

## License

No license has been specified. Please contact the repository owner before reusing this project.
