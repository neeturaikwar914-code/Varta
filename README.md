# Varta Messenger - Android Frontend

## Technology Stack
- **Language**: Kotlin
- **Build Tool**: Gradle
- **Min SDK**: Android 8.0 (API 26)
- **Target SDK**: Android 13+ (API 33+)
- **Architecture**: MVVM + Clean Architecture

## Dependencies
- **Firebase**: Auth, Realtime Database, Firestore, Storage, Cloud Messaging
- **Jetpack**: LiveData, ViewModel, Navigation, Room
- **Coroutines**: For async operations
- **Retrofit**: HTTP client
- **OkHttp**: HTTP logging
- **Coil**: Image loading
- **Material Design 3**: UI components
- **Hilt**: Dependency injection

## Project Structure
```
app/
├── src/
│   ├── main/
│   │   ├── java/com/varta/
│   │   │   ├── ui/
│   │   │   │   ├── auth/
│   │   │   │   │   ├── PhoneRegistrationFragment
│   │   │   │   │   ├── OTPVerificationFragment
│   │   │   │   │   └── ProfileSetupFragment
│   │   │   │   ├── chat/
│   │   │   │   │   ├── ChatListFragment
│   │   │   │   │   ├── ChatDetailFragment
│   │   │   │   │   └── ChatAdapter
│   │   │   │   ├── profile/
│   │   │   │   └── settings/
│   │   │   ├── data/
│   │   │   │   ├── models/
│   │   │   │   ├── repository/
│   │   │   │   ├── local/
│   │   │   │   └── remote/
│   │   │   ├── viewmodel/
│   │   │   ├── util/
│   │   │   └── MainActivity
│   │   ├── res/
│   │   │   ├── drawable/
│   │   │   ├── layout/
│   │   │   ├── values/
│   │   │   ├── values-night/
│   │   │   └── colors.xml
│   │   └── AndroidManifest.xml
│   └── test/ & androidTest/
└── build.gradle.kts
```

## Color Palette
```kotlin
// colors.xml
val Orange = Color(0xFFFF9500)
val DarkOrange = Color(0xFFFF6B00)
val White = Color(0xFFFFFFFF)
val LightGray = Color(0xFFF5F5F5)
val DarkGray = Color(0xFF333333)
```

## Key Features Implementation

### 1. Authentication
- Phone number input validation
- Firebase Phone Auth integration
- OTP auto-fill support
- Error handling & retry logic

### 2. Profile Setup
- User name input
- Avatar/Photo selection from camera/gallery
- Bio/Status message
- Profile completion tracking

### 3. Messaging
- Real-time message sync with Firebase
- Message pagination
- Image/Media support
- Typing indicators
- Read receipts

### 4. UI Components
- Custom Material 3 components
- White + Orange theme
- Dark mode support
- Responsive layouts

## Build Instructions

### Prerequisites
- Android Studio Flamingo+
- Android SDK 33+
- Kotlin 1.8+

### Setup
1. Clone repository
2. Add `google-services.json` to `app/` directory
3. Update `local.properties` with SDK path
4. Run: `./gradlew build`
5. Deploy to emulator/device

## Firebase Configuration
1. Create Firebase project
2. Enable Phone Authentication
3. Enable Realtime Database & Firestore
4. Enable Cloud Storage
5. Download `google-services.json`
6. Place in `app/` directory

## Testing
```bash
# Unit tests
./gradlew test

# Instrumented tests
./gradlew connectedAndroidTest
```

## Deployment
Apk/AAB generated in `app/build/outputs/`
