# Mobile-Team-

```text
EcoVision_Mobile/
├── assets/
│   ├── images/               # Logos, illustrations, and background images used across screens
│   ├── icons/                # Custom SVG and PNG icons for UI actions and navigation
│   └── fonts/                # Custom typography fonts (e.g., clean Arabic/English font families)
│
└── lib/
    ├── core/                 # Shared foundational layer used across all features
    │   ├── constants/        # API endpoint URLs, color tokens, and static app constants
    │   ├── routing/          # AppRouter, route names, and centralized navigation rules
    │   ├── services/         # ApiClient (HTTP), LocalStorage (cache/prefs), AuthInterceptor (bearer token & 401 handling)
    │   ├── theme/            # AppTheme definitions for light and dark modes
    │   └── widgets/          # Reusable shared UI components (buttons, loaders, custom text fields)
    │
    ├── features/             # Feature-first modules; each feature owns its domain layers
    │   ├── auth/             # Authentication, registration, and session management feature
    │   │   ├── models/       # Data transfer & domain models (UserModel, LoginRequest, AuthResponse)
    │   │   ├── screens/      # Full-page auth views (LoginScreen, RegisterScreen)
    │   │   ├── services/     # Auth API calls using ApiClient and returning typed models
    │   │   ├── state/        # Auth state management (AuthProvider / AuthBloc) for loading/auth/error states
    │   │   └── widgets/      # Auth-specific UI components (AuthFormWidget, SocialLoginButton)
    │   │
    │   └── carbon_tracker/   # Carbon footprint calculation & activity tracking feature
    │       ├── models/       # Emission calculation and activity data models (EmissionModel, ActivityModel)
    │       ├── screens/      # Feature views (DashboardScreen, CalculatorScreen)
    │       ├── services/     # Carbon API calls to submit activities and fetch emission calculations
    │       ├── state/        # Carbon state management (CarbonProvider / CarbonBloc) driving reactive UI updates
    │       └── widgets/      # Carbon feature widgets (EmissionChartWidget, ActivityCard)
    │
    └── main.dart             # App entry point, dependency injection/provider setup, theme & router binding




How Everything Wires Together
Startup & Dependency Wiring (main.dart):

main.dart creates and provides shared core services (ApiClient, LocalStorage, AuthInterceptor) and feature services (AuthService, CarbonService), then exposes AuthProvider/AuthBloc and CarbonProvider/CarbonBloc to the widget tree.

It passes AppTheme (from core/theme) and AppRouter (from core/routing) into MaterialApp.

UI Layer to State Layer (screens & widgets ↔ state):

Screens (LoginScreen, RegisterScreen, DashboardScreen, CalculatorScreen) compose core/widgets and feature-specific widgets (AuthFormWidget, SocialLoginButton, EmissionChartWidget, ActivityCard).

User interactions trigger state methods or events on AuthProvider/AuthBloc or CarbonProvider/CarbonBloc, which update state (idle/loading/loaded/error) and notify listening widgets to rebuild.

State Layer to Service Layer (state → services):

State classes stay decoupled from HTTP mechanics and call AuthService or CarbonService.

Feature services build request payloads from models (LoginRequest, ActivityModel), invoke ApiClient, and deserialize JSON responses into UserModel, AuthResponse, or EmissionModel.

Service Layer to Core Infrastructure (services → core/services & core/constants):

Feature services read endpoint paths from core/constants and send requests through ApiClient.

AuthInterceptor reads stored tokens via LocalStorage, attaches Authorization headers to requests, and handles 401 responses or token refresh centrally.

Assets & Styling (assets & core):

Asset files under assets/ are declared in pubspec.yaml and consumed by AppTheme, screens, and widgets alongside shared colors and constants from core/constants.
