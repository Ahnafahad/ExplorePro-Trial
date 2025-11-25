# ExplorePro - Developer Specification Document
**Version:** 1.0  
**Last Updated:** November 26, 2025  
**Product Owner:** Ahnaf Ahad  
**Target Launch:** Web Prototype by November 23, 2025

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Technology Stack](#technology-stack)
4. [Database Schema](#database-schema)
5. [API Specifications](#api-specifications)
6. [Feature Implementation Details](#feature-implementation-details)
7. [Authentication & Security](#authentication--security)
8. [Payment Integration](#payment-integration)
9. [GPS & Location Services](#gps--location-services)
10. [Audio Tour System](#audio-tour-system)
11. [Real-time Features](#real-time-features)
12. [Admin Panel](#admin-panel)
13. [Development Phases](#development-phases)
14. [Testing Requirements](#testing-requirements)
15. [Deployment Strategy](#deployment-strategy)

---

## Executive Summary

### Product Overview
ExplorePro is an Uber-like marketplace platform connecting tourists with local tour guides through instant and scheduled bookings. The platform features real-time GPS tracking, multilingual audio tours, and a three-tier guide categorization system.

### Key Differentiators
- **Audio Tour Integration**: GPS-triggered multilingual audio guides for punting, walking, and museum tours
- **Three Guide Categories**: Student Guides, Local Guides, and Coffee Chat hosts
- **Cambridge-First Approach**: Initially focused on Cambridge market with Herman's punting/walking tour business
- **Flexible Duration**: Tours from 30 minutes to multi-day experiences
- **Real-time GPS Tracking**: Live location updates during active tours

### Technical Priorities
1. **Phase 1 (Week 1-2)**: Web prototype with core booking flow, payment, and basic GPS
2. **Phase 2 (Month 1-2)**: Audio tour system with GPS triggers, full tracking implementation
3. **Phase 3 (Month 3-6)**: Mobile apps (React Native), advanced features, scale to Oxford

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend Layer                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   React.js Web App (Responsive Mobile-First)         │  │
│  │   - Tourist Interface                                 │  │
│  │   - Guide Interface                                   │  │
│  │   - Admin Dashboard                                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS/WSS
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway Layer                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   Node.js/Express API Server                         │  │
│  │   - RESTful API Endpoints                            │  │
│  │   - WebSocket Server (Socket.io)                     │  │
│  │   - Authentication Middleware                        │  │
│  │   - Rate Limiting & Validation                       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
                    ▼               ▼
┌─────────────────────────┐  ┌──────────────────────────┐
│   Business Logic Layer  │  │  Real-time Services      │
│  - Booking Management   │  │  - GPS Tracking          │
│  - Payment Processing   │  │  - In-app Messaging      │
│  - User Management      │  │  - Location Updates      │
│  - Tour Management      │  │  - Notifications         │
│  - Review System        │  │                          │
│  - Audio Tour Service   │  │                          │
└─────────────────────────┘  └──────────────────────────┘
                    │               │
                    └───────┬───────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ PostgreSQL   │  │ Redis Cache  │  │ AWS S3       │     │
│  │ (Primary DB) │  │ (Sessions,   │  │ (Images,     │     │
│  │              │  │  Real-time   │  │  Audio,      │     │
│  │              │  │  Data)       │  │  Documents)  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              Third-Party Integrations                        │
│  - Google Maps API (Geocoding, Routes, Places)              │
│  - GlobePay (Payment Processing, Refunds, Payouts)          │
│  - Twilio (SMS, Voice Calls)                                │
│  - SendGrid (Email)                                          │
│  - Firebase (Push Notifications)                            │
│  - Google Cloud Translation API                             │
│  - Checkr (Background Checks)                               │
└─────────────────────────────────────────────────────────────┘
```

### Component Breakdown

#### Frontend Components
```
src/
├── components/
│   ├── tourist/
│   │   ├── GuideSearch.jsx
│   │   ├── GuideProfile.jsx
│   │   ├── BookingFlow.jsx
│   │   ├── ActiveTour.jsx
│   │   ├── ReviewForm.jsx
│   │   └── AudioTour.jsx
│   ├── guide/
│   │   ├── Dashboard.jsx
│   │   ├── AvailabilityCalendar.jsx
│   │   ├── TourBuilder.jsx
│   │   ├── Earnings.jsx
│   │   └── BookingRequests.jsx
│   ├── shared/
│   │   ├── Map.jsx
│   │   ├── Chat.jsx
│   │   ├── Payment.jsx
│   │   ├── Navigation.jsx
│   │   └── Notifications.jsx
│   └── admin/
│       ├── GuideApproval.jsx
│       ├── DisputeResolution.jsx
│       └── Analytics.jsx
├── services/
│   ├── api.js
│   ├── websocket.js
│   ├── geolocation.js
│   └── audio.js
├── store/
│   ├── authSlice.js
│   ├── bookingSlice.js
│   ├── tourSlice.js
│   └── chatSlice.js
└── utils/
    ├── validators.js
    ├── formatters.js
    └── constants.js
```

#### Backend Structure
```
server/
├── src/
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── user.routes.js
│   │   ├── guide.routes.js
│   │   ├── booking.routes.js
│   │   ├── tour.routes.js
│   │   ├── payment.routes.js
│   │   ├── review.routes.js
│   │   ├── audio.routes.js
│   │   └── admin.routes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── bookingController.js
│   │   ├── tourController.js
│   │   ├── paymentController.js
│   │   ├── gpsController.js
│   │   └── audioController.js
│   ├── services/
│   │   ├── bookingService.js
│   │   ├── paymentService.js
│   │   ├── notificationService.js
│   │   ├── gpsService.js
│   │   ├── audioService.js
│   │   └── matchingService.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Guide.js
│   │   ├── Tour.js
│   │   ├── Booking.js
│   │   ├── Review.js
│   │   ├── AudioWaypoint.js
│   │   └── Transaction.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── validation.js
│   │   ├── rateLimit.js
│   │   └── errorHandler.js
│   ├── utils/
│   │   ├── geocoding.js
│   │   ├── distance.js
│   │   └── pricing.js
│   └── websocket/
│       ├── handlers/
│       │   ├── locationHandler.js
│       │   ├── chatHandler.js
│       │   └── bookingHandler.js
│       └── server.js
├── config/
│   ├── database.js
│   ├── redis.js
│   └── env.js
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/
```

---

## Technology Stack

### Frontend Stack
```javascript
{
  "framework": "React 18.2+",
  "language": "TypeScript 5.0+",
  "state": "Redux Toolkit",
  "routing": "React Router v6",
  "ui": "Tailwind CSS 3.3+",
  "maps": "react-google-maps/api",
  "forms": "React Hook Form",
  "validation": "Zod",
  "http": "Axios",
  "websocket": "Socket.io-client",
  "audio": "Howler.js",
  "build": "Vite"
}
```

**Installation:**
```bash
npm create vite@latest explorepro-frontend -- --template react-ts
cd explorepro-frontend
npm install @reduxjs/toolkit react-redux react-router-dom
npm install @react-google-maps/api socket.io-client axios
npm install react-hook-form zod @hookform/resolvers
npm install tailwindcss postcss autoprefixer
npm install howler @types/howler
npm install date-fns lodash
```

### Backend Stack
```javascript
{
  "runtime": "Node.js 20 LTS",
  "framework": "Express 4.18+",
  "language": "TypeScript",
  "database": "PostgreSQL 15+",
  "orm": "Prisma 5.0+",
  "cache": "Redis 7+",
  "websocket": "Socket.io 4.6+",
  "auth": "jsonwebtoken, bcrypt",
  "validation": "Joi",
  "testing": "Jest, Supertest"
}
```

**Installation:**
```bash
mkdir explorepro-backend && cd explorepro-backend
npm init -y
npm install express typescript @types/node @types/express
npm install @prisma/client
npm install socket.io redis ioredis
npm install jsonwebtoken bcrypt
npm install joi express-validator
npm install dotenv cors helmet express-rate-limit
npm install --save-dev prisma ts-node nodemon jest @types/jest
```

### Third-Party Services

| Service | Purpose | API Key Required |
|---------|---------|------------------|
| Google Maps API | Geocoding, Routes, Distance Matrix, Places | Yes |
| GlobePay | Payment processing, refunds, payouts | Yes (Merchant ID, API Key) |
| Twilio | SMS notifications, voice calls | Yes (Account SID, Auth Token) |
| SendGrid | Transactional emails | Yes (API Key) |
| Firebase Cloud Messaging | Push notifications | Yes (Server Key) |
| Google Cloud Translation | Multi-language support | Yes |
| Checkr | Background checks | Yes |
| AWS S3 | File storage (images, audio, documents) | Yes (Access Key, Secret) |

---

## Database Schema

### Entity Relationship Diagram

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│    Users    │         │   Guides    │         │    Tours    │
├─────────────┤         ├─────────────┤         ├─────────────┤
│ id (PK)     │────┐    │ id (PK)     │────┐    │ id (PK)     │
│ email       │    │    │ user_id(FK) │    │    │ guide_id(FK)│────┐
│ password    │    │    │ category    │    │    │ title       │    │
│ first_name  │    │    │ bio         │    │    │ description │    │
│ last_name   │    │    │ languages   │    │    │ category    │    │
│ phone       │    │    │ hourly_rate │    │    │ base_price  │    │
│ role        │    │    │ rating      │    │    │ duration    │    │
│ verified    │    │    │ verified_at │    │    │ capacity    │    │
│ created_at  │    │    │ tier        │    │    │ active      │    │
└─────────────┘    │    │ status      │    │    └─────────────┘    │
                   │    └─────────────┘    │                        │
                   │            │          │                        │
                   │            └──────────┼────────────────────────┘
                   │                       │
                   │                       ▼
                   │            ┌─────────────────┐
                   │            │   Bookings      │
                   │            ├─────────────────┤
                   │            │ id (PK)         │
                   └───────────▶│ tourist_id (FK) │
                                │ guide_id (FK)   │
                                │ tour_id (FK)    │
                                │ status          │
                                │ start_time      │
                                │ end_time        │
                                │ duration_hours  │
                                │ party_size      │
                                │ total_price     │
                                │ commission      │
                                │ meeting_point   │
                                │ booking_type    │
                                └─────────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                   │                   │
                    ▼                   ▼                   ▼
         ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐
         │   Transactions  │  │    Reviews      │  │  GPS_Tracks  │
         ├─────────────────┤  ├─────────────────┤  ├──────────────┤
         │ id (PK)         │  │ id (PK)         │  │ id (PK)      │
         │ booking_id (FK) │  │ booking_id (FK) │  │ booking_id   │
         │ amount          │  │ reviewer_id(FK) │  │ timestamp    │
         │ type            │  │ reviewee_id(FK) │  │ latitude     │
         │ status          │  │ rating          │  │ longitude    │
         │ gateway_ref     │  │ comment         │  │ accuracy     │
         │ processed_at    │  │ categories      │  └──────────────┘
         └─────────────────┘  └─────────────────┘

┌────────────────────┐         ┌──────────────────────┐
│  Audio_Waypoints   │         │   Availability       │
├────────────────────┤         ├──────────────────────┤
│ id (PK)            │         │ id (PK)              │
│ tour_id (FK)       │         │ guide_id (FK)        │
│ latitude           │         │ date                 │
│ longitude          │         │ start_time           │
│ trigger_radius     │         │ end_time             │
│ title              │         │ is_available         │
│ description        │         │ recurring_pattern    │
│ audio_files (JSON) │         │ blocked_reason       │
│ order_index        │         └──────────────────────┘
│ auto_play          │
└────────────────────┘
```

### Prisma Schema Definition

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  TOURIST
  GUIDE
  ADMIN
}

enum GuideCategory {
  STUDENT
  LOCAL
  COFFEE_CHAT
}

enum GuideTier {
  CASUAL
  PROFESSIONAL
}

enum GuideStatus {
  PENDING
  APPROVED
  SUSPENDED
  BANNED
}

enum BookingStatus {
  PENDING
  CONFIRMED
  IN_PROGRESS
  COMPLETED
  CANCELLED
  DISPUTED
}

enum BookingType {
  INSTANT
  SCHEDULED
}

enum TransactionType {
  BOOKING_PAYMENT
  REFUND
  PAYOUT
  TIP
}

enum TransactionStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
  REFUNDED
}

model User {
  id                String    @id @default(uuid())
  email             String    @unique
  password          String
  firstName         String    @map("first_name")
  lastName          String    @map("last_name")
  phone             String?
  profilePhoto      String?   @map("profile_photo")
  role              UserRole  @default(TOURIST)
  verified          Boolean   @default(false)
  preferredLanguage String    @default("en") @map("preferred_language")
  homeCountry       String?   @map("home_country")
  emergencyContact  Json?     @map("emergency_contact")
  createdAt         DateTime  @default(now()) @map("created_at")
  updatedAt         DateTime  @updatedAt @map("updated_at")
  lastLogin         DateTime? @map("last_login")

  // Relations
  guide            Guide?
  bookingsAsTourist Booking[]      @relation("TouristBookings")
  bookingsAsGuide   Booking[]      @relation("GuideBookings")
  reviewsGiven      Review[]       @relation("ReviewerReviews")
  reviewsReceived   Review[]       @relation("RevieweeReviews")
  messages          Message[]
  notifications     Notification[]

  @@map("users")
}

model Guide {
  id                String         @id @default(uuid())
  userId            String         @unique @map("user_id")
  user              User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  category          GuideCategory
  tier              GuideTier
  status            GuideStatus    @default(PENDING)
  bio               String
  languages         String[]
  specialties       String[]
  hourlyRate        Decimal        @map("hourly_rate") @db.Decimal(10, 2)
  rating            Decimal?       @db.Decimal(3, 2)
  totalReviews      Int            @default(0) @map("total_reviews")
  totalTours        Int            @default(0) @map("total_tours")
  verifiedAt        DateTime?      @map("verified_at")
  idDocument        String?        @map("id_document")
  certifications    Json?
  backgroundCheck   Json?          @map("background_check")
  questionnaireScore Int?          @map("questionnaire_score")
  bankAccount       Json?          @map("bank_account")
  availableNow      Boolean        @default(false) @map("available_now")
  responseRate      Decimal?       @default(0) @map("response_rate") @db.Decimal(5, 2)
  avgResponseTime   Int?           @map("avg_response_time_seconds")
  createdAt         DateTime       @default(now()) @map("created_at")
  updatedAt         DateTime       @updatedAt @map("updated_at")

  // Relations
  tours         Tour[]
  bookings      Booking[]
  availability  Availability[]
  badges        GuideBadge[]
  earnings      Earning[]

  @@map("guides")
}

model Tour {
  id              String   @id @default(uuid())
  guideId         String   @map("guide_id")
  guide           Guide    @relation(fields: [guideId], references: [id], onDelete: Cascade)
  title           String
  description     String
  category        String
  basePrice       Decimal  @map("base_price") @db.Decimal(10, 2)
  pricingType     String   @map("pricing_type") // "PER_HOUR" | "PER_PERSON" | "FLAT_RATE"
  durationOptions Json     @map("duration_options") // [1, 2, 3, 4] hours
  capacity        Int      @default(10)
  difficulty      String?
  accessibility   Json?
  inclusions      String[]
  exclusions      String[]
  photos          String[]
  active          Boolean  @default(true)
  createdAt       DateTime @default(now()) @map("created_at")
  updatedAt       DateTime @updatedAt @map("updated_at")

  // Relations
  bookings       Booking[]
  itinerary      Itinerary[]
  audioWaypoints AudioWaypoint[]

  @@map("tours")
}

model Itinerary {
  id          String   @id @default(uuid())
  tourId      String   @map("tour_id")
  tour        Tour     @relation(fields: [tourId], references: [id], onDelete: Cascade)
  orderIndex  Int      @map("order_index")
  title       String
  description String
  latitude    Decimal  @db.Decimal(10, 8)
  longitude   Decimal  @db.Decimal(11, 8)
  duration    Int      // minutes at this stop
  photos      String[]
  createdAt   DateTime @default(now()) @map("created_at")

  @@map("itineraries")
}

model AudioWaypoint {
  id            String   @id @default(uuid())
  tourId        String   @map("tour_id")
  tour          Tour     @relation(fields: [tourId], references: [id], onDelete: Cascade)
  latitude      Decimal  @db.Decimal(10, 8)
  longitude     Decimal  @db.Decimal(11, 8)
  triggerRadius Int      @default(50) @map("trigger_radius") // meters
  title         String
  description   String?
  audioFiles    Json     @map("audio_files") // {"en": "url", "zh": "url", "es": "url"}
  orderIndex    Int      @map("order_index")
  autoPlay      Boolean  @default(true) @map("auto_play")
  photos        String[]
  createdAt     DateTime @default(now()) @map("created_at")

  @@map("audio_waypoints")
}

model Booking {
  id             String        @id @default(uuid())
  touristId      String        @map("tourist_id")
  tourist        User          @relation("TouristBookings", fields: [touristId], references: [id])
  guideId        String        @map("guide_id")
  guide          Guide         @relation(fields: [guideId], references: [id])
  tourId         String?       @map("tour_id")
  tour           Tour?         @relation(fields: [tourId], references: [id])
  status         BookingStatus @default(PENDING)
  bookingType    BookingType   @map("booking_type")
  scheduledStart DateTime?     @map("scheduled_start")
  actualStart    DateTime?     @map("actual_start")
  actualEnd      DateTime?     @map("actual_end")
  durationHours  Decimal       @map("duration_hours") @db.Decimal(4, 2)
  partySize      Int           @default(1) @map("party_size")
  totalPrice     Decimal       @map("total_price") @db.Decimal(10, 2)
  commission     Decimal       @db.Decimal(10, 2)
  meetingPoint   Json          @map("meeting_point") // {lat, lng, address}
  endPoint       Json?         @map("end_point")
  customRequest  String?       @map("custom_request")
  cancellationReason String?   @map("cancellation_reason")
  createdAt      DateTime      @default(now()) @map("created_at")
  updatedAt      DateTime      @updatedAt @map("updated_at")

  // Relations
  transactions Transaction[]
  reviews      Review[]
  gpsTrack     GPSTrack[]
  messages     Message[]

  @@map("bookings")
}

model Transaction {
  id          String            @id @default(uuid())
  bookingId   String            @map("booking_id")
  booking     Booking           @relation(fields: [bookingId], references: [id])
  amount      Decimal           @db.Decimal(10, 2)
  type        TransactionType
  status      TransactionStatus @default(PENDING)
  gatewayRef  String?           @map("gateway_ref") // GlobePay transaction ID
  gatewayResponse Json?         @map("gateway_response")
  processedAt DateTime?         @map("processed_at")
  createdAt   DateTime          @default(now()) @map("created_at")

  @@map("transactions")
}

model Review {
  id              String   @id @default(uuid())
  bookingId       String   @map("booking_id")
  booking         Booking  @relation(fields: [bookingId], references: [id])
  reviewerId      String   @map("reviewer_id")
  reviewer        User     @relation("ReviewerReviews", fields: [reviewerId], references: [id])
  revieweeId      String   @map("reviewee_id")
  reviewee        User     @relation("RevieweeReviews", fields: [revieweeId], references: [id])
  overallRating   Int      @map("overall_rating") // 1-5
  categoryRatings Json?    @map("category_ratings") // {knowledge: 5, friendliness: 5, etc}
  comment         String?
  photos          String[]
  response        String?  // Reviewee can respond
  flagged         Boolean  @default(false)
  flagReason      String?  @map("flag_reason")
  published       Boolean  @default(false)
  createdAt       DateTime @default(now()) @map("created_at")
  updatedAt       DateTime @updatedAt @map("updated_at")

  @@map("reviews")
}

model GPSTrack {
  id         String   @id @default(uuid())
  bookingId  String   @map("booking_id")
  booking    Booking  @relation(fields: [bookingId], references: [id], onDelete: Cascade)
  timestamp  DateTime @default(now())
  latitude   Decimal  @db.Decimal(10, 8)
  longitude  Decimal  @db.Decimal(11, 8)
  accuracy   Decimal? @db.Decimal(6, 2) // meters
  altitude   Decimal? @db.Decimal(8, 2)
  speed      Decimal? @db.Decimal(6, 2) // m/s

  @@index([bookingId, timestamp])
  @@map("gps_tracks")
}

model Availability {
  id               String    @id @default(uuid())
  guideId          String    @map("guide_id")
  guide            Guide     @relation(fields: [guideId], references: [id], onDelete: Cascade)
  date             DateTime  @db.Date
  startTime        String    @map("start_time") // "09:00"
  endTime          String    @map("end_time")   // "17:00"
  isAvailable      Boolean   @default(true) @map("is_available")
  recurringPattern String?   @map("recurring_pattern") // "WEEKLY", "MONTHLY", null
  blockedReason    String?   @map("blocked_reason")
  createdAt        DateTime  @default(now()) @map("created_at")

  @@unique([guideId, date, startTime])
  @@map("availability")
}

model GuideBadge {
  id          String   @id @default(uuid())
  guideId     String   @map("guide_id")
  guide       Guide    @relation(fields: [guideId], references: [id], onDelete: Cascade)
  badgeType   String   @map("badge_type") // "TOP_RATED", "QUICK_RESPONDER", etc
  awardedAt   DateTime @default(now()) @map("awarded_at")
  expiresAt   DateTime? @map("expires_at")

  @@unique([guideId, badgeType])
  @@map("guide_badges")
}

model Earning {
  id          String   @id @default(uuid())
  guideId     String   @map("guide_id")
  guide       Guide    @relation(fields: [guideId], references: [id])
  amount      Decimal  @db.Decimal(10, 2)
  source      String   // "TOUR", "TIP"
  bookingRef  String?  @map("booking_ref")
  payoutDate  DateTime? @map("payout_date")
  payoutRef   String?  @map("payout_ref")
  createdAt   DateTime @default(now()) @map("created_at")

  @@map("earnings")
}

model Message {
  id         String   @id @default(uuid())
  bookingId  String   @map("booking_id")
  booking    Booking  @relation(fields: [bookingId], references: [id], onDelete: Cascade)
  senderId   String   @map("sender_id")
  sender     User     @relation(fields: [senderId], references: [id])
  content    String
  type       String   @default("TEXT") // "TEXT", "IMAGE", "SYSTEM"
  read       Boolean  @default(false)
  createdAt  DateTime @default(now()) @map("created_at")

  @@index([bookingId, createdAt])
  @@map("messages")
}

model Notification {
  id        String   @id @default(uuid())
  userId    String   @map("user_id")
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  title     String
  body      String
  type      String   // "BOOKING", "MESSAGE", "REVIEW", "SYSTEM"
  data      Json?
  read      Boolean  @default(false)
  createdAt DateTime @default(now()) @map("created_at")

  @@index([userId, read, createdAt])
  @@map("notifications")
}

model Admin {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String
  role      String   @default("MODERATOR") // "MODERATOR", "ADMIN", "SUPER_ADMIN"
  createdAt DateTime @default(now()) @map("created_at")

  @@map("admins")
}
```

### Database Migrations

```bash
# Initialize Prisma
npx prisma init

# Create migration
npx prisma migrate dev --name init

# Generate Prisma Client
npx prisma generate

# Seed database (optional)
npx prisma db seed
```

---

## API Specifications

### Base Configuration

**Base URL:** `https://api.explorepro.com/v1`  
**Authentication:** JWT Bearer Token  
**Rate Limiting:** 100 requests/minute per user

### Authentication Endpoints

#### POST /auth/register/tourist
Register a new tourist account.

**Request Body:**
```json
{
  "email": "sarah@example.com",
  "password": "SecurePass123!",
  "firstName": "Sarah",
  "lastName": "Johnson",
  "phone": "+447700900123",
  "preferredLanguage": "en",
  "homeCountry": "UK"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "sarah@example.com",
      "firstName": "Sarah",
      "lastName": "Johnson",
      "role": "TOURIST",
      "verified": false
    },
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

#### POST /auth/register/guide
Register a new guide account.

**Request Body:**
```json
{
  "email": "paul@example.com",
  "password": "SecurePass123!",
  "firstName": "Paul",
  "lastName": "Smith",
  "phone": "+447700900456",
  "category": "PROFESSIONAL",
  "tier": "PROFESSIONAL",
  "bio": "Licensed Cambridge tour guide with 10 years experience...",
  "languages": ["en", "es", "fr"],
  "specialties": ["History", "Architecture", "Literary Tours"],
  "hourlyRate": 40.00,
  "idDocument": "base64_encoded_image_or_s3_url",
  "certifications": {
    "blueBadge": "cert_url",
    "firstAid": "cert_url"
  }
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "paul@example.com",
      "role": "GUIDE"
    },
    "guide": {
      "id": "uuid",
      "status": "PENDING",
      "estimatedApprovalTime": "24-48 hours"
    },
    "message": "Application submitted for review"
  }
}
```

#### POST /auth/login
Login with email and password.

**Request Body:**
```json
{
  "email": "sarah@example.com",
  "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "sarah@example.com",
      "firstName": "Sarah",
      "lastName": "Johnson",
      "role": "TOURIST",
      "profilePhoto": "https://cdn.explorepro.com/...",
      "verified": true
    },
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

#### POST /auth/login/google
OAuth login with Google.

**Request Body:**
```json
{
  "idToken": "google_oauth_id_token"
}
```

#### POST /auth/refresh
Refresh access token.

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

### Guide Discovery Endpoints

#### GET /guides/search
Search for available guides with filters.

**Query Parameters:**
```
lat=52.2053          (required) - Current latitude
lng=0.1218           (required) - Current longitude
radius=10            (optional, default: 10) - Search radius in km
language=zh          (optional) - Filter by language
category=STUDENT     (optional) - STUDENT | LOCAL | COFFEE_CHAT
priceMin=15          (optional) - Minimum hourly rate
priceMax=50          (optional) - Maximum hourly rate
rating=4.5           (optional) - Minimum rating
availableNow=true    (optional) - Only show instantly available guides
specialty=History    (optional) - Filter by specialty
sort=distance        (optional) - distance | rating | price | reviews
page=1               (optional)
limit=20             (optional)
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "guides": [
      {
        "id": "guide-uuid-1",
        "user": {
          "firstName": "Emma",
          "lastName": "Wilson",
          "profilePhoto": "https://cdn.explorepro.com/..."
        },
        "category": "STUDENT",
        "tier": "CASUAL",
        "bio": "Cambridge student passionate about showing...",
        "languages": ["en", "zh"],
        "specialties": ["Campus Tours", "Student Life"],
        "hourlyRate": 25.00,
        "rating": 4.8,
        "totalReviews": 34,
        "totalTours": 127,
        "distance": 1.2,
        "availableNow": true,
        "responseRate": 95,
        "avgResponseTime": 180,
        "badges": ["RISING_STAR", "QUICK_RESPONDER"],
        "nextAvailable": "2025-11-26T14:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 45,
      "totalPages": 3
    }
  }
}
```

#### GET /guides/:guideId
Get detailed guide profile.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "guide": {
      "id": "guide-uuid",
      "user": {
        "firstName": "Paul",
        "lastName": "Smith",
        "profilePhoto": "https://cdn.explorepro.com/..."
      },
      "category": "LOCAL",
      "tier": "PROFESSIONAL",
      "bio": "Licensed Cambridge tour guide...",
      "languages": ["en", "es", "fr"],
      "specialties": ["History", "Architecture"],
      "hourlyRate": 40.00,
      "rating": 4.9,
      "totalReviews": 156,
      "totalTours": 523,
      "verifiedAt": "2024-01-15T10:00:00Z",
      "badges": ["TOP_RATED", "PROFESSIONAL_GUIDE", "SUPER_GUIDE"],
      "responseRate": 98,
      "avgResponseTime": 120,
      "tours": [
        {
          "id": "tour-uuid-1",
          "title": "Historic Cambridge Walking Tour",
          "description": "Explore the ancient colleges...",
          "category": "Walking",
          "basePrice": 80.00,
          "pricingType": "FLAT_RATE",
          "durationOptions": [2, 3, 4],
          "capacity": 15,
          "photos": ["url1", "url2"],
          "rating": 4.9,
          "reviewCount": 89
        }
      ],
      "reviews": [
        {
          "id": "review-uuid",
          "reviewer": {
            "firstName": "Sarah",
            "profilePhoto": "url"
          },
          "overallRating": 5,
          "categoryRatings": {
            "knowledge": 5,
            "friendliness": 5,
            "value": 5,
            "communication": 5
          },
          "comment": "Paul was amazing! His knowledge of Cambridge...",
          "photos": ["url1", "url2"],
          "createdAt": "2025-11-20T15:30:00Z"
        }
      ],
      "availability": {
        "availableNow": false,
        "nextAvailable": "2025-11-27T10:00:00Z",
        "upcomingSlots": [
          {
            "date": "2025-11-27",
            "slots": ["10:00", "14:00", "16:00"]
          }
        ]
      }
    }
  }
}
```

### Booking Endpoints

#### POST /bookings/instant
Create an instant booking request.

**Request Body:**
```json
{
  "guideId": "guide-uuid",
  "tourId": "tour-uuid",
  "durationHours": 3,
  "partySize": 2,
  "meetingPoint": {
    "lat": 52.2053,
    "lng": 0.1218,
    "address": "King's College Main Gate"
  },
  "customRequest": "Interested in punting history"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "PENDING",
      "bookingType": "INSTANT",
      "guideId": "guide-uuid",
      "tourId": "tour-uuid",
      "durationHours": 3,
      "partySize": 2,
      "totalPrice": 120.00,
      "commission": 18.00,
      "meetingPoint": {
        "lat": 52.2053,
        "lng": 0.1218,
        "address": "King's College Main Gate"
      },
      "guideMustAcceptBy": "2025-11-26T14:32:00Z",
      "createdAt": "2025-11-26T14:30:00Z"
    },
    "payment": {
      "clientSecret": "globepay_secret_key",
      "amount": 120.00,
      "currency": "GBP"
    }
  }
}
```

#### POST /bookings/scheduled
Create a scheduled booking request.

**Request Body:**
```json
{
  "guideId": "guide-uuid",
  "tourId": "tour-uuid",
  "scheduledStart": "2025-11-27T10:00:00Z",
  "durationHours": 4,
  "partySize": 5,
  "meetingPoint": {
    "lat": 52.2053,
    "lng": 0.1218,
    "address": "King's College Main Gate"
  },
  "endPoint": {
    "lat": 52.2043,
    "lng": 0.1198,
    "address": "Cambridge Railway Station"
  },
  "customRequest": "We'd like to include Fitzbillies for Chelsea buns"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "PENDING",
      "bookingType": "SCHEDULED",
      "scheduledStart": "2025-11-27T10:00:00Z",
      "durationHours": 4,
      "partySize": 5,
      "totalPrice": 200.00,
      "commission": 30.00,
      "guideMustRespondBy": "2025-11-26T10:00:00Z",
      "createdAt": "2025-11-26T09:30:00Z"
    }
  }
}
```

#### PUT /bookings/:bookingId/accept
Guide accepts booking request.

**Request Body:**
```json
{
  "estimatedArrival": "2025-11-26T14:45:00Z"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "CONFIRMED",
      "estimatedArrival": "2025-11-26T14:45:00Z"
    }
  }
}
```

#### PUT /bookings/:bookingId/start
Start an active tour (both parties confirm).

**Request Body:**
```json
{
  "confirmedBy": "GUIDE",
  "location": {
    "lat": 52.2053,
    "lng": 0.1218
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "IN_PROGRESS",
      "actualStart": "2025-11-26T14:50:00Z",
      "estimatedEnd": "2025-11-26T17:50:00Z"
    },
    "tracking": {
      "enabled": true,
      "updateInterval": 10
    }
  }
}
```

#### PUT /bookings/:bookingId/end
End an active tour.

**Request Body:**
```json
{
  "endedBy": "GUIDE",
  "location": {
    "lat": 52.2043,
    "lng": 0.1198
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "COMPLETED",
      "actualStart": "2025-11-26T14:50:00Z",
      "actualEnd": "2025-11-26T17:55:00Z",
      "finalDuration": 3.08,
      "finalPrice": 123.20,
      "summary": {
        "distanceCovered": 4.2,
        "waypointsVisited": 12,
        "routeMap": "https://cdn.explorepro.com/routes/..."
      }
    },
    "payment": {
      "status": "RELEASED",
      "guideEarnings": 104.72,
      "platformCommission": 18.48
    }
  }
}
```

#### PUT /bookings/:bookingId/cancel
Cancel a booking.

**Request Body:**
```json
{
  "reason": "Weather conditions",
  "cancelledBy": "TOURIST"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "CANCELLED",
      "cancellationReason": "Weather conditions"
    },
    "refund": {
      "amount": 120.00,
      "processingTime": "3-5 business days",
      "refundId": "globepay_refund_id"
    }
  }
}
```

### Audio Tour Endpoints

#### GET /tours/:tourId/audio-waypoints
Get all audio waypoints for a tour.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "waypoints": [
      {
        "id": "waypoint-uuid-1",
        "tourId": "tour-uuid",
        "latitude": 52.2045,
        "longitude": 0.1205,
        "triggerRadius": 50,
        "title": "King's College Chapel",
        "description": "One of the finest examples of late Gothic...",
        "audioFiles": {
          "en": "https://cdn.explorepro.com/audio/en/kings-chapel.mp3",
          "zh": "https://cdn.explorepro.com/audio/zh/kings-chapel.mp3",
          "es": "https://cdn.explorepro.com/audio/es/kings-chapel.mp3"
        },
        "orderIndex": 1,
        "autoPlay": true,
        "photos": [
          "https://cdn.explorepro.com/photos/kings-chapel-1.jpg"
        ]
      },
      {
        "id": "waypoint-uuid-2",
        "latitude": 52.2038,
        "longitude": 0.1188,
        "triggerRadius": 50,
        "title": "Mathematical Bridge",
        "description": "Built in 1749, this wooden bridge...",
        "audioFiles": {
          "en": "url",
          "zh": "url"
        },
        "orderIndex": 2,
        "autoPlay": true
      }
    ]
  }
}
```

