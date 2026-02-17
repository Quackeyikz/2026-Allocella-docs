# Changelog

All notable changes to Allocella will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial repository setup
- Project structure and organization
- CHANGELOG.md created

---

## [1.0.0] - 2026-02-17

**MVP: Minimum Viable Product** - Initial Version (Unstable)

Initial structure for the Allocella frontend project using React, TypeScript, and Vite. This version introduces foundational configuration, documentation, and the first implementation of routing and navigation.

### Added

**Frontend - Project Initialization & Configuration**
- `package.json` with dependencies for React, TypeScript, Vite, TailwindCSS, React Router, Axios, and icons
- Scripts for development, build, linting, and preview
- `.env.example` to define `VITE_API_BASE_URL` for API endpoint configuration
- `index.html` as the entry point for the Vite-powered React app

**Frontend - Tooling & Linting**
- `eslint.config.js` with recommended settings for JavaScript, TypeScript, React Hooks, and Vite
- `postcss.config.js` to enable TailwindCSS and autoprefixer for CSS processing

**Frontend - Styling**
- Global styles in `src/index.css` with TailwindCSS and Bootstrap Icons imports
- Base CSS file `src/App.css` for layout and component styles

**Frontend - Documentation**
- Updated `README.md` with project description, setup instructions, package installation notes, and contribution guidelines
- Setup guide for React + TypeScript + Vite with advanced ESLint configuration recommendations

**Frontend - Initial App Structure & Routing**
- `src/App.tsx` with React Router v6+ setup and protected routes logic
- Initial page routes: login, registration, dashboard, rooms, bookings, and admin bookings
- Responsive Navbar component with dynamic menu items based on user role and logout functionality
- `src/main.tsx` as the React entry point

**Backend - API Endpoint Implementation**
- `AuthController` with endpoints for user authentication (register, login, profile, admin check)
- `RoomsController` with full CRUD operations for room management
- `BookingsController` with endpoints for booking management (creation, retrieval, update, deletion, and status changes)
- Role-based authorization and error handling across all controllers

**Backend - Data Transfer Objects (DTOs)**
- Authentication DTOs: `LoginRequest`, `RegisterAccountRequest`, `AuthResponse`, `UserInfo`
- Booking DTOs: `BookingCreateRequest`
- Validation and structured request/response payloads

**Backend - Project and Environment Configuration**
- `.env.example` for environment variables including database and JWT configuration
- Updated project file with required NuGet packages for database access, authentication, and API documentation

**Backend - Testing & Documentation**
- HTTP file for testing API endpoints locally
- Swagger integration for API documentation

---

~Quackeyikz :P