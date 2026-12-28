# Flutter & Dart Packages

Umbrella repository pointing to the canonical [`flutter-universal`](https://github.com/MannDangrechiya/flutter-universal) monorepo, which hosts all six published Dart and Flutter packages.

## Packages

| Package | Description | pub.dev |
| --- | --- | --- |
| `flutter_universal_core` | Zero-UI Dart primitives for normalized failures, four-state verification evidence, and audit reports. | [pub.dev](https://pub.dev/packages/flutter_universal_core) |
| `flutter_universal_testing` | Widget-test harness for a fixed responsive matrix: viewport sizes, text scale, keyboard insets, and layout-exception capture. | [pub.dev](https://pub.dev/packages/flutter_universal_testing) |
| `dart_core_toolkit` | Lightweight, zero-dependency Dart core toolkit: `Result` types, `AppException` hierarchy, `Money` value objects, phone validation, and structured logging. | [pub.dev](https://pub.dev/packages/dart_core_toolkit) |
| `dart_api_response_kit` | Lightweight networking abstractions for Dart and Flutter: `ApiResponse`, `ApiException`, `PagedResult`, and exponential-backoff `RetryPolicy`. | [pub.dev](https://pub.dev/packages/dart_api_response_kit) |
| `flutter_glass_ui` | Reusable Flutter glassmorphic UI components: frosted glass cards and buttons, responsive breakpoints, pressable-scale feedback, and status badges. | [pub.dev](https://pub.dev/packages/flutter_glass_ui) |
| `flutter_book_viewer` | Flutter widgets and layout models for interactive photo books: two-page spreads, swipeable page viewer, and normalized collage grid slots. | [pub.dev](https://pub.dev/packages/flutter_book_viewer) |

## Usage

### Clone with submodules

```bash
git clone --recurse-submodules https://github.com/MannDangrechiya/packages.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### Pull latest changes

```bash
git submodule update --remote --merge
```