#### POST /tours/:tourId/audio-waypoints
Create a new audio waypoint (guide only).

**Request Body:**
```json
{
  "latitude": 52.2045,
  "longitude": 0.1205,
  "triggerRadius": 50,
  "title": "King's College Chapel",
  "description": "One of the finest examples...",
  "audioFiles": {
    "en": "s3_upload_url_or_base64",
    "zh": "s3_upload_url_or_base64"
  },
  "orderIndex": 1,
  "autoPlay": true,
  "photos": ["url1", "url2"]
}
```

#### PUT /bookings/:bookingId/audio-played
Log when a waypoint audio is played.

**Request Body:**
```json
{
  "waypointId": "waypoint-uuid",
  "language": "zh",
  "playedAt": "2025-11-26T15:05:00Z",
  "userLocation": {
    "lat": 52.2045,
    "lng": 0.1205
  }
}
```

### GPS Tracking Endpoints

#### POST /bookings/:bookingId/gps/update
Update GPS location during active tour (WebSocket preferred for real-time).

**Request Body:**
```json
{
  "latitude": 52.2053,
  "longitude": 0.1218,
  "accuracy": 5.2,
  "altitude": 12.5,
  "speed": 1.3,
  "timestamp": "2025-11-26T15:10:23Z"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "recorded": true,
    "nearbyWaypoints": [
      {
        "id": "waypoint-uuid",
        "title": "King's College Chapel",
        "distance": 15,
        "triggered": true
      }
    ]
  }
}
```

