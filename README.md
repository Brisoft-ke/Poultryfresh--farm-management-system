# 🐔 PoultryFresh — Farm Management System

> **Repo description (paste into the GitHub "About" field):**
> Multi-tenant poultry farm management platform — Django REST backend, real-time delivery tracking, credit-based ordering, and M-Pesa payments — with dedicated Flutter apps for customers, delivery agents, and farm staff.

---

![Status](https://img.shields.io/badge/Status-Core%20System%20Complete-brightgreen)
![Backend](https://img.shields.io/badge/Backend-Django%20%2B%20DRF-darkgreen)
![Realtime](https://img.shields.io/badge/Realtime-Django%20Channels-6f42c1)
![Mobile](https://img.shields.io/badge/Mobile-Flutter-blue)
![Database](https://img.shields.io/badge/Database-PostgreSQL-lightblue)
![Payments](https://img.shields.io/badge/Payments-M--Pesa%20Daraja-00A651)

---

## Overview

**PoultryFresh** is a full farm-to-customer platform for a poultry business: internal farm operations (flock, mortality, egg production) feed a live customer-facing storefront where buyers register, order, and pay by M-Pesa or credit, while delivery agents track and complete deliveries in real time. One Django backend serves three separate client applications — a customer mobile app, a delivery agent mobile app, and a staff admin panel — through a single, tenant-scoped REST + WebSocket API.

This isn't a UI mockup or a CRUD scaffold. Every flow described below — registration, KYC/OTP gating, concurrency-safe credit and stock enforcement, M-Pesa settlement, and live WebSocket location broadcast — has been built and verified end-to-end with real HTTP and WebSocket requests during development.

---

## Architecture highlights

A few deliberate engineering decisions worth calling out, since they're the parts that separate this from a tutorial-level build:

- **Multi-tenant by design** — every table is scoped by `farm_id`, with scoping applied explicitly (`Model.objects.for_user(request.user)`) rather than through implicit middleware magic, so tenant isolation is visible at every call site, not hidden.
- **Three independent authentication realms** — staff, customers, and delivery agents are genuinely different principals with different data shapes and lifecycles. Each gets its own JWT claim and its own authentication class; a token from one realm cannot resolve to a user in another.
- **Concurrency-safe ordering** — placing an order checks live stock (derived from real egg-production records, never a hand-maintained counter) and credit limit inside one atomic transaction with row-level locking (`select_for_update`), so two simultaneous orders from the same customer can't both pass a check only one of them should.
- **Real M-Pesa Daraja integration** — not a stub. Implements the actual two-step async flow Safaricom requires: initiate an STK push, create a pending payment, and settle it later when Daraja's callback arrives — matching Daraja's real, documented payload shape.
- **Real-time delivery tracking** — Django Channels broadcasts a delivery agent's GPS pings over WebSockets to a channel group keyed by delivery ID, so a customer's live tracking screen updates instantly rather than polling.

---

## Features

### Core farm operations
- [x] Multi-tenant Farm model with role-based staff accounts (Owner / Manager / Worker)
- [x] Flock tracking with computed (not stored) live bird counts, derived from a mortality event log
- [x] Egg production logging, feeding real-time stock calculations

### Customer platform
- [x] Registration with national ID + phone number
- [x] Phone verification via SMS OTP (with resend + expiry)
- [x] Automated KYC verification integration point (Smile ID)
- [x] Account activation gated on **both** phone and KYC clearing independently
- [x] Live stock and credit-balance summary
- [x] Order placement with real-time stock and credit-limit enforcement
- [x] M-Pesa payment via Safaricom Daraja (STK push + async callback settlement)
- [x] Credit-based ordering with automatic balance settlement on payment

### Delivery
- [x] Automatic delivery assignment to available agents
- [x] Dedicated delivery agent app — assigned deliveries, live GPS sharing, mark-delivered
- [x] Real-time location broadcast to customer app over WebSockets
- [x] Automated order-confirmation and delivery-completion messaging

### Admin
- [x] Fully branded Django admin as the staff back office — farms, flocks, customers, orders, deliveries, agents, all manageable today
- [ ] Dedicated custom admin web dashboard (planned — Django admin remains a genuinely production-viable interim/permanent choice)

---

## Tech stack

| Layer | Technology | Why |
|---|---|---|
| Backend | Django + Django REST Framework | ORM, migrations, and admin out of the box; DRF for a proper REST layer |
| Real-time | Django Channels (WebSockets) | Server-push location updates, not client polling |
| Database | PostgreSQL (SQLite for local dev) | Real concurrent writes and row-level locking |
| Auth | JWT (`djangorestframework-simplejwt`) | Stateless, works cleanly across three separate client types |
| Mobile | Flutter (Dart) | One codebase, two separate apps (customer, agent), same language as any future web admin |
| HTTP client | Dio | Interceptor-based token attachment |
| Token storage | flutter_secure_storage | Real OS-level secure storage, not plain preferences |
| Location | geolocator | Real device GPS with permission handling |
| Payments | Safaricom Daraja (M-Pesa) | The dominant mobile money rail in Kenya |

---

## Project structure

```
poultryfresh_backend/
├── farms/          # Tenant, staff users, Flock, mortality, egg production
├── customers/       # Customer identity, OTP, KYC
├── orders/          # Orders, OrderItems, credit accounts, stock/credit enforcement
├── fulfillment/      # Payments, Daraja integration, delivery, WebSocket consumer, messaging
└── core/            # Settings, URL routing, ASGI/Channels config

poultryfresh_customer/    # Flutter customer app
poultryfresh_agent/        # Flutter delivery agent app
```

---

## Getting started

### Backend
```bash
git clone https://github.com/Brisoft-ke/poultryfresh.git
cd poultryfresh_backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # fill in your own values — never commit .env
python manage.py migrate
python manage.py seed_demo_data   # creates a working demo Farm, Customer, and Delivery Agent
python manage.py createsuperuser
python manage.py runserver
```
Admin panel: `http://127.0.0.1:8000/admin/`

### Customer / delivery agent apps
```bash
cd poultryfresh_customer   # or poultryfresh_agent
flutter pub get
flutter run -d chrome      # or a connected device/emulator
```
Set your Farm's UUID in `lib/config.dart` and the backend URL in `lib/api/api_client.dart` before running.

### M-Pesa sandbox testing
Daraja's callback requires a public URL — use [ngrok](https://ngrok.com) to tunnel your local server (`ngrok http 8000`) and set `MPESA_CALLBACK_URL` accordingly. Sandbox credentials are free and immediate at [developer.safaricom.co.ke](https://developer.safaricom.co.ke).

---

## Deployment

One-click deploy via [Render](https://render.com)'s Blueprint feature — `render.yaml` in the repo root defines the web service and a free Postgres database together. Push to GitHub, then in Render: **New → Blueprint**, point it at this repo, and it builds, migrates, and seeds demo data automatically.

The deployed instance runs with `DEMO_MODE=True` by default — real registration is disabled (to avoid collecting real visitors' national ID numbers through the still-stubbed KYC flow) and points visitors to the seeded demo account instead:
```
Customer:       demo_customer / DemoPass2026!
Delivery agent: demo_agent / AgentDemo2026!
```

---

## Honest production-readiness status

Transparency over polish — this is exactly what's left before this goes fully live, not hidden:

- **Live and tested**: core business logic, all three client apps, concurrency-safe ordering, real Daraja sandbox integration, environment-driven production settings (`DEBUG`, `SECRET_KEY`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS` all read from env vars with safe dev defaults and a loud failure if production is misconfigured), automatic Postgres/SQLite switching, static file serving via WhiteNoise, and demo-mode registration gating for the public deployment.
- **Stubbed, structurally correct, needs real credentials**: Africa's Talking (SMS), Smile ID (KYC).
- **Explicitly flagged, not yet done**: webhook signature verification on both the KYC and M-Pesa callbacks (marked with `TODO` in the code); the real-time layer runs on `InMemoryChannelLayer` until a `REDIS_URL` is attached (auto-switches to `channels_redis` the moment one is set — needed the moment more than one server process runs).

---

## Author

**Brian Wamalwa**
Full-Stack Software Engineer | Backend-Focused
[GitHub](https://github.com/Brisoft-ke) · wamalwabrian337@gmail.com

---

## License

This project is under active development and not yet licensed for public use.
