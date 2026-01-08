# Grasp Lab - Robotic Grasping Simulation Platform

## Overview

Grasp Lab is a web application for simulating and analyzing robotic grasping strategies. Users can run simulations with different grip strategies (Vision, Force, Hybrid), object types (Cube, Sphere, Cylinder), and materials (Metal, Plastic, Rubber). The platform records experiment results, visualizes sensor data through charts, and provides analytics on grip success rates and stability scores.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight alternative to React Router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Charts**: Recharts for data visualization (area charts, bar charts, pie charts)
- **Animations**: Framer Motion for smooth transitions
- **Build Tool**: Vite with hot module replacement

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript (compiled with tsx for development, esbuild for production)
- **API Pattern**: RESTful endpoints under `/api/*`
- **Development**: Vite middleware serves frontend, Express handles API routes

### Data Storage
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with drizzle-zod for schema validation
- **Schema Location**: `shared/schema.ts` contains table definitions
- **Migrations**: Managed via `drizzle-kit push`

### Key Data Models
- **Experiments**: Stores simulation results including strategy, object type, material, success/failure, grip stability score, sensor data (JSON array of time/force readings), and duration

### Project Structure
```
├── client/           # React frontend
│   └── src/
│       ├── components/   # UI components and panels
│       ├── pages/        # Route pages (Home, Analytics, History)
│       ├── hooks/        # Custom React hooks
│       └── lib/          # Utilities and query client
├── server/           # Express backend
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route handlers
│   ├── storage.ts    # Database access layer
│   └── db.ts         # Database connection
├── shared/           # Shared types and schemas
│   ├── schema.ts     # Drizzle table definitions
│   └── routes.ts     # API route type definitions
└── migrations/       # Database migrations
```

### Hardware Integration
The application supports real hardware sensors via browser APIs:

**Camera Integration** (`client/src/components/CameraPanel.tsx`):
- Uses `navigator.mediaDevices.getUserMedia` for webcam access
- Captures images of objects being grasped
- Works in all modern browsers

**Arduino Sensors** (`client/src/components/ArduinoPanel.tsx`):
- Uses WebSerial API for direct browser-to-Arduino communication
- Reads force sensor (analog) and touch sensor (digital) data
- **Chrome/Edge only** - WebSerial not supported in Firefox/Safari
- Arduino should print data as: `forceValue,touchValue\n` (e.g., "5.23,1\n")

**Live Sensor Chart** (`client/src/components/LiveSensorChart.tsx`):
- Real-time force visualization during Arduino connection
- Displays last 50 data points with smooth animation

**Arduino Bridge (Option B)** (`arduino-bridge/`):
- Local Node.js script for non-Chrome browsers (Firefox, Safari)
- Reads serial data from Arduino and forwards via WebSocket
- Run: `node bridge.js --port COM3 --url https://your-app.replit.app`
- Backend WebSocket endpoint at `/api/hardware/ws` relays data to browser clients

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, connection via `DATABASE_URL` environment variable
- **connect-pg-simple**: Session storage (available but may not be actively used)

### Frontend Libraries
- **@tanstack/react-query**: Async state management
- **recharts**: Data visualization
- **framer-motion**: Animation library
- **date-fns**: Date formatting
- **shadcn/ui components**: Built on Radix UI primitives

### Build & Development
- **Vite**: Frontend bundling and dev server
- **esbuild**: Production server bundling
- **drizzle-kit**: Database migration tooling

### Environment Variables Required
- `DATABASE_URL`: PostgreSQL connection string