#### GET /bookings/:bookingId/gps/track
Get GPS breadcrumb trail for completed or active tour.

**Query Parameters:**
```
startTime=2025-11-26T14:50:00Z  (optional)
endTime=2025-11-26T17:50:00Z    (optional)
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "booking": {
      "id": "booking-uuid",
      "status": "COMPLETED"
    },
    "track": [
      {
        "timestamp": "2025-11-26T14:50:00Z",
        "lat": 52.2053,
        "lng": 0.1218,
        "accuracy": 5.0
      },
      {
        "timestamp": "2025-11-26T14:50:10Z",
        "lat": 52.2053,
        "lng": 0.1219,
        "accuracy": 4.8
      }
    ],
    "summary": {
      "totalPoints": 1250,
      "distanceCovered": 4.2,
      "averageSpeed": 1.2
    }
  }
}
```

### Review Endpoints

#### POST /reviews
Submit a review after tour completion.

**Request Body:**
```json
{
  "bookingId": "booking-uuid",
  "overallRating": 5,
  "categoryRatings": {
    "knowledge": 5,
    "friendliness": 5,
    "value": 5,
    "communication": 5
  },
  "comment": "Paul was absolutely fantastic! His knowledge...",
  "photos": ["url1", "url2"]
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "review": {
      "id": "review-uuid",
      "bookingId": "booking-uuid",
      "overallRating": 5,
      "comment": "Paul was absolutely fantastic...",
      "published": false,
      "publishesWhen": "After guide reviews tourist or 14 days",
      "createdAt": "2025-11-26T18:30:00Z"
    }
  }
}
```

