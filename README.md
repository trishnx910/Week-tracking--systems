# Weekly Flow - Elegant Weekly Schedule Tracker

Weekly Flow is a modern, responsive, and elegant Weekly Schedule Tracker web application built using Python (Flask), SQLite, and Vanilla CSS/JavaScript.

## Features

- **User Authentication**: Secure signup and login with salt-based password hashing.
- **Drag-and-Drop Scheduling**: Effortlessly reschedule tasks by dragging them between days.
- **Task Management**: Create, edit, and delete tasks with time, priority level (High, Medium, Low), and optional notes.
- **Weekly Goals**: Track your primary targets for the week.
- **Progress Tracking**: Dynamic progress bar reflecting task completion rates.
- **Theme Toggle**: Seamless dark mode and light mode transition.
- **PDF Export**: Export your complete weekly schedule to a print-friendly PDF format.
- **Reminders**: Integrated browser-based task alerts.

## Project Structure

```text
├── app.py                 # Main Flask application with API endpoints
├── database.py            # SQLite database schema initialization and connection
├── requirements.txt       # Python dependencies (Flask)
├── templates/
│   └── index.html         # Frontend layout & HTML structure
└── static/
    ├── css/
    │   └── styles.css     # Premium dark/light styles and responsive rules
    └── js/
        └── app.js         # Interactive logic, state, drag-and-drop, and API requests
```

## How to Install and Run

### Prerequisites

- Python 3.x installed.
- Pip (Python Package Installer) installed.

### 1. Install Dependencies

Open your terminal in this directory and run:

```bash
pip install -r requirements.txt
```

### 2. Initialize Database

Run the database initialization script to create the local `schedule.db` file:

```bash
python database.py
```

### 3. Start the Flask Server

Launch the web application:

```bash
python app.py
```

By default, the server runs on [http://127.0.0.1:5000/](http://127.0.0.1:5000/). Open this address in your web browser.
