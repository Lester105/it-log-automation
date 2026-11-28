<h1 align="center">🖥️ IT Log Automation</h1>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python"></a>
  <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-2.x-000000?logo=flask&logoColor=white" alt="Flask"></a>
  <a href="https://flask-login.readthedocs.io/"><img src="https://img.shields.io/badge/Flask--Login-Auth-000000" alt="Flask-Login"></a>
  <a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white" alt="SQLite"></a>
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status">
</p>

<p align="center">
  A lightweight <b>IT support dashboard</b> built with Flask and SQLite, designed for IT specialists to log incidents, track open issues, and access commonly used tools and spreadsheets from one secure, centralized hub.
</p>

## 📌 What It Does

- **Secure Authentication** – Session-based login system using Flask-Login and hashed passwords (Werkzeug).
- **Dashboard Overview** – At-a-glance stats including total logs, open issues, resolution rate, and Excel export counts.
- **Log Entry** – Submit new IT incidents (name + issue) directly from the dashboard.
- **Tool Links** – Quick access to ticketing, monitoring, Active Directory, VPN, and team trackers (SharePoint links).
- **Trackers** – Shortcuts to WFH kit assets, internal inventory, and IT Naga dashboard.

## 🛠️ Tech Stack & Frameworks

| Layer | Tool / Framework |
|---|---|
| **Backend Framework** | Flask (Python) |
| **Authentication** | Flask-Login, Werkzeug Security (password hashing) |
| **Database** | SQLite (`users.db`) |
| **Frontend Templates** | HTML5, Jinja2 |
| **Styling** | Custom CSS (`static/` folder) |
| **Environment** | Python 3.x, Virtualenv |

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed, then install the required packages:

```bash
pip install -r requirements.txt
