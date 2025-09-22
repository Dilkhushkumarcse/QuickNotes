Create environment -------   python -m venv venv
activate environments ------- venv\Scripts\Activate.ps1
Install module -------- pip install -r requirements.txt
run main file ------- python app.py


# QuickNotes App

A **Flask-based web application** to create, view, edit, and delete notes

---

## Features

* User registration and login/logout
* Create, view, edit, and delete notes
* Responsive layout with modern design
* Flash messages for notifications
* Secure password hashing using **Werkzeug**
* Access control: users can only see their own notes

## Demo

**Home Page / Dashboard:**

![Dashboard](screenshots/Home%20page.png)

**Create Note:**

![Create Note](screenshots/Create%20Notes.png)

**View Note:**

![View Note](screenshots/View%20Notes.png)

**Edit Note:**

![Edit Note](screenshots/View%20Notes.png)


## Technologies

* **Backend:** Python 3.x, Flask, Flask-Login, Flask-SQLAlchemy
* **Frontend:** HTML5, CSS3, Bootstrap 5, Quill.js
* **Database:** SQLite (default)
* **Authentication:** Flask-Login with secure password hashing

**Create the database:**

   ```bash
   python
   >>> from app import db, app
   >>> with app.app_context():
   ...     db.create_all()
   ... 
   >>> exit()
   ```

## Usage

1. **Register a new account** or login with existing credentials
2. Navigate to **My Notes** to see all notes
3. Click **+ New Note** to create a note with title, body, and tags
4. Click a note to **view, edit, or delete** it
6. Notes are **user-specific**, other users cannot see your notes

