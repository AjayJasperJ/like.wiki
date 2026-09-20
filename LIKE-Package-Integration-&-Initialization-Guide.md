This document explains how to initialize, configure, and integrate the **LIKE** package (`package:like/like.dart`) into any Flutter project.

---

## 1. Overview of Initialization Architecture

The **LIKE** package uses a **two-tier initialization model**:

1. **Pre-App Engine Startup (`LikeService.init`)**: Initializes Dio clients, default headers, caching policies, loggers, and base URLs asynchronously before `runApp()`.
2. **Declarative Root Coordinator (`Like` Widget)**: Wraps your widget tree to dynamically manage connectivity listeners, notification toasts, state-management auth bindings, and developer HUD overlays.

```mermaid
graph TD
    A[main.dart] -->|1. Call await bootstrap/init| B[LikeService.init]
    B -->|2. Configures Dio & Engine| C[LikeClient / LikeConfig]
    A -->|3. runApp| D[MaterialApp]
    D -->|4. Wrap home| E[Like Widget Wrapper]
    E --> F[Connectivity Toast Monitoring]
    E --> G[Auth Interceptors & Token Callbacks]
    E --> H[Developer HUD / devTool Overlays]
```

---

## 2. Initialization Methods

### Method 1: Programmatic Engine Initialization (`LikeService.init`)

Call `LikeService.init(...)` inside an `async` bootstrap function before calling `runApp()`. This pre-warms the HTTP clients and configures all underlying networking behaviors.

```dart
import 'package:flutter/material.dart';
import 'package:like/like.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize the LIKE engine core configuration
  await LikeService.init(
    config: LikeConfig(
      projectName: 'MyFlutterApp',
      baseUrl: 'https://api.example.com/v1',
      supportWeb: true,
      withAuthByDefault: false,
      cacheEnabled: true,
      enableLogging: true,
      compactApiLogs: false,
      receiveTimeout: const Duration(seconds: 30),
      sendTimeout: const Duration(seconds: 30),
      toastConfig: LikeToastConfig(
        connected: (message) => debugPrint('Network Online: $message'),
        disconnected: (message) => debugPrint('Network Offline: $message'),
        resync: (message, progress) => debugPrint('Syncing Data: $message ($progress)'),
      ),
    ),
  );

  runApp(const MyApp());
}
```

---

### Method 2: Declarative Root Coordinator (`Like` Widget)

Wrap your `MaterialApp` home screen (or root navigator) with the `Like` widget ([like_root.dart](file:///home/ja5p3r/Projects/packages/like/lib/src/widgets/like_root.dart#L15-L48)). This registers runtime authentication providers, token callbacks, and automatic network connection listener toasts.

```dart
import 'package:flutter/material.dart';
import 'package:like/like.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My Flutter App',
      // Attach the likeRouteObserver for route-based lifecycle events
      navigatorObservers: [likeRouteObserver],
      home: Like(
        showConnectivityToasts: true,
        // Bind dynamic auth callbacks to your app's state management
        authConfig: LikeAuthConfig(
          getToken: () async => await myAuthStorage.getAccessToken(),
          refreshToken: () async => await myAuthStorage.refreshTokens(),
          onLogout: () => myAuthStorage.handleSessionExpired(),
        ),
        // Optional developer HUD or debugging tools wrapper
        devTool: (child) => MyDevDashboardOverlay(child: child),
        child: const HomeScreen(),
      ),
    );
  }
}
```

---

## 3. Benefits of Initialization Methods & Widgets

### Benefits of `LikeService.init(...)`
- **Zero Race Conditions**: The HTTP client, Dio interceptors, base URL, and logging features are established prior to widget inflation or API calls.
- **Fail-Fast Booting**: Ensures invalid parameters (e.g., malformed URL strings or timeouts) are identified immediately during app startup.
- **Centralized Network Policies**: Establishes global policies for caching strategies, timeouts, and network log formatting across all app services.

### Benefits of the `Like` Root Coordinator Widget
- **Automatic Connectivity Listener**: Automatically listens to device connection changes and notifies users via built-in or custom UI toasts when going offline/online.
- **Dynamic Auth & Token Refresh Injection**: Integrates token providers (`getToken`), refresh logic (`refreshToken`), and logout hooks (`onLogout`) seamlessly with state management solutions (Provider, BLoC, Riverpod).
- **Developer & HUD Overlays (`devTool`)**: Wrap the entire application tree with network inspection panels, mock tools, or debug HUDs without altering screen code.
- **Separation of Concerns**: Keeps low-level engine parameters (`LikeConfig`) separate from high-level UI lifecycle management (`LikeAuthConfig`, `toastConfig`).
