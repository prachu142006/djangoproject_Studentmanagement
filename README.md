# Student Management System

A Django-based student management application for storing student details and departments.

## Features

- Add a student with name, email, age, and department
- View all students
- View individual student details
- Enforce a minimum student age of 18
- Django admin interface for managing departments and students
- SQLite database

## Project Structure

```text
newdjangoproject/
|-- README.md
`-- Student_management/
    |-- db.sqlite3
    |-- manage.py
    |-- Student_management/
    |   |-- settings.py
    |   |-- urls.py
    |   `-- wsgi.py
    `-- students/
        |-- forms.py
        |-- models.py
        |-- views.py
        |-- urls.py
        `-- templates/
```

## Requirements

- Python 3.10 or newer
- Django

## Setup

1. Open a terminal in the project directory.

2. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

3. Install Django:

```powershell
python -m pip install django
```

4. Change to the Django project directory:

```powershell
cd Student_management
```

5. Apply database migrations:

```powershell
python manage.py migrate
```

6. Start the development server:

```powershell
python manage.py runserver
```

7. Open `http://127.0.0.1:8000/students/` in a browser.

## Application URLs

| Page | URL |
|---|---|
| Student list | `http://127.0.0.1:8000/students/` |
| Add student | `http://127.0.0.1:8000/students/add/` |
| Student detail | `http://127.0.0.1:8000/students/<student-id>/` |
| Django admin | `http://127.0.0.1:8000/admin/` |

## Django Admin

Create an administrator account to access the admin interface:

```powershell
python manage.py createsuperuser
```

## Database

The project uses SQLite and stores data in `Student_management/db.sqlite3`.
