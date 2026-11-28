#Here is a short, ready-to-paste README for your `it-log-automation` repo, based on what’s actually in the codebase.

---

# IT Log Automation 🖥️

A lightweight **IT support dashboard** built with Flask and SQLite, designed to help IT specialists log incidents, track open issues, and access commonly used tools and spreadsheets from one place.

## 📌 What It Does

- **Secure Login** – Session-based authentication using Flask-Login and hashed passwords (SQLite user store).
- **Dashboard** – At-a-glance stats: total logs, open issues, resolution rate, and Excel export count.
- **Log Entry** – Submit new IT incidents (name + issue) directly from the dashboard.
- **Tool Links** – Quick access to ticketing, monitoring, Active Directory, VPN, and team trackers (SharePoint links).
- **Trackers** – Shortcuts to WFH kit assets, internal inventory, and IT Naga dashboard.

## 🛠️ Tech Stack

- **Backend:** Python (Flask)
- **Auth:** Flask-Login + Werkzeug password hashing
- **Database:** SQLite (`users.db`)
- **Frontend:** HTML/Jinja2 templates with a dark dashboard UI

## 🚀 Getting Started

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Create the database and your admin account
python init_db.py

# 3. Run the app
python app.py
```

Then open `http://127.0.0.1:5000` and log in with the account you created.

> **Note:** The `/submit` route currently prints log data to the console and returns a confirmation. You’ll want to wire it to a `logs` table or your preferred storage for production use.

## 📁 Project Structure

```
├── app.py            # Flask app, routes, auth logic
├── init_db.py        # Creates users.db and admin account
├── requirements.txt
├── templates/
│   ├── login.html
│   ├── index.html    # Main dashboard
│   └── tools.html    # Tool links & trackers
└── static/           # CSS / assets
