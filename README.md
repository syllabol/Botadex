# Botadex

Botadex is an Android gardening companion for exploring crop information and keeping track of plants you grow. It includes an on-device TensorFlow Lite image classifier, an offline crop library, a planting journal, and scheduled reminders.

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/58dbcfa6-4bdd-48ff-89b5-825cd10add02" />

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/3d9053f9-4174-4a8a-8b99-ac1e021bafdc" />

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/3f6c7915-3a94-467a-bd78-217a8b27ec10" />


## Features

- Capture a plant image and run it through the bundled TensorFlow Lite model.
- Browse crop details, including care guidance, growth stages, and uses.
- Organize crops into journal collections and add journal entries with photos.
- Create reminders for plant care.
- Use the crop library and model without a network connection.

## Requirements

- Android Studio with Android SDK Platform 35 installed.
- JDK 17.
- Android 7.0 (API 24) or later to run the app.

## Build

Open the project in Android Studio and let Gradle sync, or build a debug APK from the repository root:

```powershell
.\gradlew.bat assembleDebug
```

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

To install and launch, connect an Android device or start an emulator, then use Android Studio's **Run** action. Camera-based features require camera permission; reminders may require notification and alarm permissions depending on the Android version.

## Project structure

- `app/src/main/java/com/example/botadex/` — app screens and supporting code.
- `app/src/main/java/com/example/botadex/database/` — Room database entities and access.
- `app/src/main/java/com/example/botadex/ml/` — TensorFlow Lite classifier.
- `app/src/main/assets/` — bundled model and crop data.
- `app/src/main/res/` — layouts, images, and other Android resources.

## Technology

Kotlin, AndroidX, Room, CameraX, and TensorFlow Lite.
