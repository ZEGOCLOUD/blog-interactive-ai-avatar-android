# Interactive AI Avatar - Interaction Design (Android)

## Feature Overview

An Android application that allows users to converse with a digital human (AI Avatar) through voice input. The AI Avatar responds in real-time with synchronized lip movements and facial expressions, rendered as a live video stream via ZEGO Express SDK.

## User Flow

```
[User Opens App]
       |
       v
[Login Page: Enter Username]
       |
       v
[Main Page: AI Avatar Video Area + Controls]
       |
       v
[Click "Start Conversation"]
       |
       v
[Register Agent -> Create Instance -> Get Token -> Login Room -> Publish Audio -> Play Agent Stream]
       |
       v
[AI Avatar Video Stream Displayed on Screen]
       |
       v
[User Interacts via Voice] <--+
       |                      |
       v                      |
[AI Avatar Responds with Voice + Video]
       |                      |
       +----------------------+
       |
[User Clicks "End Conversation"]
       |
       v
[Delete Instance -> Logout Room -> Return to Ready State]
```

## Step-by-Step Flow

1. User opens the app and sees the Login page
2. User enters a username (no real registration needed) and clicks Login
3. App navigates to the Main page showing AI Avatar video area and controls
4. User clicks "Start Conversation" button
5. App calls server API to:
   a. Register AI Agent (POST /api/agent)
   b. Create digital human instance (POST /api/instance)
   c. Get Token (GET /api/token)
6. App initializes ZEGO Express SDK and logs into RTC room
7. App publishes local audio stream (microphone)
8. App receives agent video stream via onRoomStreamUpdate callback and renders it
9. User can interact with AI Avatar through voice (microphone)
10. User can toggle microphone ON/OFF during conversation
11. User clicks "End Conversation" to terminate the session
12. App calls server API to delete agent instance (DELETE /api/instance)
13. App logs out of room and destroys engine

## UI Design

### Login Page

```
+------------------------------------------+
|                                          |
|           Interactive AI Avatar           |
|                                          |
|          +----------------------+         |
|          |  Enter Username      |         |
|          +----------------------+         |
|                                          |
|          +----------------------+         |
|          |      Login          |         |
|          +----------------------+         |
|                                          |
+------------------------------------------+
```

### Main Page

```
+------------------------------------------+
|  Interactive AI Avatar     [Status: Ready]|
+------------------------------------------+
|                                          |
|  +--------------------------------------+|
|  |                                      ||
|  |                                      ||
|  |       AI Avatar Video Stream         ||
|  |       (TextureView/SurfaceView)      ||
|  |                                      ||
|  |                                      ||
|  +--------------------------------------+|
|                                          |
|  Status: Ready / Registering / Creating  |
|          / Getting Token / Playing       |
|                                          |
|  +--------------------------------------+|
|  | [ Mic ON ]   [ Start Conversation ]  ||
|  +--------------------------------------+|
|  -- OR when connected --                 |
|  +--------------------------------------+|
|  | [ Mic ON ]  [ End Conversation ]     ||
|  +--------------------------------------+|
|                                          |
+------------------------------------------+
```

## UI Elements

| Element | Type | Description |
|---------|------|-------------|
| Username Input | EditText | Enter username for login |
| Login Button | Button | Navigate to main page |
| Video Container | TextureView | Displays AI Avatar's real-time rendered video |
| Status Text | TextView | Shows current status (Ready/Playing/Error) |
| Start Conversation | Button | Start the conversation flow |
| End Conversation | Button | Terminate the conversation |
| Mic ON/OFF | Button (toggle) | Toggle microphone mute state |

## Core Interactions

| Trigger | Condition | Response |
|---------|-----------|----------|
| Click Login | Username not empty | Navigate to Main page |
| Click Start Conversation | Status is Ready | Register Agent, Create Instance, Get Token, Login Room, Publish Audio, Play Stream |
| Stream Update | ADD stream detected | Start playing agent video stream |
| Click Mic ON | Conversation active | Mute microphone, change button to Mic OFF |
| Click Mic OFF | Conversation active | Unmute microphone, change button to Mic ON |
| Click End Conversation | Conversation active | Delete Instance, Logout Room, Reset to Ready |

## Data Flow

```
Android App                          Server (Next.js)                 ZEGO Cloud
     |                                     |                              |
     |--- POST /api/agent ---------------->|--- RegisterAgent API ------->|
     |<-- { code:0, agentId } -------------|<-- { agentId } --------------|
     |                                     |                              |
     |--- POST /api/instance ------------->|--- CreateDHAgentInst API --->|
     |<-- { code:0, data } ----------------|<-- { instanceId, config } ---|
     |                                     |                              |
     |--- GET /api/token?userId=xxx ------>|                              |
     |<-- { token } -----------------------|                              |
     |                                     |                              |
     |--- ZegoExpressEngine.loginRoom() -->|---- RTC Room Login --------->|
     |--- startPublishingStream() -------->|---- Publish User Audio ----->|
     |--- onRoomStreamUpdate(ADD) -------->|---- Agent Stream Available -->|
     |--- startPlayingStream(streamId) --->|---- Pull Agent Stream ------>|
     |                                     |                              |
     |--- [Voice Interaction] ------------>|---- AI Agent Processes ----->|
     |<-- [AI Response + Video Sync] ------|<-- [AI Response + Video] ----|
     |                                     |                              |
     |--- DELETE /api/instance ----------->|--- DeleteDHAgentInst API --->|
     |<-- { code:0 } ----------------------|<-- { success } --------------|
     |--- logoutRoom() -------------------|---- RTC Room Logout --------->|
```
