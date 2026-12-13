# Contributing to XennDo

Thank you for your interest in contributing to XennDo, an offline personal task planner built with Flutter and Material 3.

## How to contribute

1. **Fork the repository** and create a feature branch from `main`.
2. **Make your changes** following the existing code style and structure.
3. **Run the checks** before submitting:
   ```bash
   dart format --output=none --set-exit-if-changed .
   flutter analyze
   flutter test
   ```
4. **Open a pull request** describing what you changed and why.

## Code style

- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart).
- Run `dart format` before committing.
- Keep `flutter analyze` clean (no issues).
- All tests must pass: `flutter test`.

## Reporting issues

Use the [GitHub Issues](https://github.com/Xen-Zeru/XennDo/issues) page to report bugs or request features. Please include:

- Android version and device/emulator details.
- Steps to reproduce.
- Expected vs. actual behavior.
- Screenshots, if relevant.

## Security

Do not report security vulnerabilities through public issues. See [SECURITY.md](SECURITY.md) for responsible disclosure.

## License

No license has been selected for this project. Contact the maintainer before using, modifying, or redistributing the code.