#### POST /reviews/:reviewId/flag
Flag an inappropriate review.

**Request Body:**
```json
{
  "reason": "Contains personal information"
}
```

### Payment Endpoints

#### POST /payments/process
Process payment for booking (via GlobePay).

**Request Body:**
```json
{
  "bookingId": "booking-uuid",
  "paymentMethod": {
    "type": "CARD",
    "cardToken": "globepay_card_token"
  },
  "saveCard": true
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "transaction": {
      "id": "transaction-uuid",
      "bookingId": "booking-uuid",
      "amount": 120.00,
      "status": "COMPLETED",
      "gatewayRef": "globepay_transaction_id",
      "receipt": "https://api.explorepro.com/receipts/..."
    }
  }
}
```

#### POST /payments/tip
Add tip for guide after tour completion.

**Request Body:**
```json
{
  "bookingId": "booking-uuid",
  "amount": 15.00
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "tip": {
      "amount": 15.00,
      "guideReceives": 15.00,
      "platformFee": 0.00
    }
  }
}
```

### Guide Management Endpoints

#### PUT /guides/availability/toggle
Toggle instant availability on/off.

**Request Body:**
```json
{
  "availableNow": true
}
```

#### POST /guides/availability/schedule
Set availability for specific dates/times.

**Request Body:**
```json
{
  "date": "2025-11-27",
  "startTime": "09:00",
  "endTime": "17:00",
  "isAvailable": true,
  "recurringPattern": "WEEKLY"
}
```

#### GET /guides/earnings
Get earnings dashboard data.

**Query Parameters:**
```
startDate=2025-11-01
endDate=2025-11-30
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalEarnings": 2450.00,
      "totalTours": 32,
      "totalTips": 245.00,
      "averagePerTour": 76.56,
      "pendingPayout": 450.00,
      "nextPayoutDate": "2025-12-02"
    },
    "breakdown": {
      "byCategory": {
        "tours": 2205.00,
        "tips": 245.00
      },
      "byWeek": [
        {
          "week": "2025-W47",
          "earnings": 580.00,
          "tours": 8
        }
      ]
    }
  }
}
```

#### POST /guides/payout/request
Request instant payout (2% fee).

**Request Body:**
```json
{
  "amount": 450.00,
  "instant": true
}
```

### Admin Endpoints

#### GET /admin/guides/pending
Get list of pending guide applications.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "applications": [
      {
        "id": "guide-uuid",
        "user": {
          "firstName": "Emma",
          "lastName": "Chen",
          "email": "emma@example.com"
        },
        "category": "STUDENT",
        "tier": "CASUAL",
        "questionnaireScore": 85,
        "documentsSubmitted": {
          "id": true,
          "certifications": false
        },
        "appliedAt": "2025-11-25T10:00:00Z"
      }
    ]
  }
}
```

#### PUT /admin/guides/:guideId/approve
Approve a guide application.

**Request Body:**
```json
{
  "approved": true,
  "notes": "All documents verified"
}
```

#### GET /admin/disputes
Get list of active disputes.

#### PUT /admin/disputes/:disputeId/resolve
Resolve a dispute.

**Request Body:**
```json
{
  "resolution": "REFUND_TOURIST",
  "refundAmount": 120.00,
  "notes": "GPS data shows guide did not arrive",
  "actions": ["WARN_GUIDE"]
}
```

---

## Feature Implementation Details

### Feature 1: Audio Tour System with GPS Triggers

**Priority:** HIGH  
**Complexity:** HIGH  
**Dependencies:** GPS tracking, file storage, audio playback

#### Implementation Steps

##### 1. Database Setup
Already included in schema (`AudioWaypoint` model).

##### 2. Audio File Storage (AWS S3)

**Bucket Structure:**
```
s3://explorepro-audio/
├── tours/
│   ├── {tour-id}/
│   │   ├── waypoints/
│   │   │   ├── {waypoint-id}/
│   │   │   │   ├── en.mp3
│   │   │   │   ├── zh.mp3
│   │   │   │   ├── es.mp3
│   │   │   │   └── fr.mp3
```

**Upload Configuration:**
```javascript
// backend/src/services/audioService.js
import AWS from 'aws-sdk';
import { v4 as uuidv4 } from 'uuid';

const s3 = new AWS.S3({
  accessKeyId: process.env.AWS_ACCESS_KEY,
  secretAccessKey: process.env.AWS_SECRET_KEY,
  region: process.env.AWS_REGION
});

export async function uploadAudioFile(tourId, waypointId, language, file) {
  const key = `tours/${tourId}/waypoints/${waypointId}/${language}.mp3`;
  
  const params = {
    Bucket: process.env.S3_AUDIO_BUCKET,
    Key: key,
    Body: file.buffer,
    ContentType: 'audio/mpeg',
    ACL: 'public-read',
    CacheControl: 'max-age=31536000' // 1 year cache
  };
  
  const result = await s3.upload(params).promise();
  return result.Location;
}

