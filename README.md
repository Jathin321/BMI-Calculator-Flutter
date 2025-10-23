# BMI Calculator

A simple Flutter application that calculates Body Mass Index (BMI) based on user input (height and weight) and displays the result with a basic interpretation.

This repository contains the full Flutter app scaffolding for running on Android, iOS, web, Windows, macOS and Linux using Flutter's platform support.

## Quick links

- Source entrypoint: `lib/main.dart`
- Android project: `android/`
- iOS project: `ios/`
- Web assets: `web/`
- Desktop projects: `windows/`, `macos/`, `linux/`

## Requirements

- Flutter SDK (stable channel recommended). See https://flutter.dev/docs/get-started/install
- For Android: Android SDK and an emulator or device
- For iOS: Xcode (macOS only)

## Run the app (basic)

1. Open a terminal and go to the project root (where `pubspec.yaml` lives).
2. Get dependencies:

```
flutter pub get
```

3. Run on a connected device or emulator (replace `-d` target as needed):

```
flutter run
```

To run for a specific platform, add a device id or platform flag (for example `-d chrome` for web, or select your device in your IDE).

## Project structure (high level)

- `lib/` — Dart source files. `lib/main.dart` is the app entrypoint.
- `test/` — Widget/unit tests.
- `pubspec.yaml` — Dependencies, assets and Flutter configuration.
- Platform folders — Native platform integration and build files.

## Tests

Run tests with:

```
flutter test
```

## Development notes

- Keep the Flutter SDK up-to-date for compatibility with platform tooling.
- If adding packages, run `flutter pub get` and consider updating `pubspec.lock` accordingly.
- Use `flutter analyze` and `flutter format .` to keep code quality consistent.

## Contributing

Contributions are welcome. Please open issues or pull requests. Keep changes small and include tests where appropriate.

## License

This project does not include a license file. Add a `LICENSE` file if you plan to open-source the project.

## Resources

- Official Flutter docs: https://flutter.dev/docs
- Flutter samples & cookbook: https://docs.flutter.dev/cookbook
