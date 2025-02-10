# React Native App Setup and Running Guide

This guide documents all the steps needed to set up and run a React Native app without using Expo. These steps ensure a seamless setup on macOS.

## Prerequisites

### Tools Required
1. **Node.js** and **npm**:
   - Install from [Node.js official website](https://nodejs.org/).
   - Verify installation:
     ```bash
     node -v
     npm -v
     ```

2. **Ruby** (Version >= 2.7):
   - Install or update Ruby using Homebrew:
     ```bash
     brew install ruby
     ```
   - Verify installation:
     ```bash
     ruby -v
     ```

3. **CocoaPods**:
   - Install CocoaPods:
     ```bash
     sudo gem install cocoapods
     ```
   - If `pod` is not found, add CocoaPods to your PATH:
     ```bash
     export PATH="/opt/homebrew/lib/ruby/gems/3.x.x/bin:$PATH"
     echo 'export PATH="/opt/homebrew/lib/ruby/gems/3.x.x/bin:$PATH"' >> ~/.zshrc
     source ~/.zshrc
     ```
   - Verify installation:
     ```bash
     pod --version
     ```

4. **Android Studio** (for Android development):
   - Download from [here](https://developer.android.com/studio) and install.

5. **Xcode** (for iOS development):
   - Install from the Mac App Store.
   - Install command line tools:
     ```bash
     sudo xcode-select --install
     ```

## Creating a React Native App

### 1. Initialize the Project
Use the React Native CLI to create your app:
```bash
npx @react-native-community/cli init RNProjectA
```
This creates a new folder named `RNProjectA` with your project files.

### 2. Navigate to the Project
```bash
cd RNProjectA
```

### 3. Install iOS Dependencies
Navigate to the `ios` folder and install dependencies using CocoaPods:
```bash
cd ios
pod install
cd ..
```

### 4. Run the App

#### For iOS:
Run the app on the iOS simulator:
```bash
npx react-native run-ios
```

#### For Android:
Ensure an emulator is running (or a physical device is connected) and run:
```bash
npx react-native run-android
```

## Common Issues and Fixes

### Issue 1: `pod` Command Not Found
- Ensure CocoaPods is installed and in your PATH.
- Reinstall CocoaPods:
  ```bash
  sudo gem uninstall cocoapods
  sudo gem install cocoapods --user-install
  ```

### Issue 2: Xcode Build Errors
- Open the `.xcworkspace` file in Xcode:
  ```bash
  open ios/RNProjectA.xcworkspace
  ```
- Select an iPhone simulator and press **Cmd + B** to build.

### Issue 3: Dependency Cache Problems
- Reset Metro Bundler cache and build:
  ```bash
  npx react-native start --reset-cache
  npx react-native run-ios
  ```

### Issue 4: Android Emulator Not Found
- Open **Android Studio**, start an emulator, then retry:
  ```bash
  npx react-native run-android
  ```

## Next Steps
- Open `App.tsx` to start modifying your app.
- Changes will reflect on save if the app is running.

---

### Screenshot of the Working App
![Working App Screenshot](Screenshot 2025-02-10 at 11.17.36 AM.png)

This is what the default app should look like when running successfully on an iPhone simulator.
