# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
flutter pub get                                    # Install dependencies
dart run build_runner build --delete-conflicting-outputs  # Regenerate Freezed/Riverpod code
flutter run                                        # Run the app
flutter test                                       # Run all tests
flutter test test/some_test.dart                   # Run a single test file
flutter analyze                                    # Lint
flutter gen-l10n                                   # Regenerate localizations from ARB files
flutter build web --release                        # Production build (web)
```

After modifying any `*.freezed.dart`, `*.g.dart`, or `*.gr.dart` source files (i.e. the models, providers, or router annotated with `@freezed`, `@riverpod`, or GoRouter routes), run `build_runner build`. After editing `lib/l10n/app_*.arb`, run `flutter gen-l10n`.

## Architecture

**State management:** Riverpod 2.x with multiple provider patterns:
- `StateNotifierProvider` for complex state (`ThemeNotifier`, `AuthNotifier`, `UsersNotifier`)
- `@riverpod` code-generated providers for new providers (`LocaleNotifier`)
- `FutureProvider` / `AsyncValue` for async data fetching (`dashboardStatsProvider`)
- `StateProvider` for simple primitive state
- `Provider` for DI (services, repositories, SharedPreferences)

**Data models:** Freezed with `@freezed` annotation and JSON serialization. All models are in `lib/core/models/`.

**Routing:** GoRouter 14.x in `lib/core/router/app_router.dart`. A `ShellRoute` wraps main pages in `ResponsiveScaffold`. Standalone routes (`/login`, `/register`, `/onboarding`) sit outside the shell. Redirect logic handles onboarding completion and auth state.

**Responsive layout:** `ResponsiveScaffold` adapts navigation based on width breakpoints in `lib/core/constants/breakpoints.dart`: bottom nav (<1000px), compact rail (1000-1500px), extended rail (>1500px).

**Backend:** Entirely mock. `MockApiService` in `lib/core/services/mock_api_service.dart` provides all data with simulated delays. Several dependencies (supabase_flutter, dio, flutter_secure_storage, flutter_dotenv) are declared in pubspec.yaml but not yet wired up.

**Theming:** Material 3 with dynamic color seeds (`ColorSeed` enum in `lib/core/constants/colors.dart`). Google Fonts (Inter). Theme persistence via SharedPreferences.

**Localization:** ARB-based with English, Spanish, French templates in `lib/l10n/`. Output class is `AppLocalizations`.

## Project Structure

- `lib/core/` — Cross-cutting concerns: constants, models, providers, router, services, theme, error handling
- `lib/features/` — Feature modules (auth, dashboard, forms, home, notifications, onboarding, settings, users), each with presentation/providers/pages/widgets subdirectories
- `lib/shared/widgets/` — Reusable UI components (CustomButton, CustomCard, CustomTextField, CustomAvatar, CustomChip, skeletons, error boundary, file upload)
- `lib/l10n/` — ARB localization files and generated dart output
- `algbra-assets/` — Design assets

## Key Conventions

- Feature-based folder structure under `lib/features/`, not layer-based
- New providers with state logic should use `@riverpod` code generation; simpler state can use `StateProvider`
- All immutable data models use Freezed — do not use `equatable` (it's declared but Freezed is the convention)
- Auth state is checked in GoRouter redirects, not via route guards
- The test suite currently contains only the default Flutter counter test (which is broken — references a nonexistent `MyApp` class)
