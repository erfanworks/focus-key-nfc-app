# Focus Key - Stay Focused

**A Flutter focus app with iOS FamilyControls and ManagedSettings app shielding, NFC unlocking, and Firebase. It's live on the App Store and Google Play.**

<p>
  <a href="https://apps.apple.com/app/focus-key-stay-focused/id6775448452">
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="40" />
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.focuskey.myapp">
    <img src="https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" height="40" />
  </a>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white" alt="iOS" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

I built Focus Key to help people stay focused. The app blocks distracting apps during focus sessions on iOS and Android. On iOS it uses Apple's Screen Time tools. It also uses NFC tags on real phones, so ending a session takes a physical tap. You can't do that with Dart alone, so the app includes native Swift code too.

## Screenshots

<p align="center">
  <img src="focuskey-appstore-01.jpg" width="19%" alt="Focus Key screenshot 1" />
  <img src="focuskey-appstore-02.jpg" width="19%" alt="Focus Key screenshot 2" />
  <img src="focuskey-appstore-03.jpg" width="19%" alt="Focus Key screenshot 3" />
  <img src="focuskey-appstore-04.jpg" width="19%" alt="Focus Key screenshot 4" />
  <img src="focuskey-appstore-05.png" width="19%" alt="Focus Key screenshot 5" />
</p>

## Key Features

- **App blocking and focus sessions** - block distracting apps during scheduled or manual focus sessions
- **iOS Screen Time integration** - FamilyControls authorization, ManagedSettings shields, and DeviceActivity monitoring, built with native Swift app extensions (`DeviceActivityMonitorExtension`, `ShieldConfigurationExtension`, `ShieldActionExtension`)
- **NFC unlocking** - tap a physical NFC tag or key to end or unlock a session. It adds a real step before you break focus.
- **Push notifications** - Firebase Cloud Messaging with local notification scheduling and timezone support
- **Installed apps check** - the app can see which apps are on the device, which helps the blocking flows work
- **Works on iOS and Android** - one Flutter codebase, with small platform differences where the OS needs them

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management and DI | GetX, GetStorage |
| Networking | Dio |
| Backend services | Firebase Core, Firebase Cloud Messaging |
| Native iOS | FamilyControls, ManagedSettings, DeviceActivity, Swift app extensions |
| Device interaction | NFC (`nfc_manager`), installed-apps detection, device info |
| Notifications | `flutter_local_notifications`, timezone-aware scheduling |
| UI | Responsive layouts (ScreenUtil), SVG assets, Google Fonts |

## Project Structure

```
lib/
  core/        Shared infrastructure, constants, and utilities
  features/    Feature modules (focus sessions, restrictions, settings, …)
  routes/      App routing (GetX route table)
  firebase_options.dart
ios/
  AppLockManager.swift               FamilyControls authorization and shield control
  AppPickerView.swift                Native app-selection UI bridge
  DeviceActivityMonitorExtension/    Screen Time schedule monitoring
  ShieldConfigurationExtension/      Custom shield UI
  ShieldActionExtension/             Shield button actions
```

## Getting Started

### Prerequisites

- Flutter SDK (stable channel) and Dart
- Xcode (for iOS) / Android Studio (for Android)
- A physical device for NFC and Screen Time testing (simulators cannot exercise these APIs)
- A Firebase project configured for the app

### Setup

```bash
git clone https://github.com/erfanworks/focus-key-nfc-app.git
cd focus-key-nfc-app
flutter pub get
flutter run
```

### Platform notes

- **iOS FamilyControls** needs the Family Controls entitlement, which Apple grants per app. The Screen Time features need a properly provisioned build on a real device.
- **NFC** needs an NFC-capable physical device and the matching iOS/Android capabilities.
- Some features depend on platform APIs, OS permissions, and device hardware, so iOS and Android behave a bit differently by design.

## App Store

Focus Key - Stay Focused is on the App Store and Google Play:

- App Store: https://apps.apple.com/app/focus-key-stay-focused/id6775448452
- Google Play: https://play.google.com/store/apps/details?id=com.focuskey.myapp

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I built this app. I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer. I focus on apps that need native iOS and Android work.
Portfolio: https://shawon-flutter.vercel.app
