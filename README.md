# TaskFlow – Team Task Management System

A full-stack Flask web application for managing personal/team tasks with user authentication, priority levels, due dates, and a live dashboard.

## Features
- 🔐 User Registration & Login (secure password hashing with Werkzeug)
- 📊 Dashboard with live task statistics (Total / Pending / In Progress / Completed)
- ✅ Full CRUD on tasks (Create, Read, Update, Delete)
- 🎯 Priority levels (Low / Medium / High) with color-coded cards
- 📅 Due dates with automatic overdue highlighting
- 🔍 Search and filter tasks by status
- ⚡ Quick status update via dropdown (no page reload needed for status change flow)
- 🎨 Clean, responsive Bootstrap 5 UI

## Tech Stack
- **Backend:** Python, Flask
- **Database:** SQLite (via Flask-SQLAlchemy ORM)
- **Auth:** Flask-Login + Werkzeug password hashing
- **Frontend:** Bootstrap 5, Bootstrap Icons, Jinja2 templates

## Project Structure
```
taskflow/
├── app.py                 # Main Flask app (models, routes, auth logic)
├── requirements.txt       # Python dependencies
├── templates/
│   ├── base.html           # Base layout with navbar
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html      # Main task dashboard
│   ├── add_task.html
│   └── edit_task.html
└── static/
    └── style.css           # Custom styling
```

## Setup & Run Locally

1. **Clone / download the project folder**

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app**
   ```bash
   python app.py
   ```
   The database (`taskflow.db`) is created automatically on first run.

5. **Open in browser**
   ```
   http://127.0.0.1:5000
   ```

6. Register a new account and start managing tasks!

## Resume / Portfolio Points (sample bullet points)
- Built a full-stack task management web app using Flask, SQLAlchemy, and Bootstrap with secure user authentication and session management.
- Designed a relational database schema (User–Task one-to-many) with SQLAlchemy ORM.
- Implemented CRUD operations, search/filter functionality, and a real-time stats dashboard.
- Used Flask-Login for session-based authentication and Werkzeug for password hashing/security.

## Possible Future Enhancements
- Task categories/tags
- Email reminders for due tasks
- Team/shared task boards (multi-user collaboration)
- REST API endpoints for mobile app integration
- Deploy on Render/Railway with PostgreSQL

## Author
Pranay Rawat — BCA, Vikramaditya College (MCU Bhopal)
