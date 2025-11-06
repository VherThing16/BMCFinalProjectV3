# Quick Setup Guide for Android Studio & VS Code

## ✅ What Was Fixed

All issues in the Flutter eCommerce app have been resolved:

1. ✅ **Import Path Issues** - Fixed all relative import paths across all Dart files
2. ✅ **Cart Functionality** - Product detail screen now properly adds items to cart
3. ✅ **Android Configuration** - Updated minSdkVersion to 21 for Firebase compatibility
4. ✅ **Internet Permission** - Added to AndroidManifest.xml for network access
5. ✅ **App Naming** - Updated package names and app labels consistently
6. ✅ **VS Code Configuration** - Created launch.json and settings.json
7. ✅ **Documentation** - Comprehensive README with setup instructions

## 🚀 Quick Start

### For Android Studio:

1. **Install Flutter Plugin**
   - Open Android Studio
   - Go to `File > Settings > Plugins` (or `Android Studio > Preferences > Plugins` on Mac)
   - Search for "Flutter" and install it
   - Restart Android Studio

2. **Open Project**
   - `File > Open` → Select the `ecommerce_app` folder
   - Wait for Gradle sync to complete (may take a few minutes)

3. **Run the App**
   - Create/start an Android emulator from AVD Manager
   - Click the green Run button (▶️)
   - The app will build and launch on the emulator

### For VS Code:

1. **Install Extensions**
   - Open VS Code
   - Press `Ctrl+Shift+X` (or `Cmd+Shift+X` on Mac)
   - Search and install:
     - "Flutter" by Dart Code
     - "Dart" by Dart Code

2. **Open Project**
   - `File > Open Folder` → Select the `ecommerce_app` folder
   - Open terminal: `View > Terminal`
   - Run: `flutter pub get`

3. **Run the App**
   - Press `F5` or click `Run > Start Debugging`
   - Select your device/emulator when prompted
   - The app will build and launch

## 📱 First Run

1. **Sign Up**: Create a new account with email and password
2. **Browse Products**: View the product catalog (add products via admin panel)
3. **Add to Cart**: Click on products to view details and add to cart
4. **View Cart**: Click the cart icon in the top-right corner

## 🔑 Admin Access

To access the admin panel:

1. Create a user account in the app
2. Go to Firebase Console: https://console.firebase.google.com
3. Select project: `todolist-e73d2`
4. Navigate to Firestore Database
5. Find your user in the `users` collection
6. Edit the document and change `role: 'user'` to `role: 'admin'`
7. Restart the app
8. You'll now see an admin icon in the top-right to add products

## 🛠️ Common Commands

```bash
# Get dependencies
flutter pub get

# Run the app
flutter run

# Clean build files
flutter clean

# Check Flutter setup
flutter doctor

# List connected devices
flutter devices

# Build APK
flutter build apk --release
```

## ⚠️ Troubleshooting

### "No devices found"
- Start an Android emulator from Android Studio's AVD Manager
- Or connect a physical Android device with USB debugging enabled

### "Gradle sync failed"
```bash
cd android
gradlew clean
cd ..
flutter clean
flutter pub get
```

### "Firebase errors"
- Ensure you have an active internet connection
- The app is already configured with Firebase project `todolist-e73d2`

### VS Code shows warnings in launch.json
- These warnings are expected before installing Flutter/Dart extensions
- They will disappear once you install the Flutter extension
- The configuration is correct and will work properly

## 📦 Project Structure

```
ecommerce_app/
├── lib/
│   ├── main.dart              # Entry point
│   ├── firebase_options.dart  # Firebase config
│   ├── providers/             # State management
│   ├── screens/               # UI screens
│   └── widgets/               # Reusable components
├── android/                   # Android-specific code
├── assets/                    # Images and resources
├── .vscode/                   # VS Code configuration
└── pubspec.yaml              # Dependencies
```

## 🎯 Next Steps

1. Run `flutter doctor` to verify your setup
2. Start an emulator or connect a device
3. Run the app using Android Studio or VS Code
4. Create a user account and explore the features
5. Set up admin access to add products

## 📚 Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Firebase Console](https://console.firebase.google.com)
- [Android Studio Guide](https://developer.android.com/studio/intro)
- [VS Code Flutter Guide](https://flutter.dev/docs/get-started/editor?tab=vscode)

---

**Note**: The app is fully configured and ready to run. All code issues have been fixed, and both Android Studio and VS Code configurations are in place.
