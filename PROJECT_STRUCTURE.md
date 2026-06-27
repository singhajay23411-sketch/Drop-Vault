# Project Structure

```text
drop_vault/
├── android/                         # Android platform runner and configuration
├── assets/
│   ├── images/                      # Application images and splash assets
│   └── logo/                        # Launcher icon source
├── lib/
│   ├── core/
│   │   ├── constants/               # Shared constants and design tokens
│   │   ├── models/                  # Core domain models
│   │   ├── providers/               # Riverpod state providers
│   │   ├── routing/                 # GoRouter configuration
│   │   ├── services/                # Platform and cloud services
│   │   ├── theme/                   # Application themes
│   │   ├── utils/                   # Shared utilities
│   │   └── widgets/                 # Reusable widgets
│   └── features/
│       ├── auth/                    # Authentication
│       ├── backup/                  # Backup and restore
│       ├── dashboard/               # Home dashboard
│       ├── onboarding/              # Splash screens
│       ├── profile/                 # User profile
│       ├── reminder/                # Reminders
│       ├── settings/                # Settings
│       └── vault/                   # Vault items and collections
├── test/                            # Widget tests
├── web/                             # Web platform runner
└── windows/                         # Windows desktop runner
```

## Key Files

- `lib/main.dart` — Application entry point and root provider scope.
- `lib/core/routing/app_router.dart` — Navigation routes and authentication redirects.
- `lib/core/providers/providers.dart` — Repository and service provider composition.
- `pubspec.yaml` — Flutter dependencies, assets, and application version.
