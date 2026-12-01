# SmartFarm — IoT Plant Care & Automated Pump System

An end-to-end IoT and web application for monitoring soil moisture, temperature, humidity, light, and water tank levels in real time, with automated/manual pump control and an AI plant-care assistant.

## Key Features

- **Real-Time Telemetry & Control:** Streams sensor readings from ESP32 devices over MQTT and pushes live updates to the web dashboard via Socket.IO.
- **Auto & Manual Watering:** Supports threshold-based automatic watering (`AUTO` mode) and direct remote pump control (`MANUAL` mode) with a low-water safety interlock (`<= 15%` tank level cutoff).
- **AI Plant-Care Assistant:** Integrated Google Gemini chatbot with farm-context awareness and input/output guardrails.
- **Authentication & Alerts:** JWT-authenticated REST & WebSocket APIs, email OTP verification, and low-water email alerts via Nodemailer.
- **Watering History & Export:** Filterable watering logs, daily statistics, and CSV export.

## System Architecture

```mermaid
flowchart LR
    ESP32["ESP32 Sensors & Pump"] <-->|MQTT| Broker["MQTT Broker"]
    Broker <-->|mqttService| Backend["Node.js / Express + Socket.IO"]
    Backend <-->|Mongoose| DB[("MongoDB")]
    Backend <-->|REST + WebSocket| Frontend["React + Vite Dashboard"]
    Backend -->|Gemini API| AI["Google Gemini"]
    Backend -->|SMTP| Email["Email Alerts & OTP"]
```

For a detailed breakdown of data flows and safety interlocks, see [docs/architecture.md](docs/architecture.md).

## Tech Stack

- **Frontend:** React, Vite, React Router, Axios, Socket.IO Client
- **Backend:** Node.js, Express, Socket.IO, Mongoose (MongoDB), MQTT.js, Nodemailer, Google Generative AI (`@google/genai`)
- **IoT / Hardware:** ESP32 (or `backend/mockESP32.js` for local simulation)

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB instance (local or Atlas)
- MQTT Broker (e.g., HiveMQ, Mosquitto)
- Google Gemini API key (optional, for AI chatbot)

### 1. Backend Setup

```powershell
cd backend
npm install
```

Configure `backend/.env` with your environment variables (see [docs/backend.md](docs/backend.md#environment-variables) for the full list), then start the server:

```powershell
npm start
```

### 2. Frontend Setup

```powershell
cd frontend
npm install
```

Ensure `frontend/.env.development` points to your local backend:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

Start the Vite dev server:

```powershell
npm run dev
```

### 3. Health Check

Verify the backend is running and connected to MongoDB and MQTT:

```text
GET http://localhost:5000/api/health
```

A `503` response indicates that MongoDB is not yet ready.

## Documentation

- [System Architecture](docs/architecture.md) — Data flows, Auto/Manual watering logic, and safety interlocks.
- [Backend Reference](docs/backend.md) — Directory structure, environment variables, and API/Socket.IO overview.
- [Frontend Reference](docs/frontend.md) — Feature-based structure, routing, and real-time state management.
