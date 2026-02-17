# Allocella - Room Booking Application

![Rooms](docs/Rooms.png)

![.Net](https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)

**Allocella** is a minimal room booking web application designed for educational institutions (well, not really). The system enables students, lecturers, and administrators to manage room reservations  through a modern web interface.

> **Note:** Educational purpose only.

---

## Overview

Allocella is a full-stack application consisting of:

- **Backend**: RESTful API built with ASP.NET Core 8.0
- **Frontend**: React + TypeScript + Vite application
- **Database**: PostgreSQL (containerized)
- **Infrastructure**: Docker-based deployment

### Key Features

- **Authentication & Authorization**: JWT-based authentication with role-based access control (Admin, Lecturer, Student)
- **Room Booking Management**: Create, view, approve, and reject room bookings
- **Room Management**: Search and filter rooms by building, floor, and availability
- **Booking History**: Track all booking changes and status updates

![AllBookings](docs/AllBookings.png)

---

## Tech Stack

### Backend
- **Framework**: ASP.NET Core 8.0
- **API Style**: REST API
- **ORM**: Entity Framework Core v8.0.0
- **Database Provider**: Npgsql.EntityFrameworkCore.PostgreSQL v8.0.0
- **Authentication**: JWT Bearer Tokens (System.IdentityModel.Tokens.Jwt v8.16.0)
- **Password Hashing**: BCrypt.Net-Next v4.0.3
- **Documentation**: Swagger/OpenAPI (Swashbuckle.AspNetCore v6.5.0)
- **Environment Management**: DotNetEnv v3.1.1

### Frontend
- **Framework**: React 19.2.0
- **Language**: TypeScript 5.9.3
- **Build Tool**: Vite 7.3.1
- **Styling**: TailwindCSS 4.1.18
- **HTTP Client**: Axios 1.13.5
- **Routing**: React Router DOM 7.13.0
- **Icons**: React Icons 5.5.0, Bootstrap Icons 1.13.1
- **Linting**: ESLint 9.39.1

### Infrastructure
- **Database**: PostgreSQL
- **Containerization**: Docker
- **Orchestration**: Docker Compose

---

### Data Models

The system uses the following core entities:

- **User**: Stores user information with roles (admin, lecturer, student), for now it only implicitly support those roles.
- **Room**: Represents bookable rooms with capacity, building, and floor information
- **Booking**: Manages room reservations with status tracking.
- **BookingHistory**: Audit trail for all booking status changes.

---

## Installation Guide

### Prerequisites

- **.NET SDK 8.0** or later
- **Node.js 18+** and npm
- **Docker & Docker Compose** (for infrastructure, tho optional)
- **Git**


#### **Room Endpoints**

| Method | Endpoint | Description | Auth Required | Role |
|--------|----------|-------------|---------------|------|
| GET | `/rooms` | Get all rooms | No | - |
| GET | `/rooms/search` | Search rooms by criteria | No | - |
| GET | `/rooms/{id}` | Get room by ID | No | - |
| POST | `/rooms` | Create a new room | Yes | Admin |
| PUT | `/rooms/{id}` | Update room information | Yes | Admin |
| DELETE | `/rooms/{id}` | Delete a room | Yes | Admin |

---

#### **Booking Endpoints**

| Method | Endpoint | Description | Auth Required | Role |
|--------|----------|-------------|---------------|------|
| GET | `/bookings` | Get bookings (all for admin, own for users) | Yes | All |
| GET | `/bookings/{id}` | Get booking details | Yes | All |
| POST | `/bookings` | Create a new booking | Yes | Student/Lecturer |
| PUT | `/bookings/{id}` | Update booking status | Yes | Admin |
| DELETE | `/bookings/{id}` | Cancel a booking | Yes | Owner/Admin |

---

## Contributing

**Author**: Quackeyikz

> The Budget Programmer  
> _I'm more into Frontend anyway._

### Repository Links

- **Backend**: [https://github.com/Quackeyikz/2026-Allocella-backend](https://github.com/Quackeyikz/2026-Allocella-backend)
- **Frontend**: [https://github.com/Quackeyikz/2026-Allocella-frontend](https://github.com/Quackeyikz/2026-Allocella-frontend)
- **Infrastructure**: [https://github.com/Quackeyikz/2026-Allocella-infrastructure](https://github.com/Quackeyikz/2026-Allocella-infrastructure)
- **Documentation**: [https://github.com/Quackeyikz/2026-Allocella-docs](https://github.com/Quackeyikz/2026-Allocella-docs)
- **Mobile**: [https://github.com/Quackeyikz/2026-Allocella-mobile](https://github.com/Quackeyikz/2026-Allocella-mobile)

---

## License

This project is for educational purposes only.
(I don't know about licensing, so it is what it is.)

_P.S I'm considering to use MIT License_
