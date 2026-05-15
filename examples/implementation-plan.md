# Interactive AI Avatar - Implementation Plan (Android)

## Project Overview

An Android (Kotlin) application that allows users to converse with a digital human (AI Avatar) through voice input. The AI Avatar responds in real-time with synchronized lip movements and facial expressions, rendered as a live video stream via ZEGO Express SDK. A Next.js server handles agent registration, instance creation, token generation, and instance deletion.

## Environment Preparation

### Development Environment
- Android Studio Hedgehog (2023.1.1) or higher
- Android SDK 24+ (Android 7.0+)
- Kotlin 2.0+
- JDK 11+
- Node.js 18+ (for server)
- Gradle 8.11.1

### Dependencies

**Android (app/build.gradle.kts)**
| Dependency | Version | Purpose |
|-----------|---------|---------|
| im.zego:express-engine-webrtc | 3.22.0 | ZEGO Express SDK (RTC) |
| com.squareup.okhttp3:okhttp | 4.12.0 | HTTP client for server API |
| com.google.code.gson:gson | 2.10.1 | JSON parsing |
| com.google.android.material:material | 1.11.0 | Material Design UI |

**Server (package.json)**
| Dependency | Version | Purpose |
|-----------|---------|---------|
| next | 14.x | Next.js framework |
| crypto | (built-in) | AES encryption for Token |

### Configuration

**local.properties** (Android)
```properties
ZEGO_APP_ID=your_app_id_here
ZEGO_API_BASE_URL=http://localhost:3000
```

**Server .env**
```
APP_ID=your_app_id_here
SERVER_SECRET=your_server_secret_here
```

## Implementation Steps

### Step 1: Create Android Project Structure

Create the standard Android project structure with Gradle configuration files.

Files to create:
- `android/settings.gradle.kts` - Include app module + ZEGO maven repo
- `android/build.gradle.kts` - Root build file
- `android/gradle/libs.versions.toml` - Version catalog
- `android/gradle/wrapper/gradle-wrapper.properties` - Gradle wrapper
- `android/gradle.properties` - Gradle settings
- `android/app/build.gradle.kts` - App build with BuildConfig for ZEGO_APP_ID, ZEGO_API_BASE_URL
- `android/local.properties.example` - Config template

### Step 2: Create LoginActivity

LoginActivity handles username input and navigation to MainActivity.

```kotlin
class LoginActivity : AppCompatActivity() {
    // EditText for username
    // Button for Login
    // On click: validate username, navigate to MainActivity with userId intent
}
```

Layout: `activity_login.xml` - centered username input + Login button

### Step 3: Create MainActivity (Core Logic)

MainActivity contains ALL SDK logic following the "single-file" principle.

**Key methods:**

1. `onCreate()` - Initialize views, read userId from intent
2. `createEngine()` - ZegoExpressEngine.createEngine(profile)
   - profile.appID = BuildConfig.ZEGO_APP_ID
   - profile.scenario = ZegoScenario.HIGH_QUALITY_CHATROOM
   - profile.application = application
3. `setEventHandler()` - Set IZegoEventHandler
   - onRoomStreamUpdate: detect ADD stream -> startPlayingStream
   - onRoomStateChanged: handle login success/failure
4. `startConversation()` - Full flow:
   - Step 1: POST /api/agent (register agent)
   - Step 2: POST /api/instance (create digital human instance)
   - Step 3: GET /api/token?userId=xxx
   - Step 4: createEngine + setEventHandler
   - Step 5: engine.loginRoom(roomId, token, user, roomConfig)
   - Step 6: engine.startPublishingStream(userStreamId) (audio only)
   - Step 7: Wait for onRoomStreamUpdate(ADD) -> engine.startPlayingStream
5. `endConversation()` - Cleanup:
   - DELETE /api/instance
   - engine.stopPublishingStream
   - engine.logoutRoom
   - ZegoExpressEngine.destroyEngine
6. `toggleMic()` - engine.muteMicrophone / unmuteMicrophone

**Server API calls (OkHttp):**

```kotlin
// POST /api/agent
fun registerAgent(): JSONObject

// POST /api/instance
fun createInstance(userId, roomId, agentStreamId, agentUserId, userStreamId): JSONObject

// GET /api/token?userId=xxx
fun getToken(userId): String

// DELETE /api/instance
fun deleteInstance(agentInstanceId): JSONObject
```

### Step 4: Create Layouts

**activity_login.xml** - Login screen:
- EditText (username input)
- Button (Login)
- Theme: centered, dark background

**activity_main.xml** - Main screen:
- TextureView (video container for AI Avatar)
- TextView (status display)
- Button (Mic ON/OFF toggle)
- Button (Start/End Conversation)
- Safe area padding for status bar

### Step 5: Create AndroidManifest.xml

Permissions: INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, RECORD_AUDIO
Activities: LoginActivity (launcher), MainActivity
Config: usesCleartextTraffic=true (for localhost server)

### Step 6: Create Server (Next.js)

Reuse the server from the web version at `/path/to/web-version/examples/server/`.
Copy the server directory to `examples/server/` with all route.js files.

### Step 7: Permission Handling

Add runtime permission request for RECORD_AUDIO before starting conversation.
Use direct permission request in MainActivity (no PermissionHelper wrapper).

### Step 8: Build and Test

1. Start server: `cd examples/server && npm install && npm run dev`
2. Build Android: `cd examples/android && ./gradlew assembleDebug`
3. Run on device/emulator
4. Verify all flows work