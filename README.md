# ECSAD Kiosk - Event Meal Ordering

<div align="center">
  <img src="logo/ECSAD_LOGO.png" alt="ECSAD Kiosk Logo" style="border-radius: 50%; width: 150px; height: 150px;">
</div><br>

> **Warning:** ECSAD Kiosk was originally developed as an internal one-day event app for the DCSAD defense. Do not share the original event deployment link or QR code publicly outside the venue.

ECSAD Kiosk makes ordering breakfast and lunch for defense panelists fast and effortless. Built for mobile browsers with Next.js, it lets panelists order directly from their phones while giving the ECSAD kitchen team a live board to prepare and serve meals. Simplicity and Speed are our two main drivers: zero sign-ups, zero passwords, and real-time order tracking.

The original working application, which was handed in and used during the one-day event, used **Supabase PostgreSQL** as its database. A separate public demo version is planned to use **SQLite for browser-local storage**, allowing visitors to explore the application without accessing or affecting the original event data.

* **Zero Friction for Panelists**

  We believe panelists shouldn't have to create an account just to get breakfast or lunch. Open the link or scan the venue QR code, enter your name, and submit your picks in seconds.

* **Device-Bound Privacy**

  Your active orders stay tied to your phone's browser automatically—no passwords or personal emails required. Edit your order anytime while it is still being reviewed.

* **Live Kitchen Board**

  Real-time updates via server-sent events let kitchen staff move orders across *Reviewing*, *Preparing*, and *Served* with a single tap.

| Panelist Entry | Breakfast Menu | Lunch Menu | Live Status | Kitchen Board |
| :---: | :---: | :---: | :---: | :---: |
| ![1](docs/screenshots/screenshot1.png) | ![2](docs/screenshots/screenshot2.png) | ![3](docs/screenshots/screenshot3.png) | ![4](docs/screenshots/screenshot4.png) | ![5](docs/screenshots/screenshot5.png) |

## How It Works

ECSAD Kiosk runs on any modern mobile or desktop web browser with no installation required.

### Panelist Flow

1. Open the event link or scan the QR code on your phone.
2. Enter your name.
3. Select your breakfast and lunch items.
4. Track your live order status (`Reviewing` → `Preparing` → `Served`) directly on your screen.

### Kitchen Staff (`/kitchen`)

Kitchen staff share a single staff login at `/kitchen` across kitchen phones.

* Orders appear in three columns: **Reviewing**, **Preparing**, and **Served**.
* Tap any order card to advance its status, or step it back if needed.
* Moving an order back to **Reviewing** allows the panelist to edit their picks again.

<div align="center">
  <img alt="Frontend: Next.js" src="https://img.shields.io/badge/Frontend-Next.js-black">
  <img alt="Original Event Database: Supabase" src="https://img.shields.io/badge/Original%20Event-Supabase%20Postgres-3ECF8E">
  <img alt="Public Demo Database: SQLite" src="https://img.shields.io/badge/Public%20Demo-SQLite-003B57">
</div>

## Menu & Order Rules

Breakfast and lunch are submitted as two separate orders, each tracked with its own status. The menu is fixed for the event.

### Breakfast

| Category | Options | Rule |
| :--- | :--- | :--- |
| **Food** | Pandesal, Pancake, Scrambled Egg | One or more |
| **Coffee** | Coffee Black, Coffee White, Coffee Mix, No Coffee | Exactly one |
| **Drink** | Water, Orange Juice | Exactly one |

### Lunch

| Category | Options | Rule |
| :--- | :--- | :--- |
| **Food** | Shanghai, Siomai Steamed, Buchi, Chicken | One or more |
| **Fruit** | Apples, Grapes, Oranges, Bananas | 0 or more |
| **Rice** | Plain Rice, Chaopan Rice | Exactly one |
| **Drink** | Coke, Royal, Water | Exactly one |

## Deployment & Setup

### Original Event Deployment

The original working application, which was handed in and used during the one-day DCSAD defense event, used **Supabase PostgreSQL** as its database.

All database access ran server-side through Next.js route handlers. The original deployment used Supabase for centralized order storage and synchronization between panelist devices and the kitchen dashboard.

This describes the original event implementation and is separate from the planned public demo.

### Local Installation

1. Clone the repository.
2. Configure the environment variables required by the version you intend to run.
3. Install dependencies and start the development server:

   ```bash
   npm install
   npm run dev
   ```

4. Open `http://localhost:3000` in your browser.

For the original event deployment, the Supabase database schema and environment configuration are documented in the repository's migration files and `.env.example`.

## Security & Venue Integrity

ECSAD Kiosk prioritizes speed and ease of access during a live event. To prevent unauthorized or duplicate orders during the defense, keep these operational guidelines in mind:

- **Keep the URL Local:** Anyone with the link can submit orders—display the original event QR code only inside the venue.
- **Avoid Clearing Browser Data:** Panelist edit access relies on local browser storage/cookies; clearing site data removes edit permissions for submitted orders.
- **No In-App Messaging or Cancellations:** There is no `Cancelled` status or chat feature; if an item runs out, kitchen staff will coordinate directly with the panelist.

## Public Demo / Sandbox Roadmap

The public demo will use **SQLite exclusively for local browser storage**. It will not connect to the original event database or require a separate hosted database.

This allows GitHub visitors to try the panelist ordering flow and `/kitchen` dashboard without affecting actual event data.

### 1. Implement Browser-Based SQLite Storage

- Integrate SQLite using SQLite WASM.
- Use the browser's Origin Private File System (OPFS) for persistent local database storage where supported.
- Store demo orders and order items locally in the visitor's browser.
- Initialize the demo database automatically when a visitor opens the application.
- Do not connect the public demo to Supabase or any other remote database.

### 2. Separate Demo Data from the Original Event Data

- Ensure the demo uses its own local database implementation.
- Keep the original event database configuration separate from the public demo.
- Do not expose original event credentials, database connection strings, or sensitive environment variables in the public deployment.
- Do not allow the public demo to access or modify original event records.

### 3. Configure Demo Kitchen Credentials

- Set `KITCHEN_STAFF_EMAIL` and `KITCHEN_STAFF_PASSCODE` in the demo deployment's environment variables to non-sensitive demo values (e.g., `demo@ecsad.local` / `demo1234`).
- Add a **Demo Credentials** section to `README.md` with the public demo URL and the `/kitchen` email and passcode so visitors can test the kitchen board.
- Ensure demo credentials are separate from the original event's staff credentials.

### 4. Adapt Order Updates for Local Storage

- Keep the panelist ordering flow and kitchen dashboard functional using the local SQLite database.
- Ensure updates to order statuses are reflected in the demo's kitchen board.
- Adapt the existing server-sent event implementation or use an appropriate local update mechanism to refresh the dashboard.
- Do not rely on cross-device synchronization for the public demo.

> **Demo Limitation:** Since SQLite is stored locally in the visitor's browser, orders are isolated to that browser and device. A visitor opening the demo on another device or browser will not see the same orders. The public demo is intended to showcase the application's functionality, not reproduce the original event's centralized multi-device environment.

### 5. Add Demo Guardrails

- Display a subtle **"Demo Mode — Orders are stored locally in this browser"** banner in the UI.
- Provide an option to clear or reset local demo data.
- Handle unsupported browser storage environments gracefully.
- Prevent accidental access to the original event database or deployment configuration.

For architecture rules, settled design decisions, and implementation constraints, see [`CONTEXT.md`](CONTEXT.md).
