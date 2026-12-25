# Eventio – Find Events with Ease

**In simple words:** Eventio is a website where people can discover events happening around them and book tickets online — and where event organisers (hosts) can publish their events and sell those tickets. Think of it as a small BookMyShow/Eventbrite built from scratch.

## The problem it solves

College fests, workshops, meetups and local events are usually announced through posters and WhatsApp forwards. Finding an event, checking its details, and booking a seat means messaging organisers and paying informally — with no proper ticket, no record, and no easy way for organisers to track who is coming.

Eventio puts the whole flow in one place: **discover → view details → book and pay → get your ticket**, while hosts manage everything from their side.

## What a visitor can do

- Browse upcoming events with full details — date, time, location, description and banner
- Search and filter events to find the right one quickly
- See event locations on a map (Google Maps / Leaflet)
- Register and log in securely, including **Google sign-in**
- Book tickets and pay online through **Stripe**
- Manage bookings, cancel tickets, and get status updates
- Like events and get recommendations

## What a host can do

- Create and publish events (premium hosts) with banners, timings, location and descriptions
- Track ticket bookings and see how the event is performing (charts with Recharts)
- Manage attendees instead of maintaining manual lists

## What an admin can do

- Manage users, events, and reported issues from an admin panel

## How it is built

Eventio is a **MERN stack** application — MongoDB, Express.js, React.js, Node.js — split into a frontend and a backend that talk through REST APIs.

| Part | Technology | What it does |
| --- | --- | --- |
| Frontend (`client/`) | React (Vite), Tailwind CSS, Material UI, Framer Motion | Event browsing, booking flow, dashboards |
| Payments | Stripe | Secure online ticket payment |
| Maps | Google Maps API, Leaflet | Showing event locations |
| Auth | JWT + Google OAuth | Login for visitors and hosts |
| Backend (`api/`) | Node.js, Express, MongoDB (Mongoose), Multer, bcrypt | APIs, ticket/booking logic, banner uploads, password hashing |

## Project structure

```text
eventio---find-events-with-ease/
├── client/   # React frontend (Vite + Tailwind CSS)
│   └── src/  # Pages and components
└── api/      # Express backend
    ├── routes/     # API endpoints
    ├── models/     # MongoDB models (users, events, bookings)
    └── middleware/ # Auth and request handling
```

## Run it locally

```bash
# Backend
cd api
npm install
node --watch index.js

# Frontend (in a second terminal)
cd client
npm install
npm run dev
```

You will need MongoDB and a `.env` file in `api/` with your database connection, JWT secret, Stripe keys, and Google OAuth credentials.

## What I built

A complete event platform end to end: event discovery with search and categories, visitor and host accounts, Google authentication, ticket booking with Stripe payments, booking management and cancellation, host event management with performance tracking, and an admin panel.
