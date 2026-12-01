# Backend Reference

The backend is built with **Node.js**, **Express**, **Mongoose**, **Socket.IO**, and **MQTT.js**, following an MVC-inspired structure with dedicated service modules.

## Directory Structure

```text
backend/
├── src/
│   ├── config/
│   │   └── services.js             # MongoDB & MQTT connection configuration
│   ├── controllers/
│   │   ├── authController.js       # Registration, OTP verification, login
│   │   ├── farmController.js       # Sensor data, pump control, settings, logs
│   │   └── chatbotController.js    # Gemini AI chatbot endpoint
│   ├── middlewares/
│   │   └── authMiddleware.js       # JWT verification middleware
│   ├── models/
│   │   ├── sensorData.js           # Sensor telemetry schema
│   │   ├── settings.js             # Watering mode & threshold schema
│   │   ├── user.js                 # User & OTP schema
│   │   └── wateringLog.js          # Pump & watering history schema
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth/*
│   │   ├── farmRoutes.js           # /api/farm/*
│   │   └── chatbotRoutes.js        # /api/chatbot/*
│   └── services/
│       ├── chatPolicy.js           # Chatbot guardrails & policy helpers
│       ├── emailService.js         # Nodemailer OTP & low-water alerts
│       ├── geminiService.js        # Google Gemini AI integration
│       ├── mqttService.js          # MQTT pub/sub & auto-watering cycle
│       └── services.js             # Shared service helpers
├── mockESP32.js                    # Local ESP32 MQTT simulator
├── package.json
└── server.js                       # Express + Socket.IO entry point
```

## Environment Variables

Configure these in `backend/.env`:

| Variable | Description |
| :--- | :--- |
| `PORT` | HTTP server port (default: `5000`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for signing JWTs |
| `CLIENT_URL` / `CORS_ORIGINS` | Allowed frontend origin(s), comma-separated |
| `MQTT_BROKER_URL` | MQTT broker URL |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | MQTT broker credentials (if required) |
| `EMAIL_USER` / `EMAIL_PASS` | SMTP credentials for OTP & alert emails |
| `GEMINI_API_KEY` | Google Gemini API key for the chatbot |

## API & Real-Time Overview

- **Health:** `GET /api/health` — Reports MongoDB and MQTT connection status (`503` if DB is disconnected).
- **Auth (`/api/auth`):** `POST /register`, `POST /verify-otp`, `POST /login`.
- **Farm (`/api/farm`, JWT-protected):** Sensor readings, `Settings` thresholds/mode, `MANUAL` pump control, and watering logs.
- **Chatbot (`/api/chatbot`, JWT-protected):** `POST /ask` — Context-aware plant-care Q&A.
- **Socket.IO:** Authenticated via JWT in the handshake; emits real-time sensor and watering log updates to connected clients.
