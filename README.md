# eCommerce App

A Flutter-based eCommerce application with Firebase authentication and Firestore database integration.

## Features

- 🔐 User Authentication (Login/Signup)
- 🛍️ Product Listing with Grid View
- 🛒 Shopping Cart Functionality
- 👤 User Role Management (Admin/User)
- 📦 Admin Panel for Product Management
- 🔥 Firebase Integration (Auth & Firestore)
- 📱 Responsive UI with Material Design

## Prerequisites

Before running this project, ensure you have:

1. **Flutter SDK** (3.1.3 or higher)
   - Download from: https://flutter.dev/docs/get-started/install
   - Verify installation: `flutter --version`

2. **Android Studio** (for Android development)
   - Download from: https://developer.android.com/studio
   - Install Android SDK and emulator
   - Configure Flutter plugin

3. **VS Code** (optional, for lightweight development)
   - Download from: https://code.visualstudio.com/
   - Install Flutter and Dart extensions

4. **Firebase Project**
   - The app is already configured with Firebase
   - Firebase project: `todolist-e73d2`

## Setup Instructions

### 1. Clone and Install Dependencies

```bash
cd ecommerce_app
flutter pub get
```

### 2. Configure Android Studio

1. Open Android Studio
2. Go to **File > Settings > Plugins**
3. Install **Flutter** and **Dart** plugins
4. Restart Android Studio
5. Open the project: **File > Open** → Select `ecommerce_app` folder
6. Wait for Gradle sync to complete

### 3. Configure VS Code

1. Open VS Code
2. Install extensions:
   - **Flutter** (by Dart Code)
   - **Dart** (by Dart Code)
3. Open the project folder
4. Press `F5` to run or use the Run menu

### 4. Run the Application

#### Using Android Studio:
1. Create/Start an Android emulator (AVD Manager)
2. Click the **Run** button (green play icon)
3. Select your target device
4. Wait for the app to build and launch

#### Using VS Code:
1. Open Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Type "Flutter: Select Device"
3. Choose your emulator or connected device
4. Press `F5` or click **Run > Start Debugging**

#### Using Command Line:
```bash
# List available devices
flutter devices

# Run on connected device/emulator
flutter run

# Run in release mode
flutter run --release
```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── firebase_options.dart     # Firebase configuration
├── providers/
│   └── cart_provider.dart    # Shopping cart state management
├── screens/
│   ├── auth_wrapper.dart     # Authentication state handler
│   ├── login_screen.dart     # User login
│   ├── signup_screen.dart    # User registration
│   ├── home_screen.dart      # Product listing
│   ├── product_detail_screen.dart  # Product details
│   ├── cart_screen.dart      # Shopping cart
│   └── admin_panel_screen.dart     # Admin product management
└── widgets/
    └── product_card.dart     # Product card component
```

## Firebase Configuration

The app uses Firebase for:
- **Authentication**: Email/password authentication
- **Firestore Database**: 
  - `users` collection: User profiles and roles
  - `products` collection: Product catalog

### Default User Roles
- Regular users: `role: 'user'`
- Admin users: `role: 'admin'` (manually set in Firestore)

To make a user an admin:
1. Go to Firebase Console
2. Navigate to Firestore Database
3. Find the user in the `users` collection
4. Change the `role` field to `'admin'`

## Troubleshooting

### Build Errors

**Gradle sync failed:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

**Firebase errors:**
- Ensure internet connection is available
- Check Firebase project configuration
- Verify `google-services.json` exists (if using)

**Dependency conflicts:**
```bash
flutter pub upgrade
flutter pub get
```

### Running Issues

**No devices found:**
- Start an Android emulator from AVD Manager
- Connect a physical device with USB debugging enabled
- Run `flutter doctor` to check setup

**App crashes on startup:**
- Check Firebase configuration
- Ensure minimum SDK version is 21+
- Clear app data and reinstall

## Development Tips

### Hot Reload
- Press `r` in terminal while app is running
- Or save files in VS Code with hot reload enabled

### Debug Mode
- Use `print()` statements for logging
- Set breakpoints in VS Code/Android Studio
- Use Flutter DevTools for advanced debugging

### Building for Release
```bash
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release
```

## Dependencies

Key packages used:
- `firebase_core`: ^3.15.2
- `firebase_auth`: ^5.7.0
- `cloud_firestore`: ^5.6.12
- `provider`: ^6.1.5+1
- `flutter_native_splash`: ^2.4.7
- `intl`: ^0.20.2

## License

This project is for educational purposes.

## Support

For Flutter documentation and resources:
- [Flutter Documentation](https://docs.flutter.dev/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Dart Packages](https://pub.dev/)
