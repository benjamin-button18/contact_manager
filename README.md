# contact_manager

A contact manager web app built with Django.

## Requirements

Django 6.1 supports Python 3.12–3.15

## Setup

```powershell
git clone https://github.com/benjamin-button18/contact_manager.git
cd contact_manager
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://localhost:8000.