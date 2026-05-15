# Interactive AI Avatar Example (Android)

An interactive AI Avatar Android application using ZEGO Conversational AI + Digital Human API. Users can converse with a digital human through voice input, with the AI Avatar responding in real-time with synchronized lip movements and facial expressions rendered as a live video stream.

## Architecture

```
Android App (Kotlin)              Server (Next.js)           ZEGO Cloud
       |                              |                          |
       |--- POST /api/agent --------->|--- RegisterAgent API --->|
       |<-- { agentId } --------------|<-- { agentId } ----------|
       |                              |                          |
       |--- POST /api/instance ------>|--- CreateDHAgentInst --->|
       |<-- { instanceId, config } ---|<-- { instanceId, cfg } --|
       |                              |                          |
       |--- GET /api/token ---------->|--- Token04 generate ---->|
       |<-- { token } ----------------|                          |
       |                              |                          |
       |--- ZegoExpressEngine.createEngine() + loginRoom() ---->|
       |--- startPublishingStream() --------> Publish Audio ---->|
       |--- startPlayingStream() -----------> Pull Agent Stream >|
       |                              |                          |
       |--- [Voice Interaction] -----------> AI Agent Processes->|
       |<-- [AI Response + Video Sync] <---- AI Response + Video-|
       |                              |                          |
       |--- DELETE /api/instance ----->|--- DeleteAgentInst API->|
       |--- logoutRoom() --------------|---- RTC Room Logout --->|
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Android App (Kotlin)
    participant Server as Server (Next.js)
    participant ZEGO as ZEGO Cloud

    Note over App: User enters username, clicks Login
    App->>App: Navigate to MainActivity

    App->>Server: POST /api/agent (agentId, agentName)
    Server->>ZEGO: RegisterAgent (LLM, TTS, ASR)
    ZEGO-->>Server: { agentId }
    Server-->>App: { code: 0, agentId }

    App->>Server: POST /api/instance (userId, roomId, streamIds, digitalHumanId)
    Server->>ZEGO: CreateDigitalHumanAgentInstance
    ZEGO-->>Server: { agentInstanceId, digitalHumanConfig }
    Server-->>App: { code: 0, data }

    App->>Server: GET /api/token?userId=xxx
    Server-->>App: { token }

    App->>ZEGO: ZegoExpressEngine.createEngine(appID, scenario)
    App->>ZEGO: loginRoom(roomId, token, user)
    App->>ZEGO: startPublishingStream(userStreamId)
    App->>ZEGO: onRoomStreamUpdate(ADD) -> startPlayingStream(agentStreamId)

    App->>ZEGO: User speaks (audio stream)
    ZEGO->>ZEGO: ASR -> LLM -> TTS -> Digital Human renders
    ZEGO-->>App: Agent audio/video stream updated

    App->>Server: DELETE /api/instance (agentInstanceId)
    Server->>ZEGO: DeleteAgentInstance
    App->>ZEGO: logoutRoom + destroyEngine
```

## Quick Start

### 1. Start the Server

```bash
cd examples/server
npm install
cp .env.example .env
# Edit .env to set APP_ID and SERVER_SECRET (or rely on ZEGO_APPID/ZEGO_SERVER_SECRET env vars)
npm run dev
```

Server runs on http://localhost:3000

### 2. Configure the Android Client

Edit `examples/android/local.properties`:

```properties
ZEGO_APP_ID=your_app_id
ZEGO_API_BASE_URL=http://10.0.2.2:3000  # 10.0.2.2 for emulator; use LAN IP for real device
```

Or rely on the `ZEGO_APPID` environment variable fallback.

### 3. Build and Run

```bash
cd examples/android
./gradlew assembleDebug
# Install on device/emulator via Android Studio or:
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 4. Use the Application

1. Enter a username on the Login page and tap Login
2. Tap "Start Conversation" to initialize the AI Avatar
3. Speak to the AI Avatar using your microphone (voice interaction)
4. Toggle Mic ON/OFF to mute/unmute your microphone
5. Tap "End Conversation" to terminate the session

## Project Structure

```
examples/
├── server/                          # Next.js server (API backend)
│   ├── app/api/token/route.js       # Token generation
│   ├── app/api/agent/route.js       # Register AI Agent
│   ├── app/api/instance/route.js    # Create/delete digital human instance
│   └── .env.example                 # Environment variable template
├── android/                         # Android client (Kotlin)
│   ├── app/src/main/java/com/example/aiaiavatardemo/
│   │   ├── LoginActivity.kt         # Login page (username input)
│   │   └── MainActivity.kt          # Main page (ALL SDK logic - single file)
│   ├── app/src/main/res/layout/
│   │   ├── activity_login.xml       # Login layout
│   │   └── activity_main.xml        # Main layout (video + controls)
│   ├── local.properties.example     # Configuration template
│   └── build.gradle.kts             # Build config with BuildConfig
├── architecture-design.md           # Architecture and sequence diagrams
├── interaction-design.md            # UI/UX interaction design
├── implementation-plan.md           # Step-by-step implementation plan
├── test-cases.md                    # Test case descriptions
├── test-cases.sh                    # Automated Midscene test script
└── README.md                        # This file
```

## API Reference

### Server APIs

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/token?userId=xxx` | GET | Generate ZEGO RTC Token |
| `/api/agent` | POST | Register AI Agent |
| `/api/instance` | POST | Create digital human agent instance |
| `/api/instance` | DELETE | Delete agent instance |

### Client SDK APIs

| SDK Call | Description |
|----------|-------------|
| `ZegoExpressEngine.createEngine(profile)` | Initialize Express Engine |
| `loginRoom(roomId, token, user, roomConfig)` | Join RTC room |
| `startPublishingStream(streamId)` | Publish user audio stream |
| `startPlayingStream(streamId, canvas)` | Play agent video stream |
| `muteMicrophone(boolean)` | Toggle microphone |
| `stopPublishingStream()` | Stop publishing audio |
| `logoutRoom()` | Leave RTC room |
| `destroyEngine(callback)` | Cleanup SDK resources |

## Configuration

### Server (.env)

| Variable | Required | Description |
|----------|----------|-------------|
| APP_ID | Yes | ZEGO application ID (fallback: ZEGO_APPID env var) |
| SERVER_SECRET | Yes | ZEGO server secret (fallback: ZEGO_SERVER_SECRET env var) |
| TOKEN_EXPIRE_SECONDS | No | Token validity in seconds (default: 3600) |

### Android (local.properties)

| Variable | Required | Description |
|----------|----------|-------------|
| ZEGO_APP_ID | Yes | ZEGO application ID (fallback: ZEGO_APPID env var) |
| ZEGO_API_BASE_URL | Yes | Server API URL (default: http://10.0.2.2:3000) |

### Fixed Config Values

| Parameter | Value | Description |
|-----------|-------|-------------|
| Agent ID | `ai_avatar_agent` | Fixed agent identifier |
| Digital Human ID | `c4b56d5c-db98-4d91-86d4-5a97b507da97` | Public test digital human |
| LLM | Doubao | `doubao-1-5-pro-32k-250115` model |
| TTS | ByteDance | `zh_female_wanwanxiaohe_moon_bigtts` voice |
| ASR | Tencent | Default ASR provider |