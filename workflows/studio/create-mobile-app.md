---
description: Design and build Android, iOS, or cross-platform mobile apps (React Native / Expo, Flutter, Jetpack Compose, SwiftUI).
---

# Workflow: Create Android / iOS Mobile App

## Skills Activated

- `spec-driven-development` — Feature spec, offline/sync strategy, target OS versions
- `ui_ux_pro_max` — Dedicated stack guidelines for `react-native`, `flutter`, `jetpack-compose`, and `swiftui`
- `mobile-developer` & `mobile-design` — Navigation, touch ergonomics, state, platform conventions
- `react-native-architecture` — Expo / React Native folder layout, navigation, native modules
- `flutter-expert` — Dart / Riverpod / Material 3 & Cupertino architecture
- `android-jetpack-compose-expert` — Kotlin, Compose, ViewModel, Hilt/Coroutines, Material You
- `ios-developer` — Swift, SwiftUI, MVVM, Apple HIG compliance
- `backend-architect` — REST/GraphQL/Supabase/Firebase backend sync
- `security-and-hardening` & `test-driven-development` — Secure storage, auth, and automated tests

## Steps

1. **Choose Stack & Spec**
   - Cross-platform: **React Native (Expo)** or **Flutter**.
   - Native Android: **Kotlin + Jetpack Compose**.
   - Native iOS: **Swift + SwiftUI**.
   - Save architecture notes in `projects/mobile/<slug>/SPEC.md`.
2. **Pull Platform UI Rules (`ui_ux_pro_max`)**
   - Consult `.agents/skills/ui_ux_pro_max/data/stacks/<stack>.csv` (`react-native.csv`, `flutter.csv`, `jetpack-compose.csv`, or `swiftui.csv`).
3. **Scaffold App**
   - Create project under `projects/mobile/<slug>/` with clean feature folders, theme tokens, and navigation graph.
4. **Build Core Screens & Offline State**
   - Implement onboarding, main tabs/screens, error/loading states, permissions handling, and local persistence.
5. **Test & Prepare Release**
   - Verify builds/tests, check safe-area insets & dark mode, and document Android APK/AAB or iOS build steps.
