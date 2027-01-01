# 🏋️ StrongMan – Gym Management System

A role-based web application for running a gym, built with **Django** and **PostgreSQL**. Admins, trainers and members each get their own dashboard for memberships, training sessions, payments, workout plans and diet plans.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

## 📸 Screenshots


| Login | Membership Plans |
| ![Home](strongman-readme/screenshots/image.png) | ![Login](strongman-readme/screenshots/login.png) |
| **Membership Plans** | **Training Sessions** |
| ![Membership Plans](strongman-readme/screenshots/Screenshot%202027-01-01%20162055.png) | ![Training Sessions](strongman-readme/screenshots/Screenshot%202027-01-01%20162408.png) |
| **Member Workout Plan** | **Trainer Dashboard** |
| ![Member Workout Plan](strongman-readme/screenshots/Screenshot%202027-01-01%20182318.png) | ![Trainer Dashboard](strongman-readme/screenshots/Screenshot%202027-01-01%20163501.png) |
| **Trainer Workout Plans** | **Admin Plan Management** |
| ![Trainer Workout Plans](strongman-readme/screenshots/Screenshot%202027-01-01%20163325.png) | ![Admin Plan Management](strongman-readme/screenshots/Screenshot%202027-01-01%20182130.png) |
| **Admin Exercise Library** | |
| ![Exercise Library](strongman-readme/screenshots/Screenshot%202027-01-01%20163613.png) | |


*Screenshots use sample data.*

## ✨ Features

**Admin**
- Create and manage membership plans and training schedules
- Manage members, trainers and  create exercise library
- View memberships, bookings and payments
- Confirm or reject cash payments,payment history,

**Trainer**
- Create multi-day workout plans and assign them to members
- Write diet plans for members
- Track member workout progress
- Manage personal training
- Confirm cash received from members

**Member**
- Buy membership plans; a new plan queues after the active one
- Book free or paid training sessions
- Follow assigned workouts, log sets and view progress charts
- View diet plans, bookings and payment history
-

## 💡 Technical Highlights

- **Role-based access control** with a custom user model and view decorators
- **Two-step cash payment approval** (member → trainer → admin), with a direct member → admin option
- **Membership queueing** that calculates start and end dates automatically
- **Generic foreign key** so one `Payment` model serves both memberships and session bookings
- **Computed session status** (active, full, expired, cancelled)

> Online (UPI) payment is a **demo simulation**. No real gateway is connected.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 6 |
| Database | PostgreSQL |
| Frontend | Django Templates, HTML, CSS, JavaScript, Bootstrap |
| Charts | Chart.js |

## 📂 Project Structure

```
├── strongman/        # Settings and root URLs
├── new_app/          # Models, forms, views, decorators
│   ├── adminviews.py
│   ├── trainerviews.py
│   └── userviews.py
├── templates/        # admin/, trainer/, user/
├── static/           # CSS, JS, images
└── manage.py
```

## 🚀 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/python-gym-project.git
   cd python-gym-project
   ```
2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```
3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
4. Create a PostgreSQL database named `STRONG-MAN`, then set your own database password in `strongman/settings.py`.
5. Apply migrations and create an admin
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```
6. Start the server
   ```bash
   python manage.py runserver
   ```
   Open http://127.0.0.1:8000/

## 🔮 Future Improvements

- Real payment gateway integration
- Automated tests
- REST API
- Deployment with environment-based settings

## 👤 Author

**Adarsh Shanty**

