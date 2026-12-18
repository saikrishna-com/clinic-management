# Doctor Appointment Booking

## Status
Approved by the user on 2026-12-08.

## Stack
- Frontend: React and TypeScript
- Backend: Express and TypeScript
- Local persistence: in-memory repositories so the application can run without a database
- PostgreSQL: provide `.env.example` and an unconnected sample connection module for the database team

## Features
- Responsive blue-and-white interface with accessible forms and navigation
- Email/password sign-up, login, and logout
- Secure password hashing, protected API routes, and ownership checks for appointments
- Doctor directory with filters for General Medicine, Cardiology, Dermatology, Pediatrics, and Orthopedics
- Doctor profiles with photos, qualifications, experience, and available time slots
- Booking with date/time validation, double-booking prevention, confirmation, appointment listing, and cancellation
- Sample doctors provided as application fixture data, not SQL seed data

## Database boundary
Do not implement a database, schema, migrations, or SQL seed data. The local API uses in-memory repositories; data does not persist after server restart. Provide PostgreSQL connection configuration as an integration example only. Database operations and production persistence remain for the database team to implement.

## Local development and validation
Document prerequisites, environment setup, install/run commands, and tests. Add focused tests for authentication/authorization, appointment ownership, validation, and preventing duplicate bookings.
