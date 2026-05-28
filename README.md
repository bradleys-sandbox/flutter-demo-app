# flutter_demo_app

> ⚠️ **This is a demo application.** It is intended for demonstration and
> experimentation purposes only and is **not** production-ready.

A Flutter demo app used to showcase Flutter functionality and serve as a
sandbox for experimenting with the framework and the companion
[`flutter_demo_plugin`](https://github.com/bradleys-sandbox/flutter-demo-plugin).

## About

This repository contains a small Flutter application that is intentionally
kept simple. It exists to:

- Demonstrate a minimal, working Flutter project setup.
- Provide a playground for trying out Flutter features and packages.
- Showcase integration with the `flutter_demo_plugin` Git dependency.

Because this is a demo, the code prioritises clarity over completeness — do
not rely on it for real-world use cases.

## Requirements

- [Flutter](https://docs.flutter.dev/get-started/install) SDK matching the
  constraint in [`pubspec.yaml`](./pubspec.yaml) (`sdk: ^3.5.3`).
- A working Dart toolchain (bundled with Flutter).
- [FVM](https://fvm.app/) is optional but supported — see the `.fvmrc` file
  for the pinned Flutter version.

## Getting Started

1. Clone the repository:

   ```bash
   git clone git@github.com:bradleys-sandbox/flutter-demo-app.git
   cd flutter-demo-app
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```

3. Run the app on a connected device or simulator:

   ```bash
   flutter run
   ```

## Running Tests

Execute the test suite with:

```bash
flutter test
```

## Project Structure

- `lib/` — Application source code.
- `test/` — Unit and widget tests.
- `android/`, `ios/` — Platform-specific project files.

## Learn More

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
