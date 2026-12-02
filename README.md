# StayEase – Hotel Room Booking Management System
### Software Requirements Specification (SRS) · Requirements Engineering Project

![Course](https://img.shields.io/badge/Course-Software%20Requirement%20Engineering-1f3b73)
![Standard](https://img.shields.io/badge/Format-IEEE--style%20SRS-2e7d32)
![UML](https://img.shields.io/badge/UML-draw.io-f08705)
![Prototype](https://img.shields.io/badge/Prototype-Figma-a259ff)
![Estimation](https://img.shields.io/badge/Estimation-COCOMO-555)

StayEase is a web platform that lets guests in Bangladesh find and book hotel rooms online, gives hotels and private hosts a place to list rooms, and lets admins run the platform. It uses local payment methods (bKash and SSLCommerz).

In this project we **took StayEase from a problem statement to a full requirements and design package**. The package includes a complete SRS, prioritized functional and non-functional requirements, four UML/ER diagrams, a data dictionary, a COCOMO cost estimate, and **13 high-fidelity Figma screens** covering all three user roles.

> 📄 **Full report:** [`docs/StayEase_SRS_Report.pdf`](docs/StayEase_SRS_Report.pdf) (28 pages)

---

## 🎯 The Problem

Most small and mid-size hotels in Bangladesh still take bookings by phone, walk-in, or informal arrangement. That leads to:

- **Double bookings** and lost revenue for hosts
- **No real-time visibility** of availability or prices for guests
- **High commissions** on global platforms such as Booking.com, which are also not built around local payment habits

## 💡 The Solution

A single, transparent-commission web platform with three subsystems:

| Subsystem | Who uses it | What it does |
|---|---|---|
| **Guest Portal** | Travelers, families, business guests | Search by location and dates, filter and sort, book, pay with bKash or SSLCommerz, review stays |
| **Host Portal** | Hotel owners and room hosts | Create listings, manage the availability calendar, set seasonal pricing, track revenue and occupancy |
| **Admin Panel** | Platform administrators | Approve listings and hosts, moderate users and reviews, resolve disputes, export reports |

---

## 🛠️ What I Did and How

### 1. Requirements Elicitation and Analysis
- Analyzed the local hotel-booking problem and benchmarked **Booking.com** (guest booking flow) and **Airbnb** (host listing and calendar management).
- Defined business objectives, **3 user classes** (each with its own technical level, usage frequency, and privileges), and the operating environment.
- Documented the design constraints: MySQL 8.0, HTTPS/TLS, bcrypt password hashing, a 5 MB / 10-image upload limit, and a target of 2,500 concurrent users.

### 2. Functional Requirements: 8 features, 40 "shall" statements
Each feature was **scored for Benefit, Penalty, Cost, and Risk** to set its priority:

| # | Feature | Priority |
|---|---|---|
| 1 | User Authentication & Login (RBAC, email verification, lockout, session expiry) | High |
| 2 | Room Search & Discovery (filters, sorting, map view) | High |
| 3 | Room Booking & Payment (cost breakdown, bKash/SSLCommerz, cancellation policies) | High |
| 4 | Room Listing Management for hosts (photos, seasonal pricing, availability calendar) | High |
| 5 | Booking Management | High |
| 6 | Admin Dashboard & Moderation | High |
| 7 | Review & Rating System | Medium |
| 8 | Notification System (email and SMS) | Medium |

### 3. Non-Functional (Quality) Requirements
Every quality requirement was written so it can be measured and tested:
- **Performance:** pages load in under 3 s and search results return in under 2 s with 2,500 concurrent users
- **Reliability:** 99.5% uptime; **atomic booking and payment transactions** with rollback, so there are no partial bookings or double charges
- **Usability:** a first-time user can complete a booking within 5 minutes of registering
- **Security, Maintainability, Scalability** (horizontal scaling plus a CDN), **Interoperability**

### 4. Project Estimation (COCOMO)
Basic COCOMO for a **semi-detached** project of about 9,000 SLOC:

```
Effort      = 3.0 × (9)^1.12      ≈ 35.15 person-months
Duration    = 2.5 × (35.15)^0.35  ≈ 8.69 months
Team size   = 35.15 / 8.69        ≈ 4 developers
```

### 5. System Modeling (UML and ER)
All diagrams were built in **draw.io**. The editable `.drawio` source files are in [`diagrams/`](diagrams/).

| Class Diagram | Use Case Diagram |
|---|---|
| ![Class Diagram](diagrams/class-diagram.png) | ![Use Case Diagram](diagrams/use-case-diagram.png) |
| **ER Diagram** | **Activity Diagram (Room Booking)** |
| ![ER Diagram](diagrams/er-diagram.png) | ![Activity Diagram](diagrams/activity-diagram.png) |

### 6. Data Dictionary
Defined **9 entities** (Host, Guest, Admin, Rooms, Booking, Billing, History, Check-In, Check-Out), with data types, sizes, validation rules, and primary/foreign keys. See [`docs/Data_Dictionary.docx`](docs/Data_Dictionary.docx).

### 7. UI/UX Prototyping (Figma)
Designed **13 high-fidelity screens** across the three portals. Each one maps back to specific functional requirements.

| Guest: Homepage | Guest: Search Results | Guest: Room Details |
|---|---|---|
| ![](screenshots/guest-homepage.png) | ![](screenshots/guest-search-results.png) | ![](screenshots/guest-room-details.png) |
| **Host: Dashboard** | **Host: Booking Calendar** | **Host: Revenue** |
| ![](screenshots/host-dashboard.png) | ![](screenshots/host-booking-calendar.png) | ![](screenshots/host-revenue-dashboard.png) |
| **Admin: Dashboard** | **Admin: Listing Moderation** | **Admin: Reports** |
| ![](screenshots/admin-dashboard.png) | ![](screenshots/admin-listing-moderation.png) | ![](screenshots/admin-reports.png) |

All 13 screens are in [`screenshots/`](screenshots/). The source `.fig` files are in [`prototypes/`](prototypes/) and can be imported into Figma.

---

## 🧠 Skills Demonstrated

`Requirements Elicitation` · `IEEE-style SRS Writing` · `Functional & Non-Functional Requirements` · `Requirement Prioritization` · `UML Modeling (Class, Use Case, Activity)` · `ER Modeling` · `Data Dictionary Design` · `COCOMO Estimation` · `UI/UX Prototyping (Figma)` · `RBAC & Security Requirements` · `Technical Documentation`

**Tools:** draw.io · Figma · Microsoft Word

---

## 📁 Repository Structure

```
├── docs/
│   ├── StayEase_SRS_Report.pdf        # Final SRS report (submitted version)
│   ├── StayEase_SRS_Source.docx       # Editable SRS source
│   ├── Data_Dictionary.docx           # Entity and attribute definitions
│   └── COCOMO_Effort_Estimation.docx  # Effort, time, and staffing estimate
├── diagrams/                          # UML and ER diagrams (.png + editable .drawio)
├── prototypes/                        # Figma source files (Guest, Host, Admin)
└── screenshots/                       # 13 exported UI screens
```

---

## 👥 Team

Group 06, Section C · Software Requirement Engineering · **American International University-Bangladesh (AIUB)** · Spring 2025–26

| Name | Contribution |
|---|---|
| **Md. Wasik Billah** | 20% |
| Md. Fyruj Basher | 20% |
| Md Najmul Zaman Ifty | 20% |
| Md. Imdadul Hasan (Ayon) | 20% |
| Hussain Mohammad Ricon | 20% |

<!-- TIP: Add one line about your own part here, e.g. "My focus: Admin subsystem requirements, ER diagram and Admin Figma screens." Recruiters look for this. -->

> This is an academic requirements-and-design project. It contains specifications, models, and prototypes, not a deployed implementation. The requirements were later used as the basis for a full Software Test Plan in the Software Quality Assurance & Testing course.
