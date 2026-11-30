# ChatFlow (chat_system)

A Django web app for one-to-one chat between registered users. Messages are stored in the database and shown on the chat page. It is **not real-time**: a message is sent with a normal form POST and the page reloads, with no WebSockets or live push.

## Features
- Register, log in and log out
- User profile with image, bio, online flag and last seen time
- Start a chat with another user and exchange messages
- Messages have an `is_read` flag
- Django admin

## Tech stack
Python, Django, Django REST Framework (installed), SQLite, HTML/CSS/JavaScript

## Project structure
- `users_app/` accounts and profiles
- `chat_app/` chats and messages
- `ajax_app/` placeholder app, currently empty
- `templates/`, `static/` front end

## Run locally

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/.

## Notes
Development project. `SECRET_KEY` and `DEBUG` are set for local use only; change them before any deployment.
