# Flutter & Dart Packages

All-in-one umbrella repository managing individual Dart and Flutter packages via Git submodules. Each package remains independently versioned and hosted in its own repository.

## Packages

| Directory | Package / Repo | Description |
| --- | --- | --- |
| [`dart_core_toolkit`](https://github.com/MannDangrechiya/dart_core_toolkit) | `dart_core_toolkit` | Lightweight, zero-dependency Dart core toolkit: `Result` types, `AppException` hierarchy, `Money` value objects, phone validation, and structured logging. |
| [`flutter-universal`](https://github.com/MannDangrechiya/flutter-universal) | `flutter-universal` | Universal Flutter package workspace and shared tooling. |
| [`flutter_book_viewer`](https://github.com/MannDangrechiya/flutter_book_viewer) | `flutter_book_viewer` | Flutter widgets and layout models for interactive photo books: two-page spreads, swipeable page viewer, and normalized collage grid slots. |
| [`flutter_glass_ui`](https://github.com/MannDangrechiya/flutter_glass_ui) | `flutter_glass_ui` | Reusable Flutter glassmorphic UI components: frosted glass cards and buttons, responsive breakpoints, pressable-scale feedback, and status badges. |
| [`flutter_network_kit`](https://github.com/MannDangrechiya/flutter_network_kit) | `dart_api_response_kit` | Lightweight networking abstractions for Dart and Flutter: `ApiResponse`, `ApiException`, `PagedResult`, and exponential-backoff `RetryPolicy`. |

## Usage

### Clone everything at once

```bash
git clone --recurse-submodules https://github.com/MannDangrechiya/packages.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### Pull latest changes across all packages

```bash
git submodule update --remote --merge
```

### Work on an individual package

Each directory is its own Git repository on `main`:

```bash
cd dart_core_toolkit
# make changes, commit, and push to the individual repo
git add .
git commit -m "Your change"
git push origin main

# then update the umbrella repo pointer
cd ..
git add dart_core_toolkit
git commit -m "chore: update dart_core_toolkit submodule"
git push origin main
```
