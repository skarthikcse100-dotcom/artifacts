# Wedding Event Management Web Application

[![React](https://img.shields.io/badge/Frontend-React.js-61DAFB?style=flat-square&logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Bundler-Vite-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Storage](https://img.shields.io/badge/Persistence-LocalStorage%20%7C%20MySQL%20Ready-4479A1?style=flat-square&logo=mysql)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/Status-Production%20Frontend%20Ready-success?style=flat-square)]()

An enterprise-grade, frontend-focused **React.js** application engineered for end-to-end wedding and event management. Built with a modular Role-Based Access Control (RBAC) architecture supporting **Customer**, **Admin**, **Vendor**, and **Staff** portals. The application operates seamlessly out-of-the-box using persistent client-side storage (`localStorage`) and includes a normalized relational schema (`server/schema.sql`) for immediate REST API and MySQL backend integration.

---

## Table of Contents

1. [Project Maintainer](#project-maintainer)
2. [System Architecture & Portals](#system-architecture--portals)
3. [Key Features](#key-features)
4. [Technology Stack](#technology-stack)
5. [Authentication & Demo Credentials](#authentication--demo-credentials)
6. [Database Schema & Production Migration](#database-schema--production-migration)
7. [Quick Start & Launch (`npm run dev`)](#quick-start--launch-npm-run-dev)

---

## Project Maintainer

- **Name:** S. Karthik
- **Contact:** +91 9159421460
- **Email:** s.karthik10cse@gmail.com
- **Location:** Cuddalore (Dt), Sethiyathope Post, Main Road, Allur - 608702

---

## System Architecture & Portals

The platform enforces strict role-based routing and state isolation across four operational portals:

| Portal | Primary Responsibility | Key Capabilities |
| :--- | :--- | :--- |
| **Customer Portal** | Event Planning & Booking | Service discovery, booking creation, budget allocation, checklist tracking, seating arrangement, and PDF invoicing |
| **Admin Portal** | Platform Governance | User & vendor management, staff attendance/location tracking, catalog control, payment auditing, and analytics |
| **Vendor Portal** | Service Fulfillment | Service catalog publishing, real-time booking visibility, and date-wise availability management |
| **Staff Portal** | On-Site Event Operations | New staff onboarding with auto-location/date logging, returning staff quick-login, and assigned zone execution |

---

## Key Features

### 1. Role-Based Authentication & Protected Routes
- **Multi-Role Access Control:** Dedicated authentication flows and protected route guards for Customer, Admin, Vendor, and Staff accounts.
- **Dual-Mode Staff Authentication Workflow:**
  - **New Staff Onboarding (Registration):** First-time staff members register by providing **Staff Name**, **Email ID**, **Password**, and **Confirm Password**. Upon validation and entry, the system automatically captures the **Staff Name**, logs the **Entry Date**, and assigns/updates the **Event Place/Zone** inside the Event Management roster.
  - **Returning Staff Express Login:** Previously registered staff members authenticate directly by entering their **Staff Name** and **Email ID**, granting immediate access to their assigned venue details and operational tasks.

### 2. Customer Event Management Suite
- **Vendor & Service Catalog:** Structured listings across **Decor**, **Catering**, **Photography**, **CCTV**, and **Invitations**.
- **Booking Lifecycle Management:** Real-time booking creation, item selection, status tracking, and modification.
- **Dynamic Budget Calculator:** Automated category-wise budget distribution and expense tracking.
- **Payment Ledger & PDF Invoicing:** Complete payment history with instant client-side PDF invoice generation using `jsPDF`.
- **Wedding Checklist & Event Calendar:** Milestone task tracker synchronized with a master event calendar.
- **Interactive Seating Planner:** Table capacity management and guest-to-table assignment matrix.

### 3. Administrative & Vendor Operations
- **Centralized Admin Dashboard:** Full CRUD control over users, vendors, catalogs, bookings, payments, reports, and live staff deployment logs (Staff Name, Entry Date, and Assigned Event Place).
- **Vendor Management Console:** Self-service listing creation, incoming booking alerts, and calendar availability toggles.

---

## Technology Stack

- **Frontend Library:** React.js (Functional Components, Hooks, Context API)
- **Build Tool:** Vite
- **Client Storage:** Browser `localStorage` (Zero-backend immediate execution)
- **Document Engine:** `jsPDF` (Client-side printable/downloadable PDF invoices)
- **Target Backend Stack (Production):** Node.js, Express.js, MySQL2, JSON Web Tokens (JWT)

---

## Authentication & Demo Credentials

### Pre-Configured Demo Accounts

| Role | Email ID | Password | Authentication Method |
| :--- | :--- | :--- | :--- |
| **Customer** | `customer@demo.com` | `demo123` | Standard Email + Password |
| **Admin** | `admin@demo.com` | `demo123` | Standard Email + Password |
| **Vendor** | `vendor@demo.com` | `demo123` | Standard Email + Password |
| **Staff (Demo)** | `staff@demo.com` | *N/A* | Returning Staff Login (`Staff Name` + `Email ID`) |

### Staff Portal Operational Flows

1. **New Staff Entry:**
   - Select **Staff Portal** -> **New Staff Registration**.
   - Submit **Staff Name**, **Email ID**, **Password**, and **Confirm Password**.
   - System verifies password confirmation, persists the record, and automatically appends **Staff Name**, **Entry Date**, and **Assigned Event Place** to the Event Management registry.
2. **Existing Staff Login:**
   - Select **Staff Portal** -> **Returning Staff Login**.
   - Enter registered **Staff Name** and **Email ID** to enter the portal directly.

---

## Database Schema & Production Migration

While the frontend runs standalone via `localStorage` for rapid evaluation and UI/UX demonstration, a complete relational database schema is included at `server/schema.sql` for enterprise deployment.

### MySQL Initialization

```bash
mysql -u root -p < server/schema.sql

install defendency
base
npm  install.


Run developement
server base
npm run dev

