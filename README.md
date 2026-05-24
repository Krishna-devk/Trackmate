# 🚗 TrackMate

**FULLY WORKING CODE IS IN THE `main` BRANCH**

[🎨 View Figma Prototype](https://www.figma.com/proto/kk1yRudVxwaC19692YoSG0/Final-Trackmate?page-id=0%3A1&node-id=1-6&viewport=2430%2C664%2C0.03&t=8SPb2DXKJbRRLjyG-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=1%3A6) | [📲 Download APK](https://drive.google.com/file/d/1bhR5LtXrFU6bB0FIbftgl_a1xW-q8gUi/view?usp=sharing)

---

## 🏆 Achievements & Recognition
- **🥇 Winner** – KIET Hackathon
- **🥇 Grand Finale Winner** – Smart India Hackathon (SIH) 
  * *Problem Statement ID:* 25082 (Ministry of Ports, Shipping and Waterways / Govt. of Kerala – NATPAC)

---

TrackMate is an award-winning, cross-platform mobile application built to modernize transit research. It automatically captures complete **trip-chain data** with user consent, enabling transportation scientists (like those at NATPAC) to perform large-scale, high-fidelity transit research and urban planning.

## ⭐ Key Features

### 📍 Automatic Trip Detection
- **Smart Background Tracking:** Continuous GPS monitoring with optimized battery consumption.
- **State Machine Detection:** Automatically identifies trip Start/End thresholds.
- **Polyline Tracing:** Real-time route rendering and precision coordinate mapping.
- **Metrics Engine:** Automated, instantaneous calculation of net distance and true duration.

### 📌 Manual Trip Enrichment
Allows commuters to easily review and complete critical demographic and intent metrics:
- Trip sequencing number
- Origin & destination geocoding
- Temporal bounds (exact start & end times)
- Multi-modal travel selection (bus, rail, auto, walking, etc.)
- Commute purpose, frequency, and companion count
- Micro-transaction tracking (exact cost incurred)

### 🗺 Google Maps SDK Integration
- Dynamic route rendering and bounding-box adjustment.
- Real-time distance matrix API calculations.
- Integrated auto-suggest places and interactive location picker.

### 📶 Resilience & Sync (Offline Mode)
- Local cache fallback using SQLite / SharedPreferences.
- Auto-sync architecture that seamlessly flushes data to the server when network connectivity is restored.

### 📤 Secure API Architecture
- Token-based JWT authentication.
- Atomic payload uploads for trip histories.
- Graceful degradation and network error handling.

---

## 🛠 Tech Stack
- **Framework:** Flutter 3.x (Cross-Platform iOS/Android)
- **Language:** Dart
- **State Management:** GetX
- **Networking:** REST API (Secure HTTPS client)
- **Mapping:** Google Maps Flutter SDK
- **Hardware Interaction:** Background Location Services API
- **Persistence:** Local Storage (SharedPreferences / SQLite)

---

## 📸 Application Preview
* (Optional: Add screenshots or GIFs here to showcase your UI/UX!) *
- Trip Tracking Dashboard
- Manual Trip Entry Form
- Historical Trip Ledger
- Interactive Maps Interface

---
