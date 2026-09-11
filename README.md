# 🛵 UnScoot Application

[![Expo SDK](https://img.shields.io/badge/Expo-SDK%2052-000000?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.81.5-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%2015-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**UnScoot** is a robust, on-demand campus mobility and micro-logistics platform engineered specifically for **Universitas Sebelas Maret (UNS)** and the surrounding **Surakarta (Solo)** region. Powered by **React Native (Expo)** on the frontend and **Supabase (PostgreSQL)** on the backend, UnScoot provides a tailored transportation and delivery ecosystem optimized for students, faculty, and local businesses.

---

## 📑 Table of Contents

1. [System Overview](#-system-overview)
2. [Core Service Modules](#-core-service-modules)
3. [Key Capabilities & Technical Features](#-key-capabilities--technical-features)
4. [Technical Architecture & Tech Stack](#-technical-architecture--tech-stack)
5. [Database Schema & Entity Relationship Diagram](#-database-schema--entity-relationship-diagram)
6. [Repository Structure](#-repository-structure)
7. [Performance Benchmarks](#-performance-benchmarks)
8. [Installation & Local Setup](#-installation--local-setup)
9. [Utility & Maintenance Tools](#-utility--maintenance-tools)
10. [Academic Context & License](#-academic-context--license)

---

## 🌐 System Overview

UnScoot directly addresses the unique mobility and logistical needs of the UNS campus ecosystem (spanning Kentingan, Kleco, and Pabelan campuses). Built to offer an affordable, community-driven alternative to commercial ride-hailing applications, UnScoot connects students directly with local drivers and warung vendors across Solo.

### Target Demographics & Coverage
* **Primary Audience**: UNS Students (*Mahasiswa*), Lecturers, Staff, and Campus Community.
* **Geographic Scope**: Surakarta City, Jebres, Kentingan, Kleco, and adjacent districts (Kartasura, Palur).
* **Identity Verification**: Built-in NIM UNS validation (`isNimMahasiswaUNS`) for verified student status.

---

## 📦 Core Service Modules

| Service | Symbol | Description | Key Capabilities |
| :--- | :---: | :--- | :--- |
| **ScootRide** | 🛵 | Campus & regional ride-hailing | Dynamic driver dispatch, location pickup/drop-off, fare calculation. |
| **ScootFood** | 🍜 | Food & beverage delivery | Partner warung menu browsing, customized food orders, status tracking. |
| **ScootSend** | 📦 | Micro-logistics & document delivery | Campus intra-building & city package transfers with recipient verification. |

---

## ✨ Key Capabilities & Technical Features

### 1. Real-Time Communication & Messaging Engine
* **Supabase Realtime WebSockets**: Instant message streaming across `chat_ride`, `chat_food`, and `chat_send` channels.
* **Media & Image Sharing**: In-app image attachment uploading powered by Supabase Storage (`uploadChatImage.js`).
* **Live Order Lifecycle Sync**: Instant status notifications (`pending` → `accepted` → `completed` / `cancelled`).

### 2. Geolocation & Interactive Mapping Services
* **React Native Maps Integration**: Precise coordinate selection customized for Surakarta's urban & campus road networks.
* **Interactive Pickers & Polylines**: Visual route display and pick-up/drop-off location resolution.
* **Reverse Geocoding**: Address resolution for human-readable campus building names.

### 3. Dual-Role Authentication & Security
* **Role-Based Access Control (RBAC)**: Strict segregation between `Customer` and `Driver` view states and database security policies.
* **NIM Validation**: Automated student identification check against UNS database patterns.
* **Profile Management**: Profile picture upload (`uploadProfileImage.js`) and account management.

### 4. Automated Transactional Mail Gateway
* **Brevo SMTP Integration**: Relayed via `nodemailer` for automated receipts, registration OTPs, and email verifications (`test-brevo-smtp.js`).

---

## 🛠 Technical Architecture & Tech Stack

```
+-------------------------------------------------------------------+
|                        UnScoot Client App                         |
|         (React Native 0.81.5 + Expo SDK 52 + Expo Router v6)      |
+---------------------------------+---------------------------------+
                                  |
            +---------------------+---------------------+
            |                                           |
            v                                           v
+-----------------------+                   +-----------------------+
|  Supabase BaaS Engine |                   |   Brevo Mail Relay    |
| - PostgreSQL 15 DB    |                   | - Transactional Mail  |
| - Auth (JWT & Edge)   |                   | - SMTP Gateway        |
| - Storage (Buckets)   |                   | - Nodemailer Node Client|
| - Realtime WebSockets |                   +-----------------------+
+-----------------------+
```

* **Frontend Framework**: React Native v0.81.5 with Expo SDK 52.
* **Navigation & Routing**: Expo Router v6 (File-based routing system).
* **Backend Platform (BaaS)**: Supabase.
  * **Database**: PostgreSQL 15.
  * **Authentication**: Supabase Auth (JWT & Custom Edge Functions).
  * **Storage**: Supabase Storage for profile and chat media files.
* **Email Gateway**: Brevo SMTP via Nodemailer.
* **Primary Language**: TypeScript / JavaScript (ES6+).

---

## 📊 Database Schema & Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ SCOOT_RIDE : places
    CUSTOMER ||--o{ SCOOT_FOOD : orders
    CUSTOMER ||--o{ SCOOT_SEND : sends
    DRIVER ||--o{ SCOOT_RIDE : accepts
    DRIVER ||--o{ SCOOT_FOOD : delivers
    DRIVER ||--o{ SCOOT_SEND : transports

    SCOOT_RIDE ||--o{ CHAT_RIDE : contains
    SCOOT_FOOD ||--o{ CHAT_FOOD : contains
    SCOOT_SEND ||--o{ CHAT_SEND : contains

    CUSTOMER {
        uuid id PK
        string nama
        string email
        string no_hp
        string nim_mahasiswa
        string profile_picture_url
    }

    DRIVER {
        uuid id PK
        string nama
        string email
        string no_hp
        string plat_nomor
        string jenis_kendaraan
        string status_aktif
    }

    SCOOT_RIDE {
        uuid id PK
        uuid id_customer FK
        uuid id_driver FK
        string lokasi_jemput
        string lokasi_tujuan
        numeric harga
        string status
        timestamp tanggal
    }

    SCOOT_FOOD {
        uuid id PK
        uuid id_customer FK
        uuid id_driver FK
        string nama_resto
        string detail_pesanan
        numeric total_harga
        string status
        timestamp tanggal
    }

    SCOOT_SEND {
        uuid id PK
        uuid id_customer FK
        uuid id_driver FK
        string nama_penerima
        string lokasi_ambil
        string lokasi_tujuan
        numeric harga
        string status
        timestamp tanggal
    }
```

---

## 📁 Repository Structure

```
UnScoot-FINAL/
├── app/                        # Expo Router Navigation & Screen Hierarchy
│   ├── index.tsx               # Application Entrypoint / Auth Dispatcher
│   ├── _layout.tsx             # Root Provider & Navigation Stack Layout
│   └── screens/                # User Flow Screen Definitions
│       ├── auth/               # Login, Customer & Driver Registration, Role Selection
│       ├── customer/           # Customer Home, Active Orders, History, Edit Profile
│       └── driver/             # Driver Portal, Accept Jobs, Order History, Status Toggle
├── src/                        # Core Application Logic & Services
│   ├── core/                   # Application Configs & Shared Constants
│   ├── database/               # Supabase API Handlers & Database Helpers
│   │   ├── scootRideOrders.js  # ScootRide CRUD & Status Handlers
│   │   ├── chatScootRide.js    # Realtime Chat API for ScootRide
│   │   ├── chatScootFood.js    # Realtime Chat API for ScootFood
│   │   ├── chatScootSend.js    # Realtime Chat API for ScootSend
│   │   ├── isNimMahasiswaUNS.js# UNS Student Identification Rule Logic
│   │   └── uploadProfileImage.js # Storage Bucket Image Uploader
│   ├── notifications/          # Push Notification Dispatchers
│   ├── services/               # External API Connections
│   └── utils/                  # Geolocation & Formatting Utilities
├── supabase/                   # Supabase Infrastructure & Database Migrations
│   ├── config.toml             # Supabase CLI Project Configuration
│   └── migrations/             # SQL DDL Scripts & Constraint Fixes
├── assets/                     # Application Icons, Fonts & Static Media
├── check_db.js                 # Complete Supabase Database Integrity Auditor
├── check_schema.js             # Table Schema & Column Layout Inspector
├── test-brevo-smtp.js          # Brevo SMTP Connectivity & Email Tester
├── add-back-buttons.js         # Automated UI Helper Component Utility
├── delete-test-order.js        # Test Order Purging Utility
├── package.json                # Project Dependencies & NPM Scripts
├── tsconfig.json               # TypeScript Compiler Configuration
└── .env.example                # Environment Variables Configuration Template
```

---

## 📈 Performance Benchmarks

The UnScoot backend and database infrastructure underwent automated stress and load testing to simulate peak campus demand.

* **Testing Environment**: Production Supabase Instance
* **Simulation Tool**: Node.js Automated Stress Testing Suite

| Metric | Measured Value | Operational Context |
| :--- | :---: | :--- |
| **Max Concurrent Users** | **600** | Sustained load during peak UNS class transition hours. |
| **Average Response Latency** | **< 100ms** | Standard read/write operations (Chat, Order Status). |
| **Request Throughput** | **8.1 req/s** | Average request processing frequency under stress. |
| **Success Rate** | **95.67%** | Successful transaction rate under peak concurrent load. |

---

## 🚀 Installation & Local Setup

### Prerequisites
* **Node.js**: v18.x or higher installed.
* **npm** or **yarn** package manager.
* **Expo Go App** (available on iOS App Store & Android Google Play) or an Android/iOS Emulator.

### Step 1: Clone Repository
```bash
git clone https://github.com/Start-Z/UnScoot.git
cd UnScoot-FINAL
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Environment Configuration
Create a `.env` file in the root directory by copying the template file:
```bash
cp .env.example .env
```
Fill in your Supabase credentials and Brevo SMTP settings:
```env
EXPO_PUBLIC_SUPABASE_URL=https://your-supabase-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
BREVO_SMTP_USER=your-brevo-smtp-username
BREVO_SMTP_PASS=your-brevo-smtp-password
```

### Step 4: Run Development Server
```bash
npx expo start -c
```
Scan the displayed QR code with the **Expo Go** app on your phone, or press `a` for Android Emulator / `i` for iOS Simulator.

---

## 🛠 Utility & Maintenance Tools

The repository contains several CLI diagnostic and auditing scripts:

* **Audit Complete Database State**:
  ```bash
  node check_db.js
  ```
  *Generates `supabase_audit_report.json` containing live statistics across all customer, driver, order, and chat tables.*

* **Inspect Table Schema Definitions**:
  ```bash
  node check_schema.js
  ```
  *Outputs column keys and sample row payloads to `schema_check.json`.*

* **Test Brevo SMTP Configuration**:
  ```bash
  node test-brevo-smtp.js
  ```
  *Verifies SMTP relay authentication and sends a verification test email.*

---

## 🎓 Academic Context & License

* **Course**: Desain Aplikasi Big Data (Big Data Application Design) - Semester 5
* **Institution**: Universitas Sebelas Maret (UNS), Surakarta, Indonesia
* **Repository Owner**: [Start-Z](https://github.com/Start-Z/UnScoot)
* **License**: Open-source under the [MIT License](LICENSE).

---

