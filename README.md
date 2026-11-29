# CineBook: Production-Grade Cinema Management & Ticketing Suite

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-blue.svg)](https://github.com/abinavgt/CineBook)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Web-purple.svg)](https://github.com/abinavgt/CineBook)

CineBook is an enterprise-grade, full-stack MERN (MongoDB, Express.js, React.js, Node.js) cinema management platform built for modern multiplex theater chains. It combines a cinematic web application for moviegoers with an Executive Control Center, Smart IoT Gate Telemetry, ANPR Parking Automation, and CineClub Loyalty Rewards.

---

## Architecture Diagram (Excalidraw Blueprint Format)

```text
+===================================================================================+
|                                CLIENT TIER (React.js)                             |
+===================================================================================+
|                                                                                   |
|  +---------------------------+  +--------------------------+  +-----------------+  |
|  |    Customer Web Portal    |  |    Loyalty & Commerce    |  |  Admin Console  |  |
|  |                           |  |                          |  |                 |  |
|  | - Movie Catalog & Search  |  | - CineClub Loyalty Point |  | - Show Scheduler|  |
|  | - 2D/3D Auditorium Layout |  | - Digital Gift Cards     |  | - Sales Analytics|  |
|  | - Dynamic Seat Selection  |  | - In-Seat Pantry Orders  |  | - QR Scanner    |  |
|  | - Checkout & E-Tickets    |  | - Watchlist Manager      |  | - IoT Telemetry |  |
|  +---------------------------+  +--------------------------+  +-----------------+  |
|                                |                                                  |
+--------------------------------|--------------------------------------------------+
                                 | HTTPS / RESTful JSON APIs
                                 v
+===================================================================================+
|                           APPLICATION TIER (Node.js & Express)                    |
+===================================================================================+
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | Router & Middlewares: CORS, Rate Limiting, JSON Body Parser, JWT Auth Guard |  |
|  +-----------------------------------------------------------------------------+  |
|                                |                                                  |
|      +-------------------------+-------------------------+                        |
|      |                         |                         |                        |
|      v                         v                         v                        |
|  +-----------------------+ +-----------------------+ +--------------------------+ |
|  | Core Controllers      | | Business Engines      | | Hardware Simulation      | |
|  |                       | |                       | |                          | |
|  | - Auth (JWT/Bcrypt)   | | - Seat Hold & Expiry  | | - Turnstile QR Gate      | |
|  | - Movie & Showtimes   | | - Dynamic Seat Lock   | | - ANPR Parking Barrier   | |
|  | - Booking & Invoicing | | - Analytics Collector | | - Under-Seat Weight Grid | |
|  | - Concession & Snacks | | - Revenue Reporting   | | - Smart Lighting / HVAC  | |
|  +-----------------------+ +-----------------------+ +--------------------------+ |
|                                |                                                  |
+--------------------------------|--------------------------------------------------+
                                 | Mongoose ODM
                                 v
+===================================================================================+
|                                DATA TIER (MongoDB Atlas)                          |
+===================================================================================+
|                                                                                   |
|  [(Users)]    [(Movies)]    [(Shows)]    [(Bookings)]    [(Snacks)]    [(IoT)]    |
|                                                                                   |
+===================================================================================+
```

### Flowchart Representation

```mermaid
graph TD
    subgraph Client["Client Tier (React v18)"]
        UI[Customer Web Portal]
        SeatMap[Interactive 2D/3D Seat Map]
        AdminUI[Admin Dashboard & Scanner]
    end

    subgraph Server["Backend Tier (Node.js / Express)"]
        Gateway[Express REST API Gateway]
        AuthGuard[JWT Auth & RBAC Security]
        BookingEngine[Seat Hold & Booking Engine]
        IoTEngine[IoT Telemetry Simulator]
    end

    subgraph Database["Data Tier (MongoDB)"]
        DB[(MongoDB Database)]
    end

    UI --> Gateway
    SeatMap --> Gateway
    AdminUI --> Gateway
    Gateway --> AuthGuard
    AuthGuard --> BookingEngine
    AuthGuard --> IoTEngine
    BookingEngine --> DB
    IoTEngine --> DB
```

---

## Key Platform Features

### 1. Customer Cinema Web Portal
* **Dark Glassmorphism Interface**: Designed with a focused dark mode aesthetic, high-contrast neon accents, and smooth micro-animations.
* **Spotlight Global Search (`Ctrl+K` / `Cmd+K`)**: Instant search overlay to locate movies, shows, and refreshments across the catalog.
* **Interactive Floorplan Seating Grid**: Auditorium seat layout featuring category-based tiered pricing (Balcony, First Class, Second Class), center aisle walkways, and quick auto-pick seat buttons (1, 2, 3, 4, 6 seats).
* **Group Seat Booking Links**: Single-click shareable booking link generator allowing groups to reserve adjacent seats in the same auditorium row.
* **Multiplex GPS Navigation**: Direct Google Maps route integration for all cinema multiplex locations.
* **In-Seat Pantry Delivery Mode**: Order refreshments and snacks to be delivered directly to a specified auditorium seat number.
* **Verified Buyer Audience Reviews**: Authenticated review system verifying user ticket purchase history.

### 2. Loyalty and Gift Card Store
* **CineClub Loyalty Wallet (`/loyalty`)**: Earn 10 CinePoints per 100 spent. Redeem points for popcorn tubs, ticket discount passes, and VIP recliner upgrades.
* **Digital E-Gift Card Store (`/gift-cards`)**: Send customizable digital movie passes with personalized gift messages and redeemable voucher codes.
* **Dedicated Watchlist Gallery (`/watchlist`)**: Dedicated watchlist tab to bookmark upcoming titles and book tickets upon release.

### 3. Smart Cinema IoT Telemetry and Hardware Console (`/admin/iot`)
* **Automated QR Turnstile Gate Relays**: Simulates microcontroller-driven access gates across multiple auditoriums and VIP lounges. QR scanning triggers hardware servo relays.
* **ANPR License Plate Parking Barrier**: Simulated optical license plate recognition reading vehicle registrations and validating active parking passes to lift entrance gates.
* **Under-Seat Pressure Sensor Grid (FSR402)**: Real-time telemetry monitoring floorplan weight sensors. Flags unbooked occupied seats during showtimes.
* **Smart Lighting and HVAC Automation**: Automated dimmer transitions controlling auditorium lighting between intermission levels and movie showtime dimming.

### 4. Executive Admin Command Center (`/admin/dashboard`)
* **Operations Dashboard**: Real-time monitoring of active movies, show schedules, audience occupancy, and box office revenue.
* **Financial Analytics Engine (`/admin/analytics`)**: Date range filtering (Today, Week, Month, All Time), box office leaderboards, theater revenue share breakdown, and PDF and CSV report exports.
* **Gate Staff Ticket Scanner (`/scanner`)**: Live camera-based QR ticket scanner and manual ticket lookup portal for multiplex gate staff.

---

## Technology Stack

### Frontend
* **Framework**: React.js (v18)
* **Styling**: Tailwind CSS with custom glassmorphism design tokens
* **HTTP Client**: Axios with centralized request/response interceptors
* **Reporting**: jsPDF and AutoTable for client-side financial audit export
* **QR Codes**: QRCode.react for encrypted ticket QR rendering

### Backend
* **Runtime**: Node.js
* **Framework**: Express.js RESTful API architecture
* **Database**: MongoDB with Mongoose ODM
* **Security & Auth**: JSON Web Tokens (JWT), Bcrypt password hashing, and Role-Based Access Control (RBAC)

---

## Project Structure

```bash
CineBook/
├── client/
│   ├── src/
│   │   ├── api.js                   # Centralized Axios API configuration
│   │   ├── App.js                   # Client routing and page registry
│   │   ├── components/              # Navigation, layout, search, and guard components
│   │   └── pages/                   # User and administrative views
│   └── package.json
│
├── server/
│   ├── controllers/                 # Analytics, booking, movie, show business logic
│   ├── models/                      # Mongoose data schemas
│   ├── routes/                      # API endpoint definitions
│   ├── middleware/                  # Authentication and authorization guards
│   └── server.js                    # Server bootstrap and database connection
│
└── README.md
```

---

## Getting Started

### Prerequisites
* Node.js (v16 or higher)
* npm or yarn
* MongoDB instance (local or MongoDB Atlas)

### 1. Clone the Repository
```bash
git clone https://github.com/abinavgt/CineBook.git
cd CineBook/Movie-Booking-System-MERN
```

### 2. Configure Backend
```bash
cd server
npm install
```

Create a `.env` file inside the `server/` directory:
```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/cinebook
JWT_SECRET=your_jwt_secret_key_here
ADMIN_PASSWORD=your_secure_admin_password
```

Start the backend server:
```bash
npm start
```

### 3. Configure Frontend
```bash
cd ../client
npm install
```

Create a `.env` file inside the `client/` directory:
```env
REACT_APP_API_URL=http://localhost:5000
```

Start the frontend development server:
```bash
npm start
```

---

## Administrative Access

For demonstration and auditing purposes:
1. Navigate to `/admin/login` or click **Admin** in the navigation bar.
2. Enter the configured administrative credentials.
3. Access operational management for shows, movies, concessions, analytics, and IoT telemetry.

---

## Contributors & Maintainers

* **Abinav** ([@abinavgt](https://github.com/abinavgt)) - Project Maintainer & Repository Owner
* **Vishal Sudha Arul** ([@VishalSudhaArul](https://github.com/VishalSudhaArul)) - Full-Stack Developer

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
