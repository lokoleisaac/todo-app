# Django To-Do App

A simple to-do web app built with Django. Users can add, complete, and delete tasks. Tasks are stored in a SQLite database with timestamps (newest first).

## Features

- Add new tasks
- Mark tasks as complete
- Delete tasks
- Creation date automatically recorded
- Admin panel at `/admin`

## Tech Stack

- Django 6.0 (Python 3.14)
- SQLite
- HTML / CSS

## How to Run Locally

1. Clone the repository  
   `git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git`

2. Create a virtual environment and activate it  
   `python -m venv venv`  
   `venv\Scripts\activate` (Windows) or `source venv/bin/activate` (Mac/Linux)

3. Install Django  
   `pip install django`

4. Run migrations  
   `python manage.py migrate`

5. (Optional) Create a superuser  
   `python manage.py createsuperuser`

6. Start the server  
   `python manage.py runserver`

7. Open `http://127.0.0.1:8000/` in your browser.

## Future Ideas

- User accounts (each person sees their own tasks)
- Due dates and priorities
- Edit task titles
- Search and pagination
