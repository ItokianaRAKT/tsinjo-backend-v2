# Tsinjo — Backend API

REST API built with [NestJS](https://nestjs.com) and PostgreSQL for **Tsinjo**, a food-waste
(anti-gaspillage) platform, consumed by the Web (React) and Mobile (React Native) clients.
Merchants and individuals publish surplus food offers at a discount (or for free), users
reserve them and pick them up in person.

## The platform

Tsinjo connects three roles: **users** who rescue food, **merchants** who clear their
surplus, and **admins** who keep the marketplace trustworthy.

### Browsing & reserving (users)

- Browse a live catalogue of surplus food offers: search by text, filter by category
  (bakery, prepared meals, produce, dairy, meat & fish, dry goods, canned goods, drinks,
  surprise baskets…), quartier, merchant or **free offers only**, and sort by default,
  distance, expiry date (DLC) or price.
- Geolocated search: pass your coordinates and a radius (km) to see only what is around
  you, with real Haversine distances.
- Every offer shows its photos, price, original price and computed discount %, quantity
  left, expiry date (DLC) and pickup deadline. The catalogue self-heals on every read:
  expired offers disappear and no-shows are restocked automatically.
- Reserve one or more units with an estimated pickup time, then collect in person.
  Pickup is confirmed by **both** sides (buyer and seller) before the reservation is
  completed.
- Fairness rules protect everyone: not picking up within 1 hour of the estimated time
  marks a no-show (item restocked, suspension counter incremented), and cancelling too
  often as a buyer or a seller counts against you. Completed reservations reset your
  counter.
- After a completed reservation, leave a 1–5 star review with a comment on the offer or
  the merchant. Other users can like/dislike reviews, and the merchant can post one
  public reply.
- Report an expired/fake product, a scam or a no-show seller, a frequent canceller, or
  inappropriate content — one report per target.

### Selling (merchants & individuals)

- Anyone (`USER` or `MERCHANT`) can publish an offer: title, description, category,
  at least 1 real photo, price in ariary (0 = free giveaway), quantity, address and GPS
  coordinates, DLC and pickup deadline.
- Merchants get a verified shop profile (name, address, quartier, coordinates) and can
  set an original price to advertise a discount %; new offers inherit the shop address
  by default.
- Shop pages accumulate an average rating and review count, updated on every new review.

### Moderation (admins)

- Verify merchant shops and review the report queue (accept/reject with a note).
- Escalating sanctions based on accepted reports: 3 → 7-day suspension, 5 → 14-day
  suspension, 6 → permanent ban. Users can also be blocked manually with a reason.
- Suspend or ban accounts, and view the full user list.

### Accounts

- Registration requires phone verification: a 6-character SMS code (valid 10 minutes)
  delivered by the SMS provider through a webhook. Login works with email **or** phone.
- Deleting an account is a soft delete, and the phone number stays on cooldown for
  60 days after an account deletion or a permanent ban.

## API highlights

- Rotating JWT access/refresh tokens, logout revocation, bcrypt hashing, helmet, CORS
  whitelist, strict rate limiting (100 req/min globally, 5/min on auth routes) and
  global DTO validation (`whitelist` + `forbidNonWhitelisted`).
- Lazy evaluation everywhere instead of cron jobs: catalogue synchronisation and no-show
  detection run on read.
- Paginated catalogue responses (up to 100 items per page).
- Offer images: up to 5 files, 5 MB each, JPEG/PNG/WebP with magic-byte content checks,
  served statically from `/uploads/offers/<uuid>.<ext>`.
- Soft delete and status-based states (`ACTIVE`/`SOLD_OUT`/`EXPIRED`/`SUSPENDED`,
  reservation and report lifecycles) instead of hard deletions.

## Tech stack

| Layer | Choices |
| --- | --- |
| Framework | NestJS 12 (TypeScript strict, OOP) |
| Database | PostgreSQL + Prisma ORM 7 (`prisma/schema.prisma`) |
| Validation & security | `class-validator`, JWT (access + refresh), `bcrypt`, `helmet`, `@nestjs/throttler` |
| Documentation | Swagger (`/api/docs`, non-production only) |
| Tests & lint | Vitest + Supertest, oxlint, Prettier |

## Prerequisites

- Node.js `^20.19`, `^22.12` or `>=24` (Prisma ORM 7)
- PostgreSQL with a dedicated database (e.g. `tsinjo`)

## Quick start

```bash
npm install
cp .env.example .env
# Fill in DATABASE_URL, JWT_ACCESS_SECRET and JWT_REFRESH_SECRET in .env
# (generate secrets with: openssl rand -hex 32)
npx prisma generate
npx prisma migrate dev
npx prisma db seed
npm run start:dev
```

The server listens on `http://localhost:3000` (or the port set by `PORT`).

### Environment variables

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | JWT signing secrets |
| `CORS_ORIGIN` | Comma-separated allowed browser origins (empty = deny third-party origins in production) |
| `SMS_WEBHOOK_SECRET` | Shared secret expected in the `X-Webhook-Secret` header of `POST /auth/verify-phone-webhook` |
| `PORT`, `NODE_ENV` | Optional; `production` disables Swagger and free CORS reflection |
| `OBSERVE_APP_KEY` / `OBSERVE_APP_SECRET` | Optional NestJS Observe telemetry |

## API & frontend integration

- Interactive documentation (Swagger): **http://localhost:3000/api/docs**
- API base URL: `http://localhost:3000/api/v1`
- Login: `POST /api/v1/auth/login` with `{ "identifier": "<email or phone>", "password": "..." }`
- The response contains `accessToken` and `refreshToken`; send
  `Authorization: Bearer <accessToken>` on protected routes.
- Refresh: `POST /api/v1/auth/refresh` with `{ "refreshToken": "..." }` (token rotation).
- Offer image files are served from `/uploads/offers/<uuid>.jpg`.

## Test accounts

Generated by `prisma/seed.ts` with the common password **`Tsinjo@2026`** (verified phones):

| Role | Email | Phone |
| --- | --- | --- |
| Admin | `admin@tsinjo.mg` | `+261320000001` |
| Merchant — Boulangerie Analakely | `boulangerie@tsinjo.mg` | `+261320000002` |
| Merchant — Restaurant Ivandry | `restaurant@tsinjo.mg` | `+261320000003` |
| User | `hery@tsinjo.mg` | `+261320000004` |
| User | `noro@tsinjo.mg` | `+261320000005` |

The seed also creates 2 verified shops and 5 offers (including one free offer without a
merchant), with deadlines computed at seed time.

## Verification

```bash
npm run build   # TypeScript compilation
npm run test    # Unit tests (Vitest)
npm run test:e2e # End-to-end tests
npm run lint    # oxlint
```
