# sensors.social app

---

## 📌 Overview

**sensors.social** is a decentralized application that visualizes data from sensors sending their measurements to the blockchain (Polkadot network, Robonomics parachain). The platform supports two modes of operation:

- **Peer-to-peer connectivity** for direct access to sensor data.
- **Federative concept** for accumulating sensor data and displaying measurement history.

👉 For more details on connectivity and how to deploy your own map interface (or even a connectivity server), visit [Robonomics Academy](https://robonomics.academy/en/learn/sensors-connectivity-course/overview/).

---

## 🚀 Deployment

This section is intended for contributors working on the existing map and developers setting up their own map interface. For comprehensive instructions on configuring your own user interface, refer to the next sections.


1️⃣. **Install Dependencies**

Ensure **Node.js** and **Yarn** are installed:

```sh
 node -v  # Should be >= 16
 yarn -v  # Should be installed
```

Then install the required dependencies:

```sh
 yarn install
```

You’ll also need an IDE for compiling mobile apps: 

- **Android Studio** - [download](https://developer.android.com/studio)
- **Xcode** - [download](https://developer.apple.com/xcode/)


2️⃣. **Build the Web App**

```sh
 yarn build
```

3️⃣. **Add Platforms**

- ⚡ **Android**

Creates an Android project in android/.

```sh
 npx cap add android
```

If the android/ folder already exists, update it:

```sh
  npx cap sync android
```

1. **Copy the build files**

Puts your built dist files into the Android project.

```sh
 npx cap copy android
```

️2. **Open the Android Project**

This will open the project in Android Studio to compile files properly.

```sh
 npx cap open android
```

3. **Make sure an Android SDK is installed.**

In Android Studio, go to:
*File > Settings (or Android Studio > Preferences on Mac)*.
In the sidebar, go to:
*Appearance & Behavior > System Settings > Android SDK.*
Make sure at least one SDK is installed (e.g., API Level 34 or 35).
If none is installed, check the box next to a version and click *Apply* to download it.

4. **Build the APK.**

In Android Studio, go to: `Build > Build Bundle(s) / APK(s) > Build APK(s)`

You’ll find the output in the release folder:
`app-release.apk` (ready for direct installation on your device).

- 🍏 **IOS**

1. **Set Xcode as the active developer directory**:

You need to point xcode-select to the full Xcode app, not just the CLI tools:

```sh
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

2. **Install CocoaPods (if not installed)**:

Capacitor iOS uses CocoaPods to manage native dependencies. Install it if you haven't:

```sh
sudo gem install cocoapods
```

3. **Add the iOS platform**

```sh
  npx cap add ios
  npx cap open ios
```

To update files later:

```sh
npx cap sync ios
npx cap open ios
```

4. **Build IOS app.**

- Select a **simulator** (e.g. *iPhone 15*) from the top bar.

- Click the **Run ▶️** button in the top-left corner.

👉 Note: To run the app on a physical iPhone or publish to the App Store, you’ll need an Apple Developer account and a valid provisioning profile.

The compiled app (`.app` or `.ipa`) can be found in Xcode under:
*Product > Archive* → opens the **Organizer**, where you can export the build.


4️⃣. And you are done ✅! Your apps should now be ready to use  🚀


## ❓ Support

For questions or suggestions, create an **issue** in the repository.

---
