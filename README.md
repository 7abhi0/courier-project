# 🚚 Smart Courier Management System

A production-ready, full-stack courier management platform with **real-time GPS tracking**, **automated GST billing**, **role-based access control**, and **comprehensive analytics**.

---

## 📋 Table of Contents

- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [Quick Start (Docker)](#-quick-start-docker)
- [Manual Setup](#-manual-setup)
- [API Reference](#-api-reference)
- [WebSocket Events](#-websocket-events)
- [Environment Variables](#-environment-variables)
- [Database Schema](#-database-schema)
- [Roles & Permissions](#-roles--permissions)

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Nginx (Port 80)                      │
│               Reverse Proxy + Load Balancer              │
└────────────────┬───────────────────┬────────────────────┘
                 │                   │
        ┌────────▼───────┐  ┌────────▼────────┐
        │  Next.js :3000 │  │  NestJS API :4000│
        │  (App Router)  │  │  (REST + WS)     │
        └────────────────┘  └────────┬─────────┘
                                     │
                        ┌────────────┼────────────┐
                        │            │            │
               ┌────────▼──┐  ┌─────▼────┐  ┌───▼──────┐
               │ PostgreSQL│  │  Redis   │  │ Socket.io│
               │ (Prisma)  │  │ (Cache + │  │ (WS Hub) │
               │           │  │ Tracking)│  │          │
               └───────────┘  └──────────┘  └──────────┘
```

---

## 🛠 Tech Stack

| Layer       | Technology                                     |
|-------------|------------------------------------------------|
| Frontend    | Next.js 14 (App Router), TailwindCSS, Shadcn   |
| Backend     | NestJS 10, Node.js 20                          |
| Database    | PostgreSQL 16 + Prisma ORM                     |
| Cache       | Redis 7 (live tracking + session caching)      |
| Realtime    | Socket.io (WebSockets over namespace)          |
| Auth        | JWT (access + refresh tokens) + Passport.js    |
| Charts      | Recharts                                       |
| Maps        | Leaflet + OpenStreetMap                        |
| PDF         | PDFKit (invoice generation)                    |
| Email       | Nodemailer (SMTP)                              |
| Deployment  | Docker + Docker Compose + Nginx                |

---

## ✨ Features

### 🔐 Authentication & RBAC
- JWT access tokens (15 min) + refresh tokens (7 days)
- Three roles: **Admin**, **Staff (Agent)**, **Customer**
- Route guards on both frontend and backend
- Automatic token refresh on 401

### 📦 Parcel Management
- Multi-step booking form with live cost preview
- Full lifecycle: `Booked → Picked → In Transit → Out for Delivery → Delivered`
- Status transition validation (prevents invalid jumps)
- Agent assignment by Admin
- Auto-generated tracking number (format: `SCMXXX...`)
- Status history timeline

### 🗺 Live Tracking
- WebSocket namespace `/tracking` via Socket.io
- Agents broadcast GPS position from the browser using Geolocation API
- Latest location stored in **Redis** (TTL: 24h) for instant reads
- Full history persisted to **PostgreSQL**
- Leaflet map with custom delivery pin marker
- Clients subscribe to per-parcel rooms (`parcel:{id}`)

### 💰 Billing & GST
- Auto-calculated on parcel creation:
  - Base charge: ₹50
  - Weight charge: ₹20/kg
  - Distance charge: ₹5/km (estimated)
  - **GST: 18%** applied on subtotal
- PDF invoice generation (PDFKit) with full breakdown
- Payment status tracking
- Invoice download endpoint

### 📊 Analytics (Admin)
- Dashboard KPIs: total parcels, active, revenue, success rate
- Revenue chart (daily/monthly) with GST line
- Parcel volume trends bar chart
- Status distribution pie chart
- Top delivery cities bar ranking
- Agent performance table with success rates
- Customer growth line chart

### 🔔 Notifications
- In-app notification center with unread badge
- Email notifications via SMTP on every status change
- Mark individual / all as read

---

## 📂 Project Structure

```
smart-courier/
├── backend/                        # NestJS Application
│   ├── prisma/
│   │   ├── schema.prisma           # Database models
│   │   └── seed.ts                 # Demo data seeder
│   ├── src/
│   │   ├── app.module.ts
│   │   ├── main.ts
│   │   ├── config/
│   │   │   ├── app.config.ts       # Typed config
│   │   │   └── redis.module.ts     # Global Redis provider
│   │   ├── prisma/
│   │   │   ├── prisma.service.ts
│   │   │   └── prisma.module.ts
│   │   ├── common/
│   │   │   ├── guards/
│   │   │   │   ├── jwt-auth.guard.ts
│   │   │   │   └── roles.guard.ts
│   │   │   ├── decorators/
│   │   │   │   ├── current-user.decorator.ts
│   │   │   │   ├── public.decorator.ts
│   │   │   │   └── roles.decorator.ts
│   │   │   ├── filters/
│   │   │   │   └── all-exceptions.filter.ts
│   │   │   └── interceptors/
│   │   │       ├── transform.interceptor.ts
│   │   │       └── logging.interceptor.ts
│   │   └── modules/
│   │       ├── auth/               # JWT auth, login, register, refresh
│   │       ├── users/              # User CRUD, agent listing
│   │       ├── parcels/            # Parcel lifecycle management
│   │       ├── tracking/           # WebSocket gateway + Redis
│   │       ├── billing/            # GST calc + PDF invoices
│   │       ├── analytics/          # Reports and dashboards
│   │       └── notifications/      # Email + in-app alerts
│   ├── Dockerfile
│   ├── .env.example
│   └── package.json
│
├── frontend/                       # Next.js 14 Application
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx          # Root layout
│   │   │   ├── page.tsx            # Redirect → /dashboard
│   │   │   ├── login/page.tsx      # Login page
│   │   │   ├── register/page.tsx   # Registration page
│   │   │   └── dashboard/
│   │   │       ├── layout.tsx      # Sidebar + header shell
│   │   │       ├── page.tsx        # Dashboard KPIs + charts
│   │   │       ├── booking/        # Multi-step booking form
│   │   │       ├── parcels/        # List + detail view
│   │   │       ├── tracking/       # Live map tracking
│   │   │       ├── billing/        # Invoice management
│   │   │       ├── analytics/      # Full analytics suite
│   │   │       └── notifications/  # Notification center
│   │   ├── components/
│   │   │   ├── providers/          # ThemeProvider
│   │   │   └── tracking/           # Leaflet MapView
│   │   ├── hooks/
│   │   │   └── use-tracking.ts     # Socket.io tracking hooks
│   │   ├── lib/
│   │   │   ├── api.ts              # Axios client + interceptors
│   │   │   └── utils.ts            # Formatting helpers
│   │   ├── store/
│   │   │   └── auth.store.ts       # Zustand auth store
│   │   └── types/
│   │       └── index.ts            # TypeScript interfaces
│   ├── Dockerfile
│   ├── .env.local
│   └── package.json
│
├── docker/
│   ├── nginx/nginx.conf            # Reverse proxy config
│   └── postgres/init.sql           # DB init script
├── docker-compose.yml
└── README.md
```

---

## 🚀 Quick Start (Docker)

### Prerequisites
- Docker ≥ 24.0
- Docker Compose ≥ 2.20

### 1. Clone & configure

```bash
git clone https://github.com/your-org/smart-courier.git
cd smart-courier

# Copy backend env
cp backend/.env.example backend/.env
# Edit backend/.env and set SMTP credentials if needed
```

### 2. Start all services

```bash
docker compose up -d
```

This starts:
- **PostgreSQL** on port `5432`
- **Redis** on port `6379`
- **NestJS API** on port `4000`
- **Next.js** on port `3000`

### 3. Run migrations & seed

```bash
# Migrations run automatically via docker-compose command
# To seed demo data:
docker compose exec backend npx ts-node prisma/seed.ts
```

### 4. Open the app

| Service         | URL                                  |
|----------------|---------------------------------------|
| Frontend        | http://localhost:3000                |
| API             | http://localhost:4000/api/v1         |
| Swagger Docs    | http://localhost:4000/api/docs       |

### Demo Accounts

| Role     | Email                        | Password      |
|----------|------------------------------|---------------|
| Admin    | admin@smartcourier.com       | Admin@123     |
| Agent    | rahul@smartcourier.com       | Staff@123     |
| Customer | amit@example.com             | Customer@123  |

---

## 🔧 Manual Setup

### Backend

```bash
cd backend

# Install dependencies
npm install

# Copy and configure environment
cp .env.example .env

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev --name init

# Seed demo data
npx ts-node prisma/seed.ts

# Start dev server
npm run start:dev
```

### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start dev server
npm run dev
```

Make sure PostgreSQL and Redis are running locally before starting the backend.

---

## 📡 API Reference

### Authentication

| Method | Endpoint            | Description              | Auth     |
|--------|---------------------|--------------------------|----------|
| POST   | `/auth/register`    | Register new user        | Public   |
| POST   | `/auth/login`       | Login (returns JWT)      | Public   |
| POST   | `/auth/refresh`     | Refresh access token     | Public   |
| POST   | `/auth/logout`      | Invalidate refresh token | JWT      |
| GET    | `/auth/me`          | Get current user         | JWT      |

### Parcels

| Method | Endpoint                   | Description                 | Roles              |
|--------|----------------------------|-----------------------------|---------------------|
| POST   | `/parcels`                 | Create parcel               | Admin, Customer     |
| GET    | `/parcels`                 | List parcels (role-filtered)| All                 |
| GET    | `/parcels/:id`             | Get parcel detail           | All (own only)      |
| GET    | `/parcels/track/:number`   | Public tracking lookup      | JWT                 |
| PUT    | `/parcels/:id/status`      | Update parcel status        | Admin, Staff        |
| PUT    | `/parcels/:id/assign`      | Assign delivery agent       | Admin               |

### Tracking

| Method | Endpoint                        | Description              | Roles |
|--------|---------------------------------|--------------------------|-------|
| POST   | `/tracking/update`              | Push GPS location        | Staff |
| GET    | `/tracking/:parcelId`           | Get tracking history     | JWT   |
| GET    | `/tracking/:parcelId/latest`    | Get last known location  | JWT   |
| GET    | `/tracking/number/:trackingNum` | Track by number          | JWT   |

### Billing

| Method | Endpoint                        | Description            | Roles          |
|--------|---------------------------------|------------------------|----------------|
| GET    | `/billing`                      | List all invoices      | Admin          |
| GET    | `/billing/parcel/:parcelId`     | Get parcel billing     | JWT            |
| GET    | `/billing/invoice/:parcelId/pdf`| Download PDF invoice   | JWT            |
| POST   | `/billing/parcel/:parcelId/pay` | Mark as paid           | Admin, Customer|

### Analytics (Admin only)

| Method | Endpoint                       | Description              |
|--------|--------------------------------|--------------------------|
| GET    | `/analytics/dashboard`         | KPI summary              |
| GET    | `/analytics/revenue`           | Revenue by day/month     |
| GET    | `/analytics/parcel-trends`     | Volume over time         |
| GET    | `/analytics/top-areas`         | Top delivery cities      |
| GET    | `/analytics/status-breakdown`  | Status distribution      |
| GET    | `/analytics/agent-performance` | Agent success rates      |
| GET    | `/analytics/customer-growth`   | New user registrations   |

---

## 📡 WebSocket Events

**Namespace:** `/tracking`

### Client → Server

| Event                | Payload                                         | Description                  |
|----------------------|-------------------------------------------------|------------------------------|
| `join-parcel-room`   | `{ parcelId, userId }`                          | Subscribe to parcel updates  |
| `leave-parcel-room`  | `{ parcelId }`                                  | Unsubscribe                  |
| `update-location`    | `{ parcelId, latitude, longitude, address?, agentId }` | Push GPS location   |

### Server → Client

| Event             | Payload                                          | Description              |
|-------------------|--------------------------------------------------|--------------------------|
| `room-joined`     | `{ room, parcelId }`                             | Confirm subscription     |
| `location-update` | `{ parcelId, latitude, longitude, address?, timestamp, agentId? }` | New location |
| `status-update`   | `{ parcelId, status }`                           | Status changed           |
| `error`           | `{ message }`                                    | Error notification       |

### Example (JavaScript client)

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:4000/tracking');

socket.on('connect', () => {
  socket.emit('join-parcel-room', { parcelId: 'abc123', userId: 'user456' });
});

socket.on('location-update', (data) => {
  console.log('New location:', data.latitude, data.longitude);
  // Update map marker
});

socket.on('status-update', ({ status }) => {
  console.log('Status changed to:', status);
});
```

---

## 🌍 Environment Variables

### Backend (`backend/.env`)

```env
# App
PORT=4000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/smart_courier_db

# Redis
REDIS_URL=redis://localhost:6379

# JWT (use strong random secrets in production)
JWT_SECRET=<min-32-char-random-string>
JWT_REFRESH_SECRET=<min-32-char-random-string>
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# SMTP (Gmail example)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=noreply@smartcourier.com

# Billing rates (INR)
GST_RATE=18
BASE_RATE=50
WEIGHT_RATE=20
DISTANCE_RATE=5
```

### Frontend (`frontend/.env.local`)

```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_WS_URL=http://localhost:4000
```

---

## 🗃 Database Schema

```
users
  id · name · email · phone · password · role · isActive · refreshToken

parcels
  id · trackingNumber · senderId · receiverId · agentId · status
  weight · dimensions · description
  pickupAddress · pickupCity · pickupPincode
  deliveryAddress · deliveryCity · deliveryPincode
  estimatedDelivery · deliveredAt · specialInstructions

tracking_logs
  id · parcelId · latitude · longitude · address · timestamp

parcel_status_history
  id · parcelId · status · note · updatedBy · timestamp

billings
  id · parcelId · baseAmount · weightCharge · distanceCharge
  gstRate · gstAmount · totalAmount
  isPaid · paidAt · invoiceNumber · paymentMethod

notifications
  id · userId · parcelId · type · subject · message · isRead · sentAt
```

---

## 👤 Roles & Permissions

| Feature                  | Admin | Staff | Customer |
|--------------------------|:-----:|:-----:|:--------:|
| View all parcels         | ✅    | ❌    | ❌       |
| View own parcels         | ✅    | ✅    | ✅       |
| Create parcel            | ✅    | ❌    | ✅       |
| Update parcel status     | ✅    | ✅    | ❌       |
| Assign delivery agent    | ✅    | ❌    | ❌       |
| Push GPS location        | ✅    | ✅    | ❌       |
| View analytics           | ✅    | ❌    | ❌       |
| Download invoice PDF     | ✅    | ❌    | ✅       |
| Mark invoice paid        | ✅    | ❌    | ✅       |
| View all users           | ✅    | ❌    | ❌       |

---

## 🔒 Security Considerations

- JWT secrets must be strong random strings (≥32 chars) in production
- Refresh tokens are hashed with bcrypt before storage
- All routes protected by `JwtAuthGuard` by default; use `@Public()` to opt out
- Rate limiting: 100 requests per minute per IP (via `@nestjs/throttler`)
- HTTP security headers via `helmet`
- Response compression via `compression`
- Input validation via `class-validator` DTOs with `whitelist: true`
- Role-based access via `RolesGuard` + `@Roles()` decorator

---

## 🚀 Production Deployment

```bash
# Build production images
docker compose -f docker-compose.yml --profile production up -d --build

# Or build individually
docker build -t scm-backend --target production ./backend
docker build -t scm-frontend --target production ./frontend \
  --build-arg NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api/v1 \
  --build-arg NEXT_PUBLIC_WS_URL=https://api.yourdomain.com
```

### Checklist for production:
- [ ] Change all JWT secrets
- [ ] Set `NODE_ENV=production`
- [ ] Configure real SMTP credentials
- [ ] Use managed PostgreSQL (e.g., Supabase, RDS)
- [ ] Use managed Redis (e.g., Upstash, ElastiCache)
- [ ] Set up SSL/TLS on Nginx
- [ ] Configure `FRONTEND_URL` in backend for CORS
- [ ] Enable Next.js `output: 'standalone'` in `next.config.js`

---

## 📄 License

MIT © Smart Courier Management System
