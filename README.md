# Flutter Boilerplate App

This is a boilerplate app that you can fork to get started with the Atomic Flutter SDK.

<img width="940" alt="Screen Shot 2022-07-15 at 3 38 29 PM" src="https://user-images.githubusercontent.com/1093520/179145709-0dd04939-57e1-4630-85de-bd0e62149559.png">

The code is based on the [Atomic Flutter SDK documentation](https://documentation.atomic.io/sdks/flutter). It is designed to get you up and running as quickly as possible, not as an example of best practices.

This boilerplate is provided for demonstration and onboarding purposes only. It is not production-ready, and we do not recommend submitting it, or any modified version of it, to the App Store or Google Play, or using it in a production environment without your own review, testing, and hardening. You are responsible for any changes you make and for how you use this project. Atomic is not liable for any losses, damages, or issues that arise from using this boilerplate or any modifications derived from it.

## Quick start

1. Install Flutter. This project is verified with Flutter 3.50.1 and needs Dart 3.0.0 or later.
2. Clone this repository.
3. Add your Atomic Workbench settings to `lib/atomic_configuration.dart`. See [SDK configuration](#sdk-configuration).
4. Run `flutter pub get`.
5. Run `flutter run`.

The iOS and Android project files are in this repository. You do not need to run `flutter create`.

This project pins version 26.3.1 of the Atomic Flutter SDK in `pubspec.yaml`.

## SDK configuration

The app needs your Atomic Workbench settings before it can show cards. Add these values to `AtomicConfiguration` in `lib/atomic_configuration.dart`.

Open the [Atomic Workbench](https://workbench.atomic.io/) and go to Configuration:

| Field | Where to find it in the Workbench |
| --- | --- |
| `environmentId` | At the top of the page, under Environment ID. |
| `apiKey` | Under SDK API Keys. |
| `apiUrl` | Under SDK API Host. |
| `containerId` | Under Stream containers. |

If you leave these values empty, the app starts. On Android, the stream container shows an error state. On iOS, the app stays on the loading indicator until `apiUrl` is a valid URL, because the SDK rejects an empty API base URL.

### Authentication

The SDK asks `MySessionDelegate.authToken()` in `lib/my_session_delegate.dart` for a JSON Web Token (JWT). In this boilerplate that method returns `AtomicConfiguration.token`, so you can put a test JWT in the `token` field to get started.

Do not ship a hardcoded token. In a real app, generate the JWT on your server and return it from `authToken()`. See [SDK authentication](https://documentation.atomic.io/sdks/auth-SDK) for how to generate a JWT.

## Platform support

| Platform | Atomic SDK minimum | This project |
| --- | --- | --- |
| iOS | 16.0 | Deployment target 16.0 |
| Android | 7.0 (API 24) | minSdk 24, targetSdk 35, compileSdk 36 |

### iOS dependencies

The Atomic iOS SDK is resolved with Swift Package Manager through the Flutter plugin. The project has no `Podfile`, and you do not need to run `pod install`. Flutter 3.44 and later use Swift Package Manager by default. If you disable it, Flutter falls back to CocoaPods and you must add the `AtomicCards` pod line from the [Atomic Flutter SDK installation guide](https://documentation.atomic.io/sdks/flutter#installation-ios).

### Android build versions

This project is verified with Android Gradle Plugin 9.1.1 and Gradle 9.3.1. Android Gradle Plugin 9.2 and later needs Gradle 9.4.1, which is higher than the Gradle version that Flutter 3.47.2 is tested with.

On Android Gradle Plugin 9, Flutter prints a warning that the app and the `atomic_sdk_flutter` plugin apply the Kotlin Gradle plugin. This is expected, and the build completes correctly. You do not have to change your project. Flutter continues to develop its built-in Kotlin support, and Atomic will update the SDK in step with that work.

For production apps, follow the official [Atomic Flutter SDK installation guide](https://documentation.atomic.io/sdks/flutter) instead of copying this sample setup directly.
