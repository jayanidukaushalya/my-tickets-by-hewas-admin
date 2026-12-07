# M-Tickets by Hewas Admin

The web dashboard and REST API behind [M-Tickets by Hewas](https://github.com/jayanidukaushalya/my-tickets-by-hewas-app), an event ticketing platform. Admins schedule events and track ticket sales from the dashboard. The Android app uses the API to list events, sell tickets through PayHere and validate tickets at the door.

## Features

**Dashboard**
- Schedule events with a multi-step form: details, dates, time slots, ticket types, venue location on Google Maps and event images
- Edit events, see tickets sold, available and used, plus revenue, and jump to each event's purchases
- Expired events are listed last and become read-only
- Browse and filter purchases by event and date, and view customers
- Admin sign-in with Better Auth

**API for the Android app**
- Public event listing and event details, with expired events hidden
- Customer accounts linked to Firebase Authentication
- Ticket reservation with time-slot availability checks and row locks to prevent overselling
- Purchase confirmation only after PayHere confirms the payment amount and currency
- Confirmation emails with one QR code per ticket
- Ticket validation for staff that rejects tickets for other events and tickets already used

## Tech stack

- TypeScript, React 19, TanStack Start, TanStack Router and TanStack Query
- PostgreSQL on Neon with Drizzle ORM
- Better Auth for admins, Firebase ID tokens (verified with `jose`) for customers
- Tailwind CSS and shadcn/ui
- Cloudflare R2 for event images
- PayHere for payments, Resend and React Email for emails
- Google Maps JavaScript API
- Firebase App Hosting for deployment

## API

All routes are under `/api`.

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `GET` | `/events` | None | List upcoming events |
| `GET` | `/events/:eventId` | None | Event details with dates, slots and tickets |
| `POST` | `/customers` | None | Create a customer profile |
| `PUT` | `/customers/link` | Firebase | Link a Firebase account to a customer |
| `GET`, `PATCH` | `/customers/me` | Firebase | Read or update the signed-in customer |
| `POST` | `/tickets/purchase/reserve` | Firebase or guest | Reserve tickets and get PayHere payment details |
| `POST` | `/tickets/purchase/confirm` | None | Confirm a reservation once PayHere verifies the payment |
| `GET` | `/tickets/purchase` | Firebase | List the customer's tickets |
| `GET` | `/admin/events/:eventId/stats` | Admin | Ticket stats for an event |
| `GET` | `/admin/tickets/validate/:ticketId` | Admin | Validate a ticket and mark it used |
| `GET`, `POST` | `/auth/*` | | Better Auth endpoints |

Firebase and admin routes expect an `Authorization: Bearer <token>` header.

## Project structure

```
src/
├── components/     Dashboard UI, event schedule form, maps, shadcn/ui components
├── configs/        Environment variable parsing
├── database/       Drizzle schema, database client and admin seed script
├── integrations/   Better Auth, Firebase, Cloudflare R2, Google Maps, PayHere, Resend
├── lib/            Event status and Sri Lanka time helpers
├── routes/         Dashboard pages and API routes (file-based routing)
└── server/
    ├── actions/    Server functions used by the dashboard
    └── api/        API auth, CORS, handler and response helpers
drizzle/            SQL migrations
```

## Getting started

### Requirements

- Node.js 22 or newer
- pnpm
- A PostgreSQL database (for example on Neon)
- Accounts for Firebase, Cloudflare R2, PayHere (sandbox works), Resend and Google Maps

### Setup

```bash
pnpm install
cp .env.example .env
```

Fill in `.env`:

| Variable | Purpose |
|---|---|
| `APP_ENV` | Environment name, such as `development` or `production` |
| `DATABASE_URL` | PostgreSQL connection string |
| `BETTER_AUTH_SECRET` | Random secret for signing admin sessions |
| `SITE_URL` | Public URL of the dashboard |
| `FIREBASE_PROJECT_ID` | Firebase project used by the Android app |
| `VITE_GOOGLE_MAPS_API_KEY`, `VITE_GOOGLE_MAPS_MAP_ID` | Google Maps for the location picker |
| `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_R2_ACCESS_KEY_ID`, `CLOUDFLARE_R2_SECRET_ACCESS_KEY`, `CLOUDFLARE_R2_BUCKET_NAME`, `CLOUDFLARE_R2_PUBLIC_URL` | Event image storage |
| `PAYHERE_MERCHANT_ID`, `PAYHERE_MERCHANT_SECRET`, `PAYHERE_APP_ID`, `PAYHERE_APP_SECRET` | PayHere checkout and payment verification |
| `PAYHERE_SANDBOX` | `true` to use the PayHere sandbox |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Confirmation emails |

Set up the database and create the admin user:

```bash
pnpm db:migrate
pnpm db:seed
```

The seed script creates the admin account defined in `src/database/seed.ts`. Change its password before using it anywhere public.

### Run

```bash
pnpm dev
```

The dashboard runs at http://localhost:3000. The Android emulator reaches the API at `http://10.0.2.2:3000/api/`.

### Scripts

| Command | Purpose |
|---|---|
| `pnpm dev` | Start the dev server on port 3000 |
| `pnpm build` | Production build |
| `pnpm start` | Run the production build |
| `pnpm test` | Run tests with Vitest |
| `pnpm lint`, `pnpm typecheck` | ESLint and TypeScript checks |
| `pnpm db:generate` | Generate a migration from schema changes |
| `pnpm db:migrate` | Apply migrations |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm db:seed` | Create the admin user |

## Deployment

The app deploys to Firebase App Hosting using `apphosting.yaml`. Secrets come from Google Cloud Secret Manager and plain values are set in the same file.

## About

Built as the backend and admin dashboard for a university project in the Handheld Device Programming II (Android) module.
