# Grasp Lab - Robotic Grasping Simulation Platform

A web application for simulating and analyzing robotic grasping strategies with real hardware integration.

## Features

- **Grasping Simulation**: Test different grip strategies (Vision, Force, Hybrid) with various objects and materials
- **AI Object Detection**: Camera captures images and AI identifies object shape, material, and grasping recommendations
- **Hardware Integration**: Connect Arduino sensors (force + touch) via USB or local bridge
- **Analytics Dashboard**: View experiment history, success rates, and performance metrics
- **Real-time Sensor Data**: Live force visualization during hardware connection

## Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS, shadcn/ui, Recharts
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **AI**: OpenAI GPT-4o for image analysis

## Hardware Setup

### Option A: Direct Connection (Chrome/Edge only)
1. Connect Arduino via USB
2. Go to Hardware tab
3. Click "Direct (Chrome)" then "Connect"
4. Select your Arduino port

### Option B: Bridge Script (Any browser)
1. Download the `arduino-bridge/` folder
2. Run `npm install`
3. Run `node bridge.js --port COM3 --url https://your-app-url`

### Arduino Code
```cpp
void setup() {
  Serial.begin(9600);
}

void loop() {
  float forceValue = analogRead(A0) * (10.0 / 1023.0);
  int touchValue = digitalRead(2);
  
  Serial.print(forceValue);
  Serial.print(",");
  Serial.println(touchValue);
  
  delay(50);
}
```

## Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up PostgreSQL database
4. Run migrations: `npm run db:push`
5. Start development server: `npm run dev`

## Environment Variables

- `DATABASE_URL` - PostgreSQL connection string
- `SESSION_SECRET` - Session encryption key

## License

MIT
