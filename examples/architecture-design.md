# Interactive AI Avatar - Architecture Design (Android)

## Architecture Overview

```
+----------------------------------------------------------+
|  Android App (Kotlin)                                    |
|                                                          |
|  LoginActivity.kt                                       |
|  +----------------------------------------------------+  |
|  | - Username input + Login button                    |  |
|  +----------------------------------------------------+  |
|                                                          |
|  MainActivity.kt (ALL SDK logic here)                   |
|  +----------------------------------------------------+  |
|  | ZegoExpressEngine                                  |  |
|  | - createEngine(appID, scenario)                    |  |
|  | - loginRoom(roomId, token, user)                   |  |
|  | - startPublishingStream(userStreamId)              |  |
|  | - startPlayingStream(agentStreamId)                |  |
|  | - muteMicrophone / unmuteMicrophone                |  |
|  | - logoutRoom / destroyEngine                       |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Server API Calls (OkHttp):                             |
|  - POST /api/agent          (Register Agent)            |
|  - POST /api/instance       (Create DH Instance)        |
|  - GET  /api/token          (Get RTC Token)             |
|  - DELETE /api/instance     (Delete DH Instance)        |
+----------------------------------------------------------+
           |                          |
           v                          v
+----------------------------------------------------------+
|  Server (Next.js) @ http://localhost:3000                |
|                                                          |
|  app/api/token/route.js        - Token generation       |
|  app/api/agent/route.js        - Register agent         |
|  app/api/instance/route.js     - Create/delete instance |
+----------------------------------------------------------+
           |                          |
           v                          v
+----------------------------------------------------------+
|  ZEGO Cloud                                              |
|                                                          |
|  - AI Agent API (RegisterAgent, CreateDHAgentInstance)  |
|  - RTC Room (real-time audio/video)                     |
|  - Digital Human rendering engine                       |
+----------------------------------------------------------+
```

## Project Structure

```
examples/
├── server/                          # Next.js server (reused from web version)
│   ├── app/
│   │   ├── api/
│   │   │   ├── token/
│   │   │   │   └── route.js         # Token generation
│   │   │   ├── agent/
│   │   │   │   └── route.js         # Register AI Agent
│   │   │   └── instance/
│   │   │   │   └── route.js         # Create/delete digital human instance
│   │   ├── layout.jsx
│   │   ├── globals.css
│   │   ├── page.jsx
│   ├── .env.example
│   ├── package.json
│   ├── next.config.mjs
│   ├── postcss.config.mjs
│   └── README.md
├── android/                         # Android client (Kotlin)
│   ├── app/
│   │   └── src/main/
│   │       ├── java/com/example/aiaiavatardemo/
│   │       │   ├── LoginActivity.kt        # Login page (username input)
│   │       │   └── MainActivity.kt         # Main page (ALL SDK logic)
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   ├── activity_login.xml  # Login layout
│   │       │   │   └── activity_main.xml   # Main layout (video + controls)
│   │       │   ├── values/
│   │       │   │   ├── strings.xml
│   │       │   │   ├── colors.xml
│   │       │   │   └── themes.xml
│   │       │   └── xml/
│   │       │       ├── backup_rules.xml
│   │       │       └── data_extraction_rules.xml
│   │       └── AndroidManifest.xml
│   │       ├── build.gradle.kts            # App build config + BuildConfig
│   │       └── proguard-rules.pro
│   ├── gradle/
│   │   ├── libs.versions.toml
│   │   └── wrapper/
│   │       └── gradle-wrapper.properties
│   ├── build.gradle.kts                   # Root build config
│   ├── settings.gradle.kts
│   ├── gradle.properties
│   ├── local.properties.example
│   ├── gradlew
│   ├── gradlew.bat
│   └── README.md
├── architecture-design.md           # This file
├── interaction-design.md            # Interaction design
├── implementation-plan.md           # Implementation plan
├── test-cases.md                    # Test cases
├── test-cases.sh                    # Automated test script
└── README.md                        # Overall project README
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Android App (Kotlin)
    participant Server as Server (Next.js)
    participant ZEGO as ZEGO Cloud

    Note over App: User enters username and clicks Login
    App->>App: Navigate to MainActivity

    Note over App,ZEGO: Step 1 - Start Conversation
    App->>Server: POST /api/agent (agentId, agentName)
    Server->>ZEGO: RegisterAgent API
    ZEGO-->>Server: { agentId }
    Server-->>App: { code: 0, agentId }

    App->>Server: POST /api/instance (userId, roomId, streamIds, digitalHumanId)
    Server->>ZEGO: CreateDigitalHumanAgentInstance API
    ZEGO->>ZEGO: Agent logs in room, publishes stream, pulls user stream
    ZEGO-->>Server: { agentInstanceId, digitalHumanConfig }
    Server-->>App: { code: 0, data: { agentInstanceId, agentStreamId, agentUserId } }

    App->>Server: GET /api/token?userId=xxx
    Server-->>App: { token }

    App->>ZEGO: ZegoExpressEngine.createEngine(appID, scenario)
    App->>ZEGO: engine.loginRoom(roomId, token, user)
    App->>ZEGO: engine.startPublishingStream(userStreamId)
    App->>ZEGO: onRoomStreamUpdate(ADD) -> engine.startPlayingStream(agentStreamId)
    App->>App: Display AI Avatar video in TextureView

    Note over App,ZEGO: Step 2 - Voice Interaction
    App->>ZEGO: User speaks (audio stream already published)
    ZEGO->>ZEGO: ASR -> LLM -> TTS -> Digital Human renders
    ZEGO-->>App: Agent audio/video stream updated

    Note over App: Step 3 - Toggle Mic
    App->>ZEGO: engine.muteMicrophone(true/false)

    Note over App,ZEGO: Step 4 - End Conversation
    App->>Server: DELETE /api/instance (agentInstanceId)
    Server->>ZEGO: DeleteAgentInstance API
    ZEGO-->>Server: { success }
    App->>ZEGO: engine.stopPublishingStream()
    App->>ZEGO: engine.logoutRoom()
    App->>ZEGO: ZegoExpressEngine.destroyEngine()
```