export async function generateSignedUrl(audioUrl, expiresIn = 3600) {
  const key = audioUrl.split('.com/')[1];
  return s3.getSignedUrl('getObject', {
    Bucket: process.env.S3_AUDIO_BUCKET,
    Key: key,
    Expires: expiresIn
  });
}
```

##### 3. GPS-Triggered Audio Playback (Frontend)

**Geolocation Tracking Service:**
```typescript
// frontend/src/services/geolocation.ts
export class GeolocationService {
  private watchId: number | null = null;
  private onLocationUpdate: (position: GeolocationPosition) => void;
  
  constructor(onUpdate: (position: GeolocationPosition) => void) {
    this.onLocationUpdate = onUpdate;
  }
  
  startTracking() {
    if (!navigator.geolocation) {
      throw new Error('Geolocation not supported');
    }
    
    this.watchId = navigator.geolocation.watchPosition(
      (position) => {
        this.onLocationUpdate(position);
      },
      (error) => {
        console.error('Geolocation error:', error);
      },
      {
        enableHighAccuracy: true,
        timeout: 10000,
        maximumAge: 0
      }
    );
  }
  
  stopTracking() {
    if (this.watchId !== null) {
      navigator.geolocation.clearWatch(this.watchId);
      this.watchId = null;
    }
  }
}
```

**Audio Waypoint Trigger Logic:**
```typescript
// frontend/src/components/tourist/AudioTour.tsx
import React, { useEffect, useState, useRef } from 'react';
import Howler from 'howler';
import { calculateDistance } from '@/utils/distance';

interface AudioWaypoint {
  id: string;
  latitude: number;
  longitude: number;
  triggerRadius: number;
  title: string;
  description: string;
  audioFiles: Record<string, string>;
  orderIndex: number;
  autoPlay: boolean;
  photos: string[];
}

export const AudioTour: React.FC<{
  tourId: string;
  bookingId: string;
  language: string;
}> = ({ tourId, bookingId, language }) => {
  const [waypoints, setWaypoints] = useState<AudioWaypoint[]>([]);
  const [currentPosition, setCurrentPosition] = useState<GeolocationCoordinates | null>(null);
  const [triggeredWaypoints, setTriggeredWaypoints] = useState<Set<string>>(new Set());
  const [playingWaypoint, setPlayingWaypoint] = useState<string | null>(null);
  const audioRef = useRef<Howl | null>(null);
  
  // Fetch waypoints on mount
  useEffect(() => {
    fetchWaypoints();
  }, [tourId]);
  
  // Start GPS tracking
  useEffect(() => {
    const geoService = new GeolocationService((position) => {
      setCurrentPosition(position.coords);
      checkWaypointTriggers(position.coords);
    });
    
    geoService.startTracking();
    
    return () => {
      geoService.stopTracking();
      if (audioRef.current) {
        audioRef.current.unload();
      }
    };
  }, [waypoints]);
  
  const fetchWaypoints = async () => {
    try {
      const response = await api.get(`/tours/${tourId}/audio-waypoints`);
      setWaypoints(response.data.waypoints);
    } catch (error) {
      console.error('Failed to fetch waypoints:', error);
    }
  };
  
  const checkWaypointTriggers = (coords: GeolocationCoordinates) => {
    waypoints.forEach((waypoint) => {
      // Skip if already triggered
      if (triggeredWaypoints.has(waypoint.id)) return;
      
      const distance = calculateDistance(
        coords.latitude,
        coords.longitude,
        waypoint.latitude,
        waypoint.longitude
      );
      
      // Trigger if within radius (in meters)
      if (distance <= waypoint.triggerRadius) {
        triggerWaypoint(waypoint);
      }
    });
  };
  
  const triggerWaypoint = async (waypoint: AudioWaypoint) => {
    // Mark as triggered
    setTriggeredWaypoints((prev) => new Set(prev).add(waypoint.id));
    
    // Show notification
    showWaypointNotification(waypoint);
    
    // Auto-play if enabled
    if (waypoint.autoPlay) {
      await playAudio(waypoint);
    }
    
    // Log analytics
    await api.post(`/bookings/${bookingId}/audio-played`, {
      waypointId: waypoint.id,
      language,
      playedAt: new Date().toISOString(),
      userLocation: {
        lat: currentPosition?.latitude,
        lng: currentPosition?.longitude
      }
    });
  };
  
  const playAudio = async (waypoint: AudioWaypoint) => {
    // Stop current audio if playing
    if (audioRef.current) {
      audioRef.current.stop();
      audioRef.current.unload();
    }
    
    const audioUrl = waypoint.audioFiles[language] || waypoint.audioFiles['en'];
    
    audioRef.current = new Howl({
      src: [audioUrl],
      html5: true,
      preload: true,
      onplay: () => {
        setPlayingWaypoint(waypoint.id);
      },
      onend: () => {
        setPlayingWaypoint(null);
      },
      onerror: (id, error) => {
        console.error('Audio playback error:', error);
        setPlayingWaypoint(null);
      }
    });
    
    audioRef.current.play();
  };
  
  const showWaypointNotification = (waypoint: AudioWaypoint) => {
    if ('Notification' in window && Notification.permission === 'granted') {
      new Notification(`📍 ${waypoint.title}`, {
        body: waypoint.description.substring(0, 100) + '...',
        icon: waypoint.photos[0] || '/icon.png',
        tag: waypoint.id
      });
    }
  };
  
  return (
    <div className="audio-tour">
      <div className="waypoints-list">
        {waypoints.map((waypoint) => (
          <WaypointCard
            key={waypoint.id}
            waypoint={waypoint}
            triggered={triggeredWaypoints.has(waypoint.id)}
            playing={playingWaypoint === waypoint.id}
            onPlay={() => playAudio(waypoint)}
          />
        ))}
      </div>
      
      <AudioPlayer
        currentWaypoint={waypoints.find((w) => w.id === playingWaypoint)}
        onStop={() => {
          if (audioRef.current) {
            audioRef.current.stop();
          }
        }}
      />
    </div>
  );
};
```

**Distance Calculation Utility:**
```typescript
// frontend/src/utils/distance.ts
/**
 * Calculate distance between two GPS coordinates using Haversine formula
 * @returns Distance in meters
 */
export function calculateDistance(
  lat1: number,
  lon1: number,
  lat2: number,
  lon2: number
): number {
  const R = 6371e3; // Earth's radius in meters
  const φ1 = (lat1 * Math.PI) / 180;
  const φ2 = (lat2 * Math.PI) / 180;
  const Δφ = ((lat2 - lat1) * Math.PI) / 180;
  const Δλ = ((lon2 - lon1) * Math.PI) / 180;
  
  const a =
    Math.sin(Δφ / 2) * Math.sin(Δφ / 2) +
    Math.cos(φ1) * Math.cos(φ2) * Math.sin(Δλ / 2) * Math.sin(Δλ / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  
  return R * c; // Distance in meters
}
```

##### 4. AI Voice Generation (Optional Enhancement)

**Google Cloud Text-to-Speech Integration:**
```javascript
// backend/src/services/ttsService.js
import textToSpeech from '@google-cloud/text-to-speech';
import fs from 'fs/promises';
import util from 'util';

const client = new textToSpeech.TextToSpeechClient({
  keyFilename: process.env.GOOGLE_CREDENTIALS_PATH
});

export async function generateAudioFromText(
  text,
  language = 'en-GB',
  voiceName = 'en-GB-Wavenet-B'
) {
  const request = {
    input: { text },
    voice: {
      languageCode: language,
      name: voiceName,
      ssmlGender: 'NEUTRAL'
    },
    audioConfig: {
      audioEncoding: 'MP3',
      speakingRate: 0.95,
      pitch: 0,
      volumeGainDb: 0
    }
  };
  
  const [response] = await client.synthesizeSpeech(request);
  return response.audioContent;
}

// Language voice mappings
const VOICE_MAPPINGS = {
  'en': 'en-GB-Wavenet-B',
  'zh': 'cmn-CN-Wavenet-A',
  'es': 'es-ES-Wavenet-B',
  'fr': 'fr-FR-Wavenet-A',
  'de': 'de-DE-Wavenet-B',
  'ja': 'ja-JP-Wavenet-A'
};
```

---

### Feature 2: Real-Time GPS Tracking During Tours

**Priority:** HIGH  
**Complexity:** MEDIUM  
**Dependencies:** WebSocket, database, frontend geolocation

#### Implementation Steps

##### 1. WebSocket Server Setup

```javascript
// backend/src/websocket/server.js
import { Server } from 'socket.io';
import jwt from 'jsonwebtoken';
import { prisma } from '../config/database.js';

export function initializeWebSocket(httpServer) {
  const io = new Server(httpServer, {
    cors: {
      origin: process.env.FRONTEND_URL,
      credentials: true
    },
    pingTimeout: 60000,
    pingInterval: 25000
  });
  
  // Authentication middleware
  io.use(async (socket, next) => {
    try {
      const token = socket.handshake.auth.token;
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      socket.userId = decoded.userId;
      socket.userRole = decoded.role;
      next();
    } catch (error) {
      next(new Error('Authentication failed'));
    }
  });
  
  io.on('connection', (socket) => {
    console.log(`User connected: ${socket.userId}`);
    
    // Join booking room
    socket.on('join-booking', async (bookingId) => {
      try {
        // Verify user is part of this booking
        const booking = await prisma.booking.findFirst({
          where: {
            id: bookingId,
            OR: [
              { touristId: socket.userId },
              { guide: { userId: socket.userId } }
            ]
          }
        });
        
        if (!booking) {
          socket.emit('error', { message: 'Unauthorized' });
          return;
        }
        
        socket.join(`booking:${bookingId}`);
        socket.bookingId = bookingId;
        socket.emit('joined-booking', { bookingId });
      } catch (error) {
        socket.emit('error', { message: error.message });
      }
    });
    
    // Handle GPS location updates
    socket.on('location-update', async (data) => {
      try {
        const { bookingId, latitude, longitude, accuracy, speed, altitude } = data;
        
        // Verify this is an active booking
        const booking = await prisma.booking.findFirst({
          where: {
            id: bookingId,
            status: 'IN_PROGRESS',
            guide: { userId: socket.userId } // Only guide can send location
          }
        });
        
        if (!booking) {
          socket.emit('error', { message: 'Invalid booking' });
          return;
        }
        
        // Store GPS point
        await prisma.gPSTrack.create({
          data: {
            bookingId,
            latitude,
            longitude,
            accuracy,
            speed,
            altitude,
            timestamp: new Date()
          }
        });
        
        // Check for nearby waypoints
        const nearbyWaypoints = await checkNearbyWaypoints(
          booking.tourId,
          latitude,
          longitude
        );
        
        // Broadcast to all users in booking room
        io.to(`booking:${bookingId}`).emit('location-updated', {
          bookingId,
          location: {
            latitude,
            longitude,
            accuracy,
            timestamp: new Date().toISOString()
          },
          nearbyWaypoints
        });
      } catch (error) {
        console.error('Location update error:', error);
        socket.emit('error', { message: 'Failed to update location' });
      }
    });
    
    // Handle chat messages
    socket.on('send-message', async (data) => {
      try {
        const { bookingId, content, type = 'TEXT' } = data;
        
        const message = await prisma.message.create({
          data: {
            bookingId,
            senderId: socket.userId,
            content,
            type
          },
          include: {
            sender: {
              select: {
                firstName: true,
                lastName: true,
                profilePhoto: true
              }
            }
          }
        });
        
        // Broadcast to booking room
        io.to(`booking:${bookingId}`).emit('new-message', message);
      } catch (error) {
        socket.emit('error', { message: 'Failed to send message' });
      }
    });
    
    // Handle disconnection
    socket.on('disconnect', () => {
      console.log(`User disconnected: ${socket.userId}`);
    });
  });
  
  return io;
}

async function checkNearbyWaypoints(tourId, lat, lng) {
  if (!tourId) return [];
  
  const waypoints = await prisma.audioWaypoint.findMany({
    where: { tourId }
  });
  
  return waypoints
    .map((wp) => {
      const distance = calculateDistance(
        lat,
        lng,
        parseFloat(wp.latitude),
        parseFloat(wp.longitude)
      );
      return { ...wp, distance };
    })
    .filter((wp) => wp.distance <= wp.triggerRadius)
    .sort((a, b) => a.distance - b.distance);
}

function calculateDistance(lat1, lon1, lat2, lon2) {
  const R = 6371e3;
  const φ1 = (lat1 * Math.PI) / 180;
  const φ2 = (lat2 * Math.PI) / 180;
  const Δφ = ((lat2 - lat1) * Math.PI) / 180;
  const Δλ = ((lon2 - lon1) * Math.PI) / 180;
  
  const a =
    Math.sin(Δφ / 2) * Math.sin(Δφ / 2) +
    Math.cos(φ1) * Math.cos(φ2) * Math.sin(Δλ / 2) * Math.sin(Δλ / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  
  return R * c;
}
```

##### 2. Frontend WebSocket Client

```typescript
// frontend/src/services/websocket.ts
import { io, Socket } from 'socket.io-client';

class WebSocketService {
  private socket: Socket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  
  connect(token: string) {
    this.socket = io(process.env.REACT_APP_WS_URL || 'http://localhost:3000', {
      auth: { token },
      reconnection: true,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      reconnectionAttempts: this.maxReconnectAttempts
    });
    
    this.socket.on('connect', () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    });
    
    this.socket.on('disconnect', () => {
      console.log('WebSocket disconnected');
    });
    
    this.socket.on('error', (error) => {
      console.error('WebSocket error:', error);
    });
    
    return this.socket;
  }
  
  joinBooking(bookingId: string) {
    if (!this.socket) throw new Error('Socket not connected');
    this.socket.emit('join-booking', bookingId);
  }
  
  sendLocationUpdate(bookingId: string, location: GeolocationCoordinates) {
    if (!this.socket) throw new Error('Socket not connected');
    this.socket.emit('location-update', {
      bookingId,
      latitude: location.latitude,
      longitude: location.longitude,
      accuracy: location.accuracy,
      speed: location.speed,
      altitude: location.altitude
    });
  }
  
  onLocationUpdated(callback: (data: any) => void) {
    if (!this.socket) throw new Error('Socket not connected');
    this.socket.on('location-updated', callback);
  }
  
  sendMessage(bookingId: string, content: string, type = 'TEXT') {
    if (!this.socket) throw new Error('Socket not connected');
    this.socket.emit('send-message', { bookingId, content, type });
  }
  
  onNewMessage(callback: (message: any) => void) {
    if (!this.socket) throw new Error('Socket not connected');
    this.socket.on('new-message', callback);
  }
  
  disconnect() {
    if (this.socket) {
      this.socket.disconnect();
      this.socket = null;
    }
  }
}

export const wsService = new WebSocketService();
```

##### 3. Live Tracking Component

```typescript
// frontend/src/components/tourist/LiveTracking.tsx
import React, { useEffect, useState } from 'react';
import { GoogleMap, Marker, Polyline } from '@react-google-maps/api';
import { wsService } from '@/services/websocket';

interface Location {
  latitude: number;
  longitude: number;
  accuracy: number;
  timestamp: string;
}

export const LiveTracking: React.FC<{
  bookingId: string;
  userRole: 'TOURIST' | 'GUIDE';
}> = ({ bookingId, userRole }) => {
  const [guideLocation, setGuideLocation] = useState<Location | null>(null);
  const [routePath, setRoutePath] = useState<google.maps.LatLngLiteral[]>([]);
  const [mapCenter, setMapCenter] = useState({ lat: 52.2053, lng: 0.1218 });
  
  useEffect(() => {
    // Join booking room
    wsService.joinBooking(bookingId);
    
    // Listen for location updates
    wsService.onLocationUpdated((data) => {
      const location = data.location;
      setGuideLocation(location);
      
      // Update route path
      setRoutePath((prev) => [
        ...prev,
        { lat: location.latitude, lng: location.longitude }
      ]);
      
      // Center map on guide
      setMapCenter({
        lat: location.latitude,
        lng: location.longitude
      });
    });
    
    // If guide, start sending location updates
    if (userRole === 'GUIDE') {
      const geoService = new GeolocationService((position) => {
        wsService.sendLocationUpdate(bookingId, position.coords);
      });
      geoService.startTracking();
      
      return () => {
        geoService.stopTracking();
      };
    }
  }, [bookingId, userRole]);
  
  return (
    <div className="live-tracking">
      <GoogleMap
        mapContainerStyle={{ width: '100%', height: '500px' }}
        center={mapCenter}
        zoom={15}
        options={{
          zoomControl: true,
          mapTypeControl: false,
          streetViewControl: false,
          fullscreenControl: false
        }}
      >
        {/* Guide marker */}
        {guideLocation && (
          <Marker
            position={{
              lat: guideLocation.latitude,
              lng: guideLocation.longitude
            }}
            icon={{
              url: '/guide-marker.png',
              scaledSize: new google.maps.Size(40, 40)
            }}
            animation={google.maps.Animation.BOUNCE}
          />
        )}
        
        {/* Route polyline */}
        {routePath.length > 1 && (
          <Polyline
            path={routePath}
            options={{
              strokeColor: '#4285F4',
              strokeOpacity: 0.8,
              strokeWeight: 4
            }}
          />
        )}
      </GoogleMap>
      
      {guideLocation && (
        <div className="location-info">
          <p>Last updated: {new Date(guideLocation.timestamp).toLocaleTimeString()}</p>
          <p>Accuracy: ±{guideLocation.accuracy.toFixed(1)}m</p>
        </div>
      )}
    </div>
  );
};
```

---

### Feature 3: Three-Tier Guide Categorization

**Priority:** HIGH  
**Complexity:** LOW  
**Implementation:** Already in database schema

#### Guide Categories

1. **STUDENT** - Cambridge/Oxford students
   - Casual verification (ID + student card)
   - Lower rates (£15-30/hour)
   - Flexible availability
   - Focus: campus tours, student life, insider knowledge

2. **LOCAL** - Professional local guides
   - Professional verification (ID + certifications + background check)
   - Higher rates (£30-60/hour)
   - Consistent availability
   - Focus: history, architecture, specialized tours

3. **COFFEE_CHAT** - Conversation hosts
   - Minimal verification (ID only)
   - Flexible rates (£10-25/hour)
   - Indoor meetings (cafes, libraries)
   - Focus: cultural exchange, language practice, networking

#### Search Filter Implementation

```typescript
// frontend/src/components/tourist/GuideSearch.tsx
const GuideSearchFilters: React.FC = () => {
  const [filters, setFilters] = useState({
    category: 'ALL', // ALL | STUDENT | LOCAL | COFFEE_CHAT
    priceRange: [15, 60],
    rating: 0,
    language: '',
    availableNow: false
  });
  
  return (
    <div className="filters">
      <div className="category-pills">
        <button
          className={filters.category === 'ALL' ? 'active' : ''}
          onClick={() => setFilters({ ...filters, category: 'ALL' })}
        >
          All Guides
        </button>
        <button
          className={filters.category === 'STUDENT' ? 'active' : ''}
          onClick={() => setFilters({ ...filters, category: 'STUDENT' })}
        >
          🎓 Students
        </button>
        <button
          className={filters.category === 'LOCAL' ? 'active' : ''}
          onClick={() => setFilters({ ...filters, category: 'LOCAL' })}
        >
          🏛️ Local Experts
        </button>
        <button
          className={filters.category === 'COFFEE_CHAT' ? 'active' : ''}
          onClick={() => setFilters({ ...filters, category: 'COFFEE_CHAT' })}
        >
          ☕ Coffee Chat
        </button>
      </div>
      
      {/* Additional filters... */}
    </div>
  );
};
```

---

### Feature 4: GlobePay Payment Integration

**Priority:** HIGH  
**Complexity:** MEDIUM  
**Documentation:** https://docs.globepay.com/

#### Payment Flow

```
Tourist Books Tour
       ↓
Booking Created (PENDING)
       ↓
GlobePay Payment Page
       ↓
Payment Processed
       ↓
Funds Held in Escrow
       ↓
Tour Completed
       ↓
Funds Released to Guide
       ↓
Guide Receives Payout
```

#### GlobePay Integration

```javascript
// backend/src/services/paymentService.js
import axios from 'axios';
import crypto from 'crypto';

const GLOBEPAY_API_URL = process.env.GLOBEPAY_API_URL;
const MERCHANT_ID = process.env.GLOBEPAY_MERCHANT_ID;
const API_KEY = process.env.GLOBEPAY_API_KEY;
const SECRET_KEY = process.env.GLOBEPAY_SECRET_KEY;

/**
 * Create a payment transaction
 */
export async function createPayment(booking) {
  const orderData = {
    merchantId: MERCHANT_ID,
    orderId: booking.id,
    amount: parseFloat(booking.totalPrice) * 100, // Convert to cents
    currency: 'GBP',
    description: `Tour booking #${booking.id}`,
    returnUrl: `${process.env.FRONTEND_URL}/bookings/${booking.id}/payment-success`,
    cancelUrl: `${process.env.FRONTEND_URL}/bookings/${booking.id}/payment-cancel`,
    notifyUrl: `${process.env.BACKEND_URL}/webhooks/globepay`,
    paymentMethods: ['card', 'wechat', 'alipay'],
    customerInfo: {
      email: booking.tourist.email,
      firstName: booking.tourist.firstName,
      lastName: booking.tourist.lastName
    }
  };
  
  // Generate signature
  const signature = generateSignature(orderData);
  orderData.signature = signature;
  
  try {
    const response = await axios.post(
      `${GLOBEPAY_API_URL}/v1/payments/create`,
      orderData,
      {
        headers: {
          'Content-Type': 'application/json',
          'X-API-Key': API_KEY
        }
      }
    );
    
    return {
      paymentId: response.data.paymentId,
      paymentUrl: response.data.paymentUrl,
      qrCode: response.data.qrCode, // For WeChat/Alipay
      expiresAt: response.data.expiresAt
    };
  } catch (error) {
    console.error('GlobePay payment creation error:', error);
    throw new Error('Failed to create payment');
  }
}

/**
 * Process refund
 */
export async function processRefund(transactionId, amount, reason) {
  const refundData = {
    merchantId: MERCHANT_ID,
    transactionId,
    amount: Math.round(amount * 100),
    reason
  };
  
  const signature = generateSignature(refundData);
  refundData.signature = signature;
  
  try {
    const response = await axios.post(
      `${GLOBEPAY_API_URL}/v1/refunds/create`,
      refundData,
      {
        headers: {
          'Content-Type': 'application/json',
          'X-API-Key': API_KEY
        }
      }
    );
    
    return {
      refundId: response.data.refundId,
      status: response.data.status,
      processedAt: response.data.processedAt
    };
  } catch (error) {
    console.error('GlobePay refund error:', error);
    throw new Error('Failed to process refund');
  }
}

/**
 * Process payout to guide
 */
export async function processPayout(guide, amount, instant = false) {
  const payoutData = {
    merchantId: MERCHANT_ID,
    recipientId: guide.id,
    amount: Math.round(amount * 100),
    currency: 'GBP',
    method: instant ? 'INSTANT' : 'STANDARD',
    bankAccount: guide.bankAccount,
    description: `Payout for guide ${guide.id}`
  };
  
  // Calculate fee for instant payout (2%)
  if (instant) {
    const fee = amount * 0.02;
    payoutData.amount -= Math.round(fee * 100);
    payoutData.fee = Math.round(fee * 100);
  }
  
  const signature = generateSignature(payoutData);
  payoutData.signature = signature;
  
  try {
    const response = await axios.post(
      `${GLOBEPAY_API_URL}/v1/payouts/create`,
      payoutData,
      {
        headers: {
          'Content-Type': 'application/json',
          'X-API-Key': API_KEY
        }
      }
    );
    
    return {
      payoutId: response.data.payoutId,
      status: response.data.status,
      estimatedArrival: response.data.estimatedArrival
    };
  } catch (error) {
    console.error('GlobePay payout error:', error);
    throw new Error('Failed to process payout');
  }
}

/**
 * Generate signature for GlobePay API
 */
function generateSignature(data) {
  // Sort keys alphabetically
  const sortedKeys = Object.keys(data).sort();
  
  // Build sign string
  let signString = '';
  sortedKeys.forEach((key) => {
    if (key !== 'signature' && data[key] !== null && data[key] !== undefined) {
      signString += `${key}=${data[key]}&`;
    }
  });
  signString += `key=${SECRET_KEY}`;
  
  // Generate MD5 hash
  return crypto.createHash('md5').update(signString).digest('hex').toUpperCase();
}

/**
 * Verify webhook signature
 */
export function verifyWebhookSignature(data, receivedSignature) {
  const calculatedSignature = generateSignature(data);
  return calculatedSignature === receivedSignature;
}
```

#### Webhook Handler

```javascript
// backend/src/routes/webhooks.routes.js
import express from 'express';
import { verifyWebhookSignature } from '../services/paymentService.js';
import { prisma } from '../config/database.js';

const router = express.Router();

router.post('/globepay', async (req, res) => {
  try {
    const { signature, ...webhookData } = req.body;
    
    // Verify signature
    if (!verifyWebhookSignature(webhookData, signature)) {
      return res.status(400).json({ error: 'Invalid signature' });
    }
    
    const { event, orderId, transactionId, status } = webhookData;
    
    // Handle different webhook events
    switch (event) {
      case 'payment.success':
        await handlePaymentSuccess(orderId, transactionId);
        break;
        
      case 'payment.failed':
        await handlePaymentFailed(orderId);
        break;
        
      case 'refund.completed':
        await handleRefundCompleted(orderId, transactionId);
        break;
        
      case 'payout.completed':
        await handlePayoutCompleted(transactionId);
        break;
        
      default:
        console.log(`Unhandled webhook event: ${event}`);
    }
    
    res.json({ received: true });
  } catch (error) {
    console.error('Webhook processing error:', error);
    res.status(500).json({ error: 'Webhook processing failed' });
  }
});

async function handlePaymentSuccess(bookingId, transactionId) {
  await prisma.$transaction([
    // Update booking status
    prisma.booking.update({
      where: { id: bookingId },
      data: { status: 'CONFIRMED' }
    }),
    
    // Update transaction
    prisma.transaction.update({
      where: { bookingId },
      data: {
        status: 'COMPLETED',
        gatewayRef: transactionId,
        processedAt: new Date()
      }
    })
  ]);
  
  // Send confirmation notifications
  // ... notification logic
}

export default router;
```

---

## Authentication & Security

### JWT Implementation

```javascript
// backend/src/middleware/auth.js
import jwt from 'jsonwebtoken';
import { prisma } from '../config/database.js';

export async function authenticate(req, res, next) {
  try {
    const authHeader = req.headers.authorization;
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    const token = authHeader.substring(7);
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Check if user still exists
    const user = await prisma.user.findUnique({
      where: { id: decoded.userId },
      select: {
        id: true,
        email: true,
        firstName: true,
        lastName: true,
        role: true,
        verified: true,
        guide: {
          select: {
            id: true,
            category: true,
            tier: true,
            status: true
          }
        }
      }
    });
    
    if (!user) {
      return res.status(401).json({ error: 'User not found' });
    }
    
    req.user = user;
    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({ error: 'Token expired' });
    }
    return res.status(401).json({ error: 'Invalid token' });
  }
}

