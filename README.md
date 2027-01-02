<div align="center">

# 🏋️ StrongMan – Gym Management System

**A role-based web application for running a gym, built with Django and PostgreSQL.**

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

[Screenshots](#-screenshots) • [Features](#-features) • [Tech Stack](#%EF%B8%8F-tech-stack) • [Setup](#-getting-started)

</div>

---

## 📖 Overview

StrongMan gives admins, trainers and members their own dashboards to manage memberships, training sessions, payments, workout plans and diet plans.

## 📸 Screenshots

<table>
  <tr>
    <td width="50%" align="center" valign="top"><b>Home Page</b><br><br><img src="strongman-readme/screenshots/image.png" alt="Home Page" width="100%"></td>
    <td width="50%" align="center" valign="top"><b>Login</b><br><br><img src="strongman-readme/screenshots/login.png" alt="Login" width="100%"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><b>Membership Plans</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20162055.png" alt="Membership Plans" width="100%"></td>
    <td width="50%" align="center" valign="top"><b>Training Sessions</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20162408.png" alt="Training Sessions" width="100%"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><b>Member Workout Plan</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20182318.png" alt="Member Workout Plan" width="100%"></td>
    <td width="50%" align="center" valign="top"><b>Trainer Dashboard</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20163501.png" alt="Trainer Dashboard" width="100%"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><b>Trainer Workout Plans</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20163325.png" alt="Trainer Workout Plans" width="100%"></td>
    <td width="50%" align="center" valign="top"><b>Admin Plan Management</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20182130.png" alt="Admin Plan Management" width="100%"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Admin Exercise Library</b><br><br><img src="strongman-readme/screenshots/Screenshot%202027-01-01%20163613.png" alt="Admin Exercise Library" width="50%"></td>
  </tr>
</table>

<p align="center"><i>Screenshots use sample data.</i></p>

## ✨ Features

| Role | Capabilities |
|---|---|
| **Admin** | • Manage membership plans and training schedules<br>• Manage members, trainers and the exercise library<br>• View memberships, bookings and payment history<br>• Confirm or reject cash payments |
| **Trainer** | • Create multi-day workout plans and assign them to members<br>• Write diet plans<br>• Manage personal training and track member progress<br>• Confirm cash received from members |
| **Member** | • Buy membership plans, with new plans queued after the active one<br>• Book free or paid training sessions<br>• Follow workouts, log sets and view progress charts<br>• View diet plans, bookings and payment history |

## 💡 Technical Highlights

- **Role-based access control** with a custom user model and view decorators
- **Two-step cash payment approval** (member → trainer → admin), with a direct member → admin option
- **Membership queueing** with automatic start and end dates
- **Generic foreign key**, so one `Payment` model serves memberships and session bookings
- **Computed session status**: active, full, expired or cancelled

> **Note:** Online (UPI) payment is a demo simulation. No real payment gateway is connected.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, Django 6 |
| **Database** | PostgreSQL |
| **Frontend** | Django Templates, HTML, CSS, JavaScript, Bootstrap |
| **Charts** | Chart.js |

## 📂 Project Structure

```
├── strongman/          # Settings and root URLs
├── new_app/            # Models, forms, views, decorators
│   ├── adminviews.py
│   ├── trainerviews.py
│   └── userviews.py
├── templates/          # admin/, trainer/, user/
├── static/             # CSS, JS, images
└── manage.py
```

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/adarshsj006/strongman-.git
cd strongman-
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux
```

**3. Install dependencies**
```bash
pip install -r strongman-readme/requirements.txt
```

**4. Set up the database**

Create a PostgreSQL database named `STRONG-MAN`, then set your database password in `strongman/settings.py`.

**5. Apply migrations and create an admin**
```bash
python manage.py migrate
python manage.py createsuperuser
```

**6. Run the server**
```bash
python manage.py runserver
```
Open http://127.0.0.1:8000/

## 🔮 Future Improvements

- Real payment gateway integration
- Automated tests
- REST API
- Deployment with environment-based settings

---

<div align="center">

**Adarsh Shanty**<br>
Python Full Stack Developer<br>
[GitHub](https://github.com/adarshsj006)

</div>
