# Rentkar-Senior-Developer-Assignment
# Rentkar Booking & Partner Verification System

A comprehensive booking and partner management system built with Next.js, MongoDB, Redis, and Docker.

## Features

- **Partner Assignment**: Automatically assign nearest available partner to bookings
- **Concurrency Safety**: Redis-based locking prevents double assignments/confirmations
- **Document Review**: Admin interface for reviewing booking documents
- **Real-time GPS Tracking**: Partner location updates with rate limiting
- **Redis Pub/Sub**: Real-time notifications for booking confirmations

## Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with geospatial queries
- **Cache & Messaging**: Redis (locks, rate limiting, pub/sub)
- **Containerization**: Docker & Docker Compose

## Setup Instructions

1. **Clone and Setup**
   ```bash
   git clone <repository>
   cd rentkar-booking-system
   npm install
   docker-compose up --build
   node scripts/seed.js
   node scripts/seed.js
   Access Application
Open http://localhost:3000

API Endpoints
Bookings
POST /api/bookings/[id]/assign-partner - Assign partner to booking

POST /api/admin/bookings/[id]/confirm - Confirm booking

Partners
POST /api/partners/[id]/gps - Update partner GPS location

GET /api/partners - Get all partners

Admin
POST /api/admin/bookings/[id]/review - Review booking documents

Concurrency Safety
The system uses Redis locks to ensure:

Only one admin can assign a partner to a booking

Only one admin can confirm a booking

Document reviews are processed sequentially

Rate Limiting
Partner GPS updates are limited to 6 requests per minute per partner using Redis counters.

Real-time Features
Booking confirmation events published via Redis pub/sub

Partner location updates broadcast in real-time

Admin dashboard shows live partner movements

Architecture Decisions
Redis Locks: Chosen over MongoDB transactions for better performance in high-concurrency scenarios

Haversine Formula: Used for distance calculations between coordinates

Rate Limiting: Implemented at API level using Redis counters

Pub/Sub: Used for real-time notifications without WebSocket complexity in MVP

text
## Running the Application

1. **Start the application:**
   ```bash
   docker-compose up --build
Seed the database:

bash
node scripts/seed.js