export function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Not authenticated' });
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
}

export function requireGuide(req, res, next) {
  if (!req.user || req.user.role !== 'GUIDE') {
    return res.status(403).json({ error: 'Guide access required' });
  }
  
  if (req.user.guide.status !== 'APPROVED') {
    return res.status(403).json({ error: 'Guide not approved' });
  }
  
  next();
}
```

### Password Hashing

```javascript
// backend/src/utils/password.js
import bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

export async function hashPassword(password) {
  return bcrypt.hash(password, SALT_ROUNDS);
}

export async function comparePassword(password, hash) {
  return bcrypt.compare(password, hash);
}
```

### Rate Limiting

```javascript
// backend/src/middleware/rateLimit.js
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import { redis } from '../config/redis.js';

export const apiLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'rl:'
  }),
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false
});

export const authLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'rl:auth:'
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 login attempts
  skipSuccessfulRequests: true,
  message: 'Too many login attempts, please try again later'
});
```

---

## Development Phases

### Phase 1: Prototype (Week 1-2)

**Goal:** Functional web prototype with core features

**Deliverables:**
- [ ] User authentication (tourist & guide registration/login)
- [ ] Basic guide search with location filtering
- [ ] Guide profile pages
- [ ] Instant booking flow
- [ ] Payment integration (GlobePay)
- [ ] Basic admin panel for guide approval
- [ ] Responsive web design (mobile-friendly)

**NOT Included in Phase 1:**
- Audio tour system
- Real-time GPS tracking
- WebSocket features
- Advanced search filters
- Review system
- Payout system

### Phase 2: Audio Tours & Tracking (Month 1-2)

**Goal:** Full audio tour system and live GPS tracking

**Deliverables:**
- [ ] Audio waypoint creation (guides)
- [ ] GPS-triggered audio playback (tourists)
- [ ] Real-time location tracking via WebSocket
- [ ] Live map during active tours
- [ ] Tour history with GPS breadcrumbs
- [ ] Multi-language audio support
- [ ] Admin tools for managing waypoints

### Phase 3: Full Feature Set (Month 3-6)

**Goal:** Complete platform with all features

**Deliverables:**
- [ ] Review & rating system (dual-sided)
- [ ] Guide earnings dashboard
- [ ] Payout system (weekly + instant)
- [ ] Advanced availability management
- [ ] In-app chat & voice calls
- [ ] SOS emergency features
- [ ] Notification system (push + email + SMS)
- [ ] Mobile apps (React Native for iOS/Android)
- [ ] Analytics dashboard
- [ ] Referral system

---

## Testing Requirements

### Unit Tests (Jest)

```bash
# Run unit tests
npm test

# Run with coverage
npm test -- --coverage
```

**Example Test:**
```javascript
// tests/unit/services/bookingService.test.js
import { createBooking } from '../src/services/bookingService';
import { prisma } from '../src/config/database';

jest.mock('../src/config/database');

describe('BookingService', () => {
  describe('createBooking', () => {
    it('should create instant booking with correct pricing', async () => {
      const mockGuide = {
        id: 'guide-1',
        hourlyRate: 40.00
      };
      
      const bookingData = {
        guideId: 'guide-1',
        tourId: 'tour-1',
        durationHours: 3,
        partySize: 2
      };
      
      prisma.guide.findUnique.mockResolvedValue(mockGuide);
      prisma.booking.create.mockResolvedValue({
        id: 'booking-1',
        totalPrice: 120.00,
        commission: 18.00
      });
      
      const booking = await createBooking(bookingData);
      
      expect(booking.totalPrice).toBe(120.00);
      expect(booking.commission).toBe(18.00);
      expect(prisma.booking.create).toHaveBeenCalledWith({
        data: expect.objectContaining({
          totalPrice: 120.00,
          commission: 18.00
        })
      });
    });
  });
});
```

### Integration Tests

```javascript
// tests/integration/bookingFlow.test.js
import request from 'supertest';
import { app } from '../src/app';
import { prisma } from '../src/config/database';

describe('Booking Flow Integration', () => {
  let touristToken;
  let guideId;
  
  beforeAll(async () => {
    // Setup test data
    const tourist = await prisma.user.create({
      data: {
        email: 'test@example.com',
        password: 'hashed_password',
        firstName: 'Test',
        lastName: 'User',
        role: 'TOURIST'
      }
    });
    
    touristToken = generateToken(tourist.id);
  });
  
  afterAll(async () => {
    // Cleanup
    await prisma.$disconnect();
  });
  
  it('should complete full booking flow', async () => {
    // 1. Search for guides
    const searchRes = await request(app)
      .get('/api/guides/search')
      .query({ lat: 52.2053, lng: 0.1218 })
      .set('Authorization', `Bearer ${touristToken}`)
      .expect(200);
    
    expect(searchRes.body.data.guides.length).toBeGreaterThan(0);
    guideId = searchRes.body.data.guides[0].id;
    
    // 2. Create booking
    const bookingRes = await request(app)
      .post('/api/bookings/instant')
      .set('Authorization', `Bearer ${touristToken}`)
      .send({
        guideId,
        durationHours: 2,
        partySize: 1,
        meetingPoint: {
          lat: 52.2053,
          lng: 0.1218,
          address: 'Test Location'
        }
      })
      .expect(201);
    
    expect(bookingRes.body.data.booking.status).toBe('PENDING');
    
    // 3. More test steps...
  });
});
```

### E2E Tests (Playwright)

```javascript
// tests/e2e/tourist-booking.spec.js
import { test, expect } from '@playwright/test';

