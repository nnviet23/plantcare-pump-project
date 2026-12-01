# System Architecture

SmartFarm connects ESP32 hardware sensors and a water pump to a React web dashboard through a Node.js/Express backend using MQTT for device communication and Socket.IO for browser real-time updates.

## End-to-End Data Flow

```mermaid
sequenceDiagram
    participant ESP32 as ESP32 / Mock Device
    participant MQTT as MQTT Broker
    participant API as Express + mqttService
    participant DB as MongoDB
    participant UI as React Dashboard

    ESP32->>MQTT: Publish sensor telemetry
    MQTT->>API: Message received
    API->>DB: Save SensorData & evaluate AUTO rules
    API-->>UI: Emit sensor_update / logs_update (Socket.IO)
    UI->>API: POST /api/farm/pump (MANUAL control)
    API->>MQTT: Publish pump ON/OFF command
    MQTT->>ESP32: Deliver pump command
```

## Watering Modes & Safety Interlocks

- **AUTO Mode:**
  - `mqttService.js` evaluates incoming soil moisture readings against the configured threshold in `Settings`.
  - When soil moisture drops below the threshold and the water tank is above the safety cutoff, the backend triggers a 30-second watering cycle and logs it in `WateringLog`.
- **MANUAL Mode:**
  - Users can toggle the pump directly from the dashboard (`POST /api/farm/pump`).
  - Manual pump commands are rejected if the system is currently in `AUTO` mode.
- **Low-Water Safety Interlock (`<= 15%`):**
  - Both `farmController.js` and `mqttService.js` enforce a hard cutoff when the tank water level is `<= 15%`, preventing dry-run pump damage and triggering an email alert via `emailService.js`.
