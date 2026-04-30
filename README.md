# Poultryfresh--farm-management-system
> Backend-powered poultry farm management system with Flutter mobile integration for tracking inventory, production, and sales -under active development.
# 🐔 PoultryFresh – Farm Management System

> **Repo Description (copy this into the GitHub repo description field):**
> Backend-powered poultry farm management system with Flutter mobile integration for tracking inventory, production, and sales — under active development.

---

![Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![Backend](https://img.shields.io/badge/Backend-Django-darkgreen)
![Mobile](https://img.shields.io/badge/Mobile-Flutter-blue)
![Database](https://img.shields.io/badge/Database-PostgreSQL-lightblue)

## Overview

**PoultryFresh** is a farm management system designed to help poultry farmers digitize and streamline their operations. The platform provides a robust backend API for tracking flock inventory, egg/meat production cycles, and sales records, with a Flutter mobile app that allows farm staff to access and update data on the go.

> ⚠️ This project is currently **under active development**. Features are being progressively implemented.

---

## Features (Planned & In Progress)

### Farm Management
- [ ] Flock registration and health tracking
- [ ] Daily production logging (eggs, weight, mortality)
- [ ] Inventory management (feed, stock levels)

### Sales & Finance
- [ ] Sales record entry and history
- [ ] Revenue reporting per cycle
- [ ] Expense tracking

### Mobile App (Flutter)
- [ ] Real-time sync with backend API
- [ ] Offline data entry with sync on reconnect
- [x] API integration foundation

### Backend / API
- [x] RESTful API structure
- [x] Core database models
- [ ] Production and inventory endpoints
- [ ] Report generation

---

## Tech Stack

| Layer      | Technology         |
|------------|--------------------|
| Backend    | Django (Python)    |
| Mobile     | Flutter (Dart)     |
| Database   | PostgreSQL         |
| API        | REST (DRF)         |
| Tools      | Git, GitHub, VS Code |

---

## Project Structure

```
poultryfresh/
├── backend/
│   ├── api/            # REST API endpoints
│   ├── models/         # Farm data models
│   ├── views/          # Request handlers
│   └── serializers/    # Data serialization
├── mobile/             # Flutter application
│   ├── lib/
│   │   ├── screens/
│   │   ├── services/   # API calls
│   │   └── models/
└── README.md
```

---

## Getting Started

> Full setup instructions will be added as the project matures.

```bash
# Clone the repo
git clone https://github.com/Brisoft-ke/poultryfresh.git
cd poultryfresh

# Backend setup
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Mobile app
cd mobile
flutter pub get
flutter run
```

---

## Author

**Brian Wamalwa**
Full-Stack Software Engineer | Backend-Focused
[GitHub](https://github.com/Brisoft-ke) · wamalwabrian337@gmail.com

---

## License

This project is under active development and not yet licensed for public use.
