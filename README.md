# GMSA HUDA Website

Django website project for the Ghana Muslim Students Association at HUDA.

## Project package
The initial website package is provided as `gmsa_huda_django_website.zip` in the project handoff. Extract it into the repository root to get the complete Django source tree.

## Stack
- Django
- Django Unfold administration
- SQLite for local development; PostgreSQL-ready configuration
- Responsive HTML, CSS and JavaScript

## Local setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open the public site at http://127.0.0.1:8000/ and the Unfold admin at http://127.0.0.1:8000/admin/.

## Before production
Set a strong SECRET_KEY, DEBUG=False, ALLOWED_HOSTS, CSRF_TRUSTED_ORIGINS and DATABASE_URL. Configure HTTPS, email, media storage, backups and monitoring. Replace draft copy with association-approved details and test permissions before launch.
