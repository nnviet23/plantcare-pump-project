# Frontend Reference

The frontend is built with **React** and **Vite**, organized by feature modules under `frontend/src/`.

## Directory Structure

```text
frontend/
├── src/
│   ├── context/
│   │   └── AuthContext.jsx         # Auth state, token persistence, Socket.IO lifecycle
│   ├── features/
│   │   ├── auth/                   # LoginPage, RegisterPage, VerifyOtpPage, layout
│   │   ├── smartfarm/              # SmartFarm.jsx, useFarm.js, ChatConversation.jsx,
│   │   │                           # FeatureSearch.jsx, farmUtils.js
│   │   ├── dashboard/              # Dashboard styles/page
│   │   ├── control/                # Control styles/page
│   │   ├── history/                # History styles/page
│   │   └── chatbot/                # Chatbot styles/page
│   ├── services/
│   │   ├── apiClient.js            # Base Axios client
│   │   ├── realtimeApi.js          # Auth-aware Axios instance & Socket.IO client
│   │   ├── pumpService.js          # Pump API helpers
│   │   ├── sensorService.js        # Sensor API helpers
│   │   └── socketService.js        # Socket.IO helpers
│   ├── shared/
│   │   ├── components/             # ProtectedRoute, Header, Footer
│   │   └── layouts/                # MainLayout
│   ├── App.jsx                     # Application routes
│   ├── main.jsx                    # React entry point
│   └── index.css                   # Global styles
├── index.html
├── package.json
└── vite.config.js
```

## Routing & State Flow

- **Authentication:** `AuthContext.jsx` manages the JWT token and user session, connecting Socket.IO on login and disconnecting on logout or `auth-expired` events emitted by `realtimeApi.js`.
- **Route Protection:** `ProtectedRoute.jsx` guards authenticated SmartFarm routes and redirects unauthenticated users to `/login`.
- **Real-Time Data (`useFarm.js`):** Fetches initial sensor data, settings, and watering logs via `Promise.allSettled`, subscribes to Socket.IO updates, and falls back to periodic polling with `AbortController` cleanup on unmount.
