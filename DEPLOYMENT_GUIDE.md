# Deployment Guide for Problem-Lens

This guide will walk you through the deployment process for the Problem-Lens project, including the mobile app (Android & iOS), web dashboard, and Firebase backend setup.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Mobile App Deployment](#mobile-app-deployment)
    - [Android App](#android-app)
    - [iOS App](#ios-app)
3. [Web Dashboard Deployment](#web-dashboard-deployment)
4. [Firebase Backend Setup](#firebase-backend-setup)

## Prerequisites
Before you begin, ensure you have the following installed:
- Node.js (for web dashboard)
- Android Studio (for Android app)
- Xcode (for iOS app)
- Firebase CLI (for Firebase setup)
- Git (to clone the repository)

## Mobile App Deployment

### Android App
1. **Clone the repository:**
   ```bash
   git clone https://github.com/shreyas6265/ProblemLens.git
   cd ProblemLens
   ```

2. **Open Android Studio:**
   - Import the project by selecting the cloned repository directory.

3. **Install Dependencies:**
   - Open the terminal in Android Studio and run:
   ```bash
   ./gradlew build
   ```

4. **Run the Application:**
   - Connect an Android device or start an emulator.
   - Click on the "Run" button or use the terminal:
   ```bash
   ./gradlew installDebug
   ```

5. **Create a Release Build:**
   - Generate a signed APK for release:
   ```bash
   ./gradlew assembleRelease
   ```
   Follow the prompts to provide signing information.

### iOS App
1. **Clone the repository:**
   (if you haven't done this part already, refer to the Android section)

2. **Open Xcode:**
   - Open the `.xcworkspace` file located in the project folder.

3. **Install Dependencies:**
   - Open the terminal and navigate to the project directory, then run:
   ```bash
   pod install
   ```

4. **Run the Application:**
   - Select a simulator or a physical device.
   - Click on the "Run" button or use the terminal:
   ```bash
   xcodebuild -scheme ProblemLens -sdk iphonesimulator
   ```

5. **Create a Release Build:**
   - Archive the app for distribution using Xcode:
   ```bash
   Product > Archive
   ```

## Web Dashboard Deployment
1. **Clone the repository:**
   (if you haven't done this part already, refer to the Android section)

2. **Navigate to the web dashboard directory:**
   ```bash
   cd web-dashboard
   ```

3. **Install Dependencies:**
   ```bash
   npm install
   ```

4. **Run the Application:**
   ```bash
   npm start
   ```

5. **Build for Production:**
   ```bash
   npm run build
   ```

6. **Deploy to Hosting:**
   - Use your preferred hosting service to deploy the contents of the `build` directory.

## Firebase Backend Setup
1. **Create a Firebase Project:**
   - Go to the [Firebase Console](https://console.firebase.google.com/), create a new project, and follow the setup instructions.

2. **Add Firebase to Your App:**
   - For Android, download the `google-services.json` file and place it in the `app/` directory.
   - For iOS, download the `GoogleService-Info.plist` and include it in your Xcode project.

3. **Install Firebase CLI:**
   ```bash
   npm install -g firebase-tools
   ```

4. **Initialize Firebase in Your Project:**
   ```bash
   firebase init
   ```

5. **Deploy Functions & Hosting:**
   ```bash
   firebase deploy
   ```

6. **Configure Firestore Rules (if needed):**
   - Go to the Firestore section in the Firebase Console and set the rules according to your needs.

---

You now have a complete Deployment Guide for the Problem-Lens project. If you have specific configurations to include, modify the guide accordingly.