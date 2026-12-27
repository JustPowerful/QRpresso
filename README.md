<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/images/white_qrpresso.png" />
    <img src="assets/images/black_qrpresso.png" alt="QRpresso logo" width="120" />
  </picture>
  <h1>QRpresso</h1>
  <p>Event ticketing for clubs, from sign-up to QR check-in at the door.</p>
</div>

QRpresso lets clubs publish events, manage who is coming and check people in with a phone or laptop camera. Attendees get a PDF ticket with a QR code by email.

<!-- Screenshots: save the images in assets/screenshots, then remove these comment marks.
| Event page | PDF ticket | Check-in |
| --- | --- | --- |
| ![Event page](assets/screenshots/event.png) | ![PDF ticket](assets/screenshots/ticket.png) | ![Check-in scanner](assets/screenshots/check-in.png) |
-->

## Features

**For attendees**

- Discover, search and join clubs
- RSVP to free events, or request a ticket for paid ones
- Receive a PDF ticket with a QR code by email

**For organizers**

- Create free or paid events, with an optional attendee limit
- Review ticket requests and issue the ticket once payment is confirmed
- See who holds a ticket and who has checked in
- Scan tickets in the browser, with clear warnings for tickets that are unknown, already used or for another event

Payments are collected outside the app: an organizer marks a request as paid, and the ticket is then issued.

## How it works

1. An attendee RSVPs to a free event, or an organizer marks their paid request as paid.
2. The server creates the ticket, generates the PDF and emails it.
3. At the door, an organizer scans the QR code, and the server validates the ticket and records the check-in.

## Technical highlights

- **No overselling:** RSVPs and ticket requests take a PostgreSQL advisory lock per event, so simultaneous requests can't pass the attendee limit.
- **One check-in per ticket:** the update only succeeds if the ticket hasn't been used, even if two devices scan it at once.
- **Permissions on the server:** ticket and event management is checked against the user's role in the club.
- **Private image storage:** images live in a private MinIO bucket and are served through the app. Uploads are limited to 5 MB and checked by file signature.
- **End-to-end types:** tRPC, Zod and Prisma share types from the database to the UI.

## Tech stack

| Area | Tools |
| --- | --- |
| App | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| API | tRPC, TanStack Query, Zod |
| Data | PostgreSQL, Prisma 7 |
| Authentication | Better Auth (email and password) |
| Tickets | PDFKit, qrcode, ZXing, Nodemailer |
| Storage and deployment | MinIO, Docker |

## Run it locally

You need Node.js, pnpm and Docker.

```bash
git clone https://github.com/JustPowerful/QRpresso.git
cd QRpresso
pnpm install
cp .example.env .env
```

Edit `.env` before you continue: set `BETTER_AUTH_SECRET` to a long random string and add your SMTP details. Then run:

```bash
docker compose -f dev.compose.yml up -d
pnpm db:migrate
pnpm db:generate
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) and create an account.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Database container settings |
| `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` | Authentication secret and app URL |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `MINIO_ENDPOINT` | Image storage |
| `MINIO_BUCKET` | Optional bucket name, `ai-hub-media` by default |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM` | Mail server for sending tickets |
| `MAIL_USER`, `MAIL_PASSWORD` | Mail login, if your server needs one |
| `MAIL_SECURE` | `true` for implicit TLS, usually on port 465 |

## Project structure

```text
app/          Pages and API routes
components/   Interface components
lib/          Authentication, storage, email and PDF tickets
prisma/       Database schema and migrations
trpc/         API routers for clubs, events and tickets
```

## Author

Built by **Ahmed Amine Doudech**, full-stack developer in Tunisia.

[Portfolio](https://www.doudech.com) · [GitHub](https://github.com/JustPowerful)