test.describe('Tourist Booking Flow', () => {
  test('should book a guide successfully', async ({ page }) => {
    // Navigate to homepage
    await page.goto('http://localhost:3000');
    
    // Login
    await page.click('text=Login');
    await page.fill('input[name=email]', 'tourist@test.com');
    await page.fill('input[name=password]', 'password123');
    await page.click('button:has-text("Sign In")');
    
    // Search for guides
    await page.click('text=Find Guide Now');
    await page.waitForSelector('.guide-card');
    
    // Select first guide
    await page.click('.guide-card:first-child');
    
    // Book
    await page.click('button:has-text("Book Now")');
    await page.selectOption('select[name=duration]', '2');
    await page.click('button:has-text("Confirm Booking")');
    
    // Verify success
    await expect(page.locator('text=Booking Confirmed')).toBeVisible();
  });
});
```

---

## Deployment Strategy

### Environment Setup

```bash
# .env.production
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://user:pass@host:5432/explorepro_prod
REDIS_URL=redis://host:6379
JWT_SECRET=super_secure_random_string_here
JWT_EXPIRY=24h

# AWS
AWS_REGION=eu-west-2
AWS_ACCESS_KEY=your_key
AWS_SECRET_KEY=your_secret
S3_AUDIO_BUCKET=explorepro-audio-prod
S3_IMAGES_BUCKET=explorepro-images-prod

# GlobePay
GLOBEPAY_API_URL=https://api.globepay.com
GLOBEPAY_MERCHANT_ID=your_merchant_id
GLOBEPAY_API_KEY=your_api_key
GLOBEPAY_SECRET_KEY=your_secret_key

# Google Maps
GOOGLE_MAPS_API_KEY=your_google_maps_key

# Twilio
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+447700900000

# SendGrid
SENDGRID_API_KEY=your_sendgrid_key
SENDGRID_FROM_EMAIL=noreply@explorepro.com

# Frontend
FRONTEND_URL=https://explorepro.com
BACKEND_URL=https://api.explorepro.com
```

### Docker Deployment

**Backend Dockerfile:**
```dockerfile
# backend/Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npx prisma generate

EXPOSE 3000

CMD ["npm", "start"]
```

**Frontend Dockerfile:**
```dockerfile
# frontend/Dockerfile
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: explorepro
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secure_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
  
  backend:
    build: ./backend
    depends_on:
      - postgres
      - redis
    environment:
      DATABASE_URL: postgresql://postgres:secure_password@postgres:5432/explorepro
      REDIS_URL: redis://redis:6379
    ports:
      - "3000:3000"
    volumes:
      - ./backend:/app
      - /app/node_modules
  
  frontend:
    build: ./frontend
    depends_on:
      - backend
    ports:
      - "80:80"

volumes:
  postgres_data:
  redis_data:
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: |
          cd backend
          npm ci
      
      - name: Run tests
        run: |
          cd backend
          npm test
      
      - name: Run linter
        run: |
          cd backend
          npm run lint
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to AWS
        run: |
          # Your deployment script here
          echo "Deploying to production..."
```

---

## Priority Implementation Checklist

### Immediate (Week 1-2) - Prototype
- [ ] Setup project structure (frontend + backend)
- [ ] Database schema with Prisma
- [ ] User authentication (JWT)
- [ ] Tourist registration & login
- [ ] Guide registration & application
- [ ] Admin panel for guide approval
- [ ] Guide search with location filtering
- [ ] Guide profile pages
- [ ] Instant booking flow
- [ ] GlobePay payment integration
- [ ] Basic responsive UI
- [ ] Deploy to staging environment

### High Priority (Month 1-2)
- [ ] Audio waypoint creation (guide dashboard)
- [ ] Audio file upload to S3
- [ ] GPS-triggered audio playback
- [ ] WebSocket server setup
- [ ] Real-time location tracking
- [ ] Live map during active tours
- [ ] Scheduled booking flow
- [ ] Availability management
- [ ] Tour start/end confirmation
- [ ] In-app chat

### Medium Priority (Month 3-4)
- [ ] Review & rating system
- [ ] Guide earnings dashboard
- [ ] Payout processing
- [ ] Email notifications (SendGrid)
- [ ] SMS notifications (Twilio)
- [ ] Push notifications (Firebase)
- [ ] Tour history & receipts
- [ ] Cancel & refund flow
- [ ] Mobile responsive optimization

### Lower Priority (Month 5-6)
- [ ] React Native mobile apps
- [ ] In-app voice calls
- [ ] SOS emergency button
- [ ] Advanced analytics
- [ ] Referral program
- [ ] Multi-language interface
- [ ] Coffee chat features
- [ ] Restaurant/hotel partnerships
- [ ] Scale to Oxford market

---

## Performance Optimization

### Database Indexing

```sql
-- Add indexes for common queries
CREATE INDEX idx_guides_location ON guides USING gist (
  ll_to_earth(latitude, longitude)
);

CREATE INDEX idx_guides_available_now ON guides (available_now) WHERE available_now = true;

CREATE INDEX idx_bookings_status ON bookings (status);
CREATE INDEX idx_bookings_guide_date ON bookings (guide_id, scheduled_start);
CREATE INDEX idx_bookings_tourist ON bookings (tourist_id, created_at DESC);

CREATE INDEX idx_gps_tracks_booking_time ON gps_tracks (booking_id, timestamp DESC);

CREATE INDEX idx_reviews_reviewee ON reviews (reviewee_id, published, created_at DESC);
```

### Caching Strategy

```javascript
// backend/src/services/cacheService.js
import { redis } from '../config/redis.js';

const CACHE_TTL = {
  GUIDE_PROFILE: 300, // 5 minutes
  SEARCH_RESULTS: 60, // 1 minute
  AUDIO_WAYPOINTS: 3600 // 1 hour
};

export async function cacheGuideProfile(guideId, data) {
  const key = `guide:profile:${guideId}`;
  await redis.setex(key, CACHE_TTL.GUIDE_PROFILE, JSON.stringify(data));
}

export async function getCachedGuideProfile(guideId) {
  const key = `guide:profile:${guideId}`;
  const cached = await redis.get(key);
  return cached ? JSON.parse(cached) : null;
}

export async function invalidateGuideCache(guideId) {
  await redis.del(`guide:profile:${guideId}`);
}
```

### CDN Configuration (CloudFlare)

```nginx
# nginx.conf for frontend
server {
  listen 80;
  server_name explorepro.com;
  
  # Gzip compression
  gzip on;
  gzip_vary on;
  gzip_min_length 1024;
  gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
  
  # Cache static assets
  location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }
  
  # Proxy API requests
  location /api {
    proxy_pass http://backend:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
  
  # WebSocket
  location /socket.io {
    proxy_pass http://backend:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
  }
  
  # SPA routing
  location / {
    root /usr/share/nginx/html;
    try_files $uri $uri/ /index.html;
  }
}
```

---

## Monitoring & Logging

### Error Tracking (Sentry)

```javascript
// backend/src/app.js
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1
});

app.use(Sentry.Handlers.requestHandler());
app.use(Sentry.Handlers.tracingHandler());

// ... routes ...

app.use(Sentry.Handlers.errorHandler());
```

### Application Logging

```javascript
// backend/src/utils/logger.js
import winston from 'winston';

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}
```

---

## Security Checklist

- [ ] HTTPS/TLS 1.3 for all connections
- [ ] CORS configured properly
- [ ] Helmet.js for HTTP headers
- [ ] Rate limiting on all endpoints
- [ ] SQL injection prevention (Prisma ORM)
- [ ] XSS protection (sanitize inputs)
- [ ] CSRF tokens for state-changing operations
- [ ] Secure password hashing (bcrypt with salt rounds 12)
- [ ] JWT tokens with reasonable expiry (24h)
- [ ] Refresh token rotation
- [ ] Secure WebSocket authentication
- [ ] Payment data never stored (PCI DSS compliance)
- [ ] Regular security audits
- [ ] Dependency vulnerability scanning
- [ ] GDPR compliance (data export, deletion)
- [ ] Encrypted environment variables

---

## Support & Maintenance

### Monitoring Dashboards
- **Application Performance:** New Relic / Datadog
- **Infrastructure:** AWS CloudWatch / Grafana
- **User Analytics:** Google Analytics + Mixpanel
- **Error Tracking:** Sentry
- **Uptime Monitoring:** Pingdom / UptimeRobot

### Backup Strategy
- **Database:** Automated daily backups with 30-day retention
- **Files (S3):** Versioning enabled + cross-region replication
- **Code:** Git with protected main branch
- **Disaster Recovery:** Documented restoration procedures

### Support Channels
- **Tourist Support:** In-app chat + email (support@explorepro.com)
- **Guide Support:** Dedicated phone line + email (guides@explorepro.com)
- **Emergency:** 24/7 hotline for active tours
- **Response Time:** <2 hours during business hours, <15 minutes for emergencies

---

## Appendix

### Useful Resources
- [Prisma Documentation](https://www.prisma.io/docs/)
- [Google Maps API Docs](https://developers.google.com/maps/documentation)
- [GlobePay API Reference](https://docs.globepay.com/)
- [Socket.io Guide](https://socket.io/docs/)
- [React Google Maps Tutorial](https://react-google-maps-api-docs.netlify.app/)

### Team Contacts
- **Product Owner:** Ahnaf Ahad (ahnaf816@gmail.com)
- **Business Lead:** Herman Tse
- **Design Lead:** Fabiha Fairuz
- **Developer Team:** To be assigned

### Version Control
```bash
# Git workflow
git checkout -b feature/audio-tours
git add .
git commit -m "feat: implement GPS-triggered audio playback"
git push origin feature/audio-tours
# Create pull request for review
```

### Code Style
```javascript
// Use ES6+ syntax
// Async/await over promises
// Descriptive variable names
// Comments for complex logic
// Error handling in try-catch blocks
```

---

**END OF DEVELOPER SPECIFICATION**

For questions or clarifications, contact the product owner or refer to the original PRD document.
