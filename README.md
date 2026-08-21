# 📊 Flask Lead Tracker & Webhook Telemetry Engine

> A lightweight, high-performance web server built to capture real-time email interaction telemetry, track link engagement, and manage campaign event state.

---

## 🏛 Architecture & Purpose

The **Lead Tracker** handles incoming HTTP webhooks and tracking pixels (`track.dt-dev.tech`) to provide instantaneous feedback on outbound outreach campaigns. It bridges the gap between dispatch infrastructure and lead engagement metrics.

[ Email Tracking Pixel ] ---> [ Flask Webhook Server ] ---> [ SQLite State Update ]

---

## ✨ Core Technical Capabilities

- **Real-Time Tracking Telemetry**: Captures zero-pixel image requests (`/track/<lead_id>`) to log exact open timestamps and update database states without disrupting the recipient's user experience.
- **Asynchronous Safe Concurrency**: Designed to handle simultaneous ping requests under heavy outbound loads with minimal memory footprint.
- **Automated Database Synchronization**: Directly updates lead statuses, open flags, and historical interaction logs inside a lightweight relational store (`leads.db`).
- **Integrated Domain Sender Pool**: Synchronized across all corporate sender identities used within the outreach infrastructure:
  - `contact@dt-dev.tech`
  - `support@dt-dev.tech`
  - `sales@dt-dev.tech`
  - `info@dt-dev.tech`
  - `hello@dt-dev.tech`
- **Embedded Logging & Diagnostics**: Suppresses redundant server noise while cleanly logging critical state changes and exception events.

---

## 🛠 Technology Stack

- **Core Runtime**: Python 3.10+
- **Web Framework**: Flask (WSGI micro-framework with Werkzeug configuration)
- **Data Persistence**: SQLite3 with connection timeouts and thread-safe execution handling
- **Protocols**: HTTP/HTTPS REST endpoints and custom image/gif payload streaming (`io.BytesIO`)

---

## 🔒 Security & Proprietary Notice

This repository contains public structural documentation. The underlying production routing parameters, secure token validation logic, and live database connectors are restricted.

### Commercial Licensing & Inquiries
For custom dashboard integrations, full source-code licensing, or enterprise deployment setups, reach out directly through any of our operational channels:
* **Contact**: `contact@dt-dev.tech`
* **Support**: `support@dt-dev.tech`
* **Sales**: `sales@dt-dev.tech`
* **Info**: `info@dt-dev.tech`
* **Primary Engineering**: `hello@dt-dev.tech`

---
*Engineered for real-time campaign analytics.*
