# Interactive AI Avatar - Server

Next.js API server for the Interactive AI Avatar demo. Provides endpoints for agent registration, digital human instance management, and ZEGO RTC Token generation.

## Quick Start

```bash
npm install
cp .env.example .env
# Edit .env to set APP_ID and SERVER_SECRET
npm run dev
```

Server runs on http://localhost:3000

## Configuration (.env)

| Variable | Required | Description |
|----------|----------|-------------|
| APP_ID | Yes | ZEGO application ID (fallback: ZEGO_APPID env var) |
| SERVER_SECRET | Yes | ZEGO server secret, 32 chars (fallback: ZEGO_SERVER_SECRET env var) |
| TOKEN_EXPIRE_SECONDS | No | Token validity in seconds (default: 3600) |

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/token?userId=xxx` | GET | Generate ZEGO RTC Token04 |
| `/api/agent` | POST | Register AI Agent with ZEGO |
| `/api/instance` | POST | Create digital human agent instance |
| `/api/instance` | DELETE | Delete agent instance (one or all) |
| `/api/instance` | GET | List tracked instances |

## Architecture

All server logic is in individual `route.js` files following the "single-file" principle. No lib/, services/, or utils/ directories.

```
app/
├── api/
│   ├── agent/route.js     # Register agent + MD5 signature for ZEGO API
│   ├── instance/route.js  # Create/delete instance + concurrent limit handling
│   └── token/route.js     # AES-CBC Token04 generation
├── layout.jsx             # Next.js layout
├── globals.css            # Tailwind CSS
└── page.jsx               # Landing page with API docs
```