## Data Flow

```
1. Login Phase:
   User -> LoginActivity: Enter username, click Login
   LoginActivity -> MainActivity: Navigate with userId intent

2. Start Conversation Phase:
   MainActivity -> Server: POST /api/agent (register agent)
   MainActivity -> Server: POST /api/instance (create digital human)
   MainActivity -> Server: GET /api/token?userId=xxx
   MainActivity -> ZEGO RTC: createEngine + loginRoom + startPublishingStream + onRoomStreamUpdate -> startPlayingStream

3. Interaction Phase:
   Voice: Android mic -> ZEGO RTC audio stream -> AI Agent ASR -> LLM -> TTS -> DH render -> ZEGO RTC video stream -> TextureView

4. Cleanup Phase:
   MainActivity -> Server: DELETE /api/instance
   MainActivity -> ZEGO RTC: stopPublishingStream + logoutRoom + destroyEngine
```

## API Design

### Server APIs (shared with Web version)

| Endpoint | Method | Purpose | Key Params |
|----------|--------|---------|------------|
| /api/token | GET | Generate ZEGO RTC Token | userId |
| /api/agent | POST | Register AI Agent | agentId, agentName |
| /api/instance | POST | Create digital human instance | agentId, userId, roomId, agentStreamId, agentUserId, userStreamId, digitalHumanId |
| /api/instance | DELETE | Delete agent instance | agentInstanceId |

### Android Client SDK Calls (in MainActivity.kt)

| SDK Call | Purpose | When |
|----------|---------|------|
| ZegoExpressEngine.createEngine(profile) | Init Express Engine | After "Start Conversation" click |
| engine.setEventHandler(handler) | Set event callbacks (stream update, room state) | After engine creation |
| engine.loginRoom(roomId, token, user, roomConfig) | Join RTC room | After token received |
| engine.startPublishingStream(userStreamId) | Publish user audio stream | After room login |
| engine.startPlayingStream(agentStreamId, canvas) | Play agent video stream | When stream ADD detected |
| engine.muteMicrophone(true/false) | Toggle mic | User clicks mic toggle |
| engine.stopPublishingStream() | Stop publishing | End conversation |
| engine.logoutRoom() | Leave room | End conversation |
| ZegoExpressEngine.destroyEngine(callback) | Cleanup engine | End conversation |

## Key Configuration

### Android (local.properties + BuildConfig)
- ZEGO_APP_ID: From local.properties with fallback to env ZEGO_APPID (BuildConfig field)
- ZEGO_API_BASE_URL: From local.properties with fallback to "http://localhost:3000"

### Server (.env)
- APP_ID: From env ZEGO_APPID with fallback
- SERVER_SECRET: From env ZEGO_SERVER_SECRET with fallback

### Fixed Config Values
- Agent ID: "ai_avatar_agent"
- Digital Human ID: "c4b56d5c-db98-4d91-86d4-5a97b507da97"
- LLM: Doubao with "zego_test" API key
- TTS: ByteDance with "zego_test" auth
- ASR: Tencent (default)