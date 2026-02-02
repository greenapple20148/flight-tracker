# Flight Booking Starter (NestJS + Stripe + Duffel + AWS SQS)

A production-style starter repo for a **real flight booking system** using:
- **NestJS** (monorepo)
- **Stripe** PaymentIntents + verified webhook (raw body)
- **Duffel** for real flight offers/orders
- **AWS SQS** for reliable async jobs (create Duffel order after payment)
- **PostgreSQL + Prisma**

## Structure
- `apps/api`    — REST API (search, bookings, payment, webhook, enqueue jobs)
- `apps/worker` — SQS consumer (process jobs)
- `packages/shared` — shared types/DTOs
- `prisma`      — Prisma schema

## Quick start (local)

### 1) Start Postgres
```bash
docker compose up -d
```

### 2) Configure env
```bash
cp apps/api/.env.example apps/api/.env
cp apps/worker/.env.example apps/worker/.env
```

### 3) Install + migrate
```bash
npm i
npm run prisma:generate
npm run prisma:migrate
```

### 4) Run API + worker (separate terminals)
```bash
npm run start:api
npm run start:worker
```

API: http://localhost:3000  
Health: http://localhost:3000/health

## Stripe webhooks (local)
```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
```
Copy the `whsec_...` into `apps/api/.env` as `STRIPE_WEBHOOK_SECRET`.

## SQS
Create a queue:
```bash
./scripts/create-sqs-queue.sh flight-booking-jobs
```

LocalStack optional:
```bash
docker compose -f docker-compose.localstack.yml up -d
./scripts/create-sqs-queue-localstack.sh flight-booking-jobs
```

## Flow
1) `POST /api/search` → Duffel offer request + offers  
2) `POST /api/bookings` → persist offer + passengers + contact  
3) `POST /api/bookings/:id/pay` → Stripe PaymentIntent  
4) Stripe webhook → enqueue `CREATE_DUFFEL_ORDER`  
5) Worker pulls SQS → creates Duffel order, stores PNR/tickets  
6) On failure after payment → refund (starter does immediate refund)

**Note:** Some Duffel content requires passing `payments` when creating an order. This starter leaves that block commented
so you can switch depending on your Duffel configuration.
