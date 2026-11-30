# Superman Car Wash — Management System

A full-stack web application that runs a car wash business end to end: public website, online booking, service orders, cash register, inventory, bills, financial reports and customer win-back.

Built by [Yuri Peixoto de Souza](https://github.com/YuriiSouza) at **Pumock** for Superman Lava a Jato, a car wash in Anápolis, Brazil. The user interface is in Brazilian Portuguese.

**Stack:** TypeScript · Next.js · React · Tailwind CSS · NestJS · Prisma · PostgreSQL · Docker · GitHub Actions

---

## The problem it solves

Small car washes often run on paper notes. That makes everyday questions hard to answer:

| Question | What the system does |
|---|---|
| Does the cash drawer match today's sales? | Daily cash sessions with expected vs. counted balance |
| Did the business actually make a profit? | Monthly profit and loss report, including cost of supplies |
| Which bills are due soon? | Bills with due dates, status and money set aside for them |
| Are we running out of supplies? | Stock counts, minimum levels and run-out forecasts |
| Which customers stopped coming? | A win-back queue with ready-to-send WhatsApp messages |

---

## Features

### Public website
- Landing page with services, location and contact details, editable from the admin panel
- Online booking: choose a service, pick an available time slot and confirm

### Operations
- **Service orders** with status tracking, split payments, and a scheduled date and time
- **Flexible order flow:** pick the service first. The app asks for a vehicle only when the service category requires one, so the business can also take items such as rugs
- **Customers and vehicles** with search by name, phone or license plate, plus visit history
- **Schedule** to confirm, complete or cancel online bookings

### Finance
- **Cash register:** separate physical and digital balances, carried over as the suggested opening values for the next session
- **Cash outflows:** pay a bill, reserve money for a bill, buy supplies (which also updates stock) or record a general expense
- **Accounts payable** with recurring flags and partial reserves
- **Profit and loss report** over 3, 6 or 12 months
- **Inventory** based on periodic stock counts. Cost of goods used is calculated as *opening stock + purchases − closing stock*, so staff never have to measure how much product each wash used

### Customer retention
- **Win-back queue** for customers who have not visited in 15, 30 or 45 days, with a customizable message template and contact history
- **Customer segments** such as VIP, regular and at risk of churning

### Administration
- Dashboard with revenue trends, popular services, peak-hours heatmap and alerts
- Service catalog with user-defined categories
- User management with three roles
- Light and dark themes, with a responsive layout for phones

---

## User roles

The web app adapts its menu and page access to the signed-in role.

| Role | Main use | Landing page after login |
|---|---|---|
| `ADMIN` | Full management, including reports and settings | Dashboard |
| `CAIXA` (cashier) | Front desk and daily cash register | Cash register |
| `OPERADOR` (operator) | Customers, service orders and schedule | Service orders |

---

## Architecture

```
┌──────────────────────┐   REST + JWT    ┌──────────────────────┐          ┌────────────┐
│  Next.js (App Router)│ ──────────────► │      NestJS API      │ ───────► │ PostgreSQL │
│  Website + admin app │                 │  Feature modules     │  Prisma  │            │
│  NextAuth, SWR       │                 │  Swagger, caching    │          │            │
└──────────────────────┘                 └──────────────────────┘          └────────────┘
```

Technical highlights:
- **Modular backend:** one NestJS module per business area. Several modules separate use cases, repositories and controllers
- **Authentication:** short-lived JWT access tokens with refresh tokens, and bcrypt password hashing
- **Validation:** request DTOs checked with `class-validator`
- **Performance:** server-side in-memory caching, SWR on the client, paginated customer search and database indexes
- **Data modeling:** versioned Prisma migrations, with transactions for multi-step operations such as cash outflows and stock counts
- **Continuous integration:** GitHub Actions runs linting, format checks, builds, unit tests and a frontend type check

---

## Getting started

### Requirements
- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YuriiSouza/superman-lavajato.git
cd superman-lavajato
```

### 2. Create the environment files

**`.env`**
```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=lavajato
BACKEND_PORT=3001
FRONTEND_PORT=3000
```

**`backend/.env`**
```env
NODE_ENV=development
PORT=3001
FRONTEND_URL=http://localhost:3000
CORS_ORIGINS=
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/lavajato
DIRECT_URL=postgresql://postgres:postgres@postgres:5432/lavajato
JWT_ACCESS_SECRET=replace-with-a-long-random-string
JWT_REFRESH_SECRET=replace-with-another-long-random-string
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d
```

**`frontend/.env`**
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
API_INTERNAL_URL=http://backend:3001
NEXTAUTH_SECRET=replace-with-a-long-random-string
NEXTAUTH_URL=http://localhost:3000
```

To generate a secret:

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

These values are for local development only. The `.env.exemplo` files show the setup for a hosted environment.

### 3. Start the application

```bash
docker compose -f docker-compose.dev.yml up --build
```

### 4. Set up the database

In a second terminal, apply the migrations:

```bash
docker compose -f docker-compose.dev.yml exec backend npx prisma migrate deploy
```

Then load the sample data:

```bash
docker compose -f docker-compose.dev.yml exec backend npm run db:seed
```

> **Warning:** the seed script deletes and recreates sample records. Run it only against a local database.

The seed creates one demo account for each role. Their credentials are defined in [`backend/prisma/seed.ts`](backend/prisma/seed.ts) and are meant for local use only.

### 5. Open it

| What | URL |
|---|---|
| Public website | http://localhost:3000 |
| Admin login | http://localhost:3000/login |
| API documentation (Swagger) | http://localhost:3001/docs |
| API health check | http://localhost:3001/health |

---

## A typical day

1. **Open the cash register** and confirm the physical and digital balances.
2. **Create service orders** as customers arrive.
3. **Update each order's status** and record the payment.
4. **Record cash outflows** such as bills, supply purchases and expenses.
5. **Count the stock** to keep inventory and costs accurate.
6. **Close the register** and compare the expected cash with the counted cash.

Managers can then check the dashboard, review the profit and loss report and contact customers in the win-back queue.

A screen-by-screen training guide (in Portuguese) is available in [`docs/treinamento-telas.md`](docs/treinamento-telas.md).

---

## Development

Run these inside the backend container by prefixing them with `docker compose -f docker-compose.dev.yml exec backend`:

| Command | Description |
|---|---|
| `npm test` | Unit tests (Jest) |
| `npm run lint` | ESLint |
| `npm run format:check` | Prettier check |
| `npm run build` | Production build |
| `npm run db:migrate` | Create and apply a migration during development |

## Project structure

```
.
├── backend/
│   ├── prisma/            # Database schema, migrations and seed data
│   └── src/modules/       # auth, clients, vehicles, services, service-orders,
│                          # cash, bills, stock, financial, dashboard,
│                          # segments, reactivation, appointments, users, settings
├── frontend/
│   └── src/
│       ├── app/(site)/    # Public website and online booking
│       ├── app/(crm)/     # Admin application
│       ├── app/login/     # Sign-in
│       ├── components/    # Shared and admin UI components
│       └── lib/           # API client, hooks and configuration
├── docs/                  # Training guide
├── .github/workflows/     # CI and Docker image publishing
└── docker-compose.dev.yml # Local development environment
```

---

## Author

**Yuri Peixoto de Souza** · [GitHub](https://github.com/YuriiSouza)
