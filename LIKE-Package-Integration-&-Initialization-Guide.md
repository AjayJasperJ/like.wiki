This document details how to initialize, configure, and use the **LIKE** package in your Flutter application based on the setup in `example/lib`.

---

## 1. Overview of Initialization Architecture

The **LIKE** package utilizes a **two-tier initialization strategy**:
1. **Pre-App Engine Startup** (`LikeService.init`) in [bootstrap.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/bootstrap.dart#L11-L33)
2. **Declarative Root Coordinator Widget** (`Like`) in [app.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/app.dart#L26-L39)

---

## 2. Initialization Methods

### Method 1: Programmatic Engine Initialization (`LikeService.init`)

Called asynchronously before `runApp()` inside `bootstrap.dart` to setup low-level engine defaults, HTTP clients, logging, and timeouts.

```dart
// example/lib/bootstrap.dart
Future<void> bootstrap() async {
  WidgetsFlutterBinding.ensureInitialized();

  await LikeService.init(
    config: LikeConfig(
      projectName: AppConstants.projectName,
      baseUrl: ApiUrls.baseUrl,
      supportWeb: true,
      withAuthByDefault: false,
      cacheEnabled: false,
      enableLogging: true,
      compactApiLogs: false,
      receiveTimeout: AppConstants.requestTimeout,
      toastConfig: LikeToastConfig(
        connected: (message) => debugPrint('Connected: $message'),
        disconnected: (message) => debugPrint('Disconnected: $message'),
        resync: (message, progress) => debugPrint('Resync: $message ($progress)'),
      ),
    ),
  );
}
```

---

### Method 2: Declarative Root Widget (`Like` Widget Wrapper)

Wraps the main application tree (such as `MaterialApp.home`) inside [app.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/app.dart) to bind dynamic runtime features like network connectivity toast notifications, state management token callbacks, and debug HUD tools.

```dart
// example/lib/app.dart
MaterialApp(
  navigatorObservers: [likeRouteObserver],
  home: Like(
    showConnectivityToasts: true,
    authConfig: LikeAuthConfig(
      getToken: () async => authProvider.token,
      refreshToken: () async => authProvider.refreshToken(),
      onLogout: () => authProvider.logout(),
    ),
    toastConfig: LikeToastConfig(
      connected: (msg) => showCustomSnackBar(msg),
    ),
    devTool: (child) => DebugOverlayWrapper(child: child), // Developer HUD / Dashboard
    child: const HomeScreen(),
  ),
);
```

---

## 3. Benefits of Initialization Methods & Widgets

### Benefits of `LikeService.init(...)` (Pre-App Startup)
- **Zero Race Conditions**: Network clients, Dio interceptors, base URLs, and logging options are fully configured before any UI widgets mount or trigger API calls.
- **Fail-Fast Configuration**: Catches invalid configurations (such as malformed URLs or timeouts) during initial application boot.
- **Global Defaults**: Sets standard policies for caching, logging formats, and default authentication requirements across the entire app.

### Benefits of the `Like` Root Coordinator Widget ([like_root.dart](file:///home/ja5p3r/Projects/packages/like/lib/src/widgets/like_root.dart#L15-L48))
- **Automated Connectivity Management**: Listens to device connectivity status changes and automatically alerts users with customizable connection toasts (online/offline).
- **Dynamic Auth & Token Refresh Injection**: Links token suppliers (`getToken`), token refresh logic (`refreshToken`), and logout hooks (`onLogout`) to your application's state management (Provider, BLoC, Riverpod, etc.) dynamically.
- **Developer HUD & Overlays (`devTool`)**: Easily injects developer dashboards, network log monitors, or debug HUDs over the entire app tree without modifying screen code.
- **Separation of Concerns**: Keeps static network engine configuration in `bootstrap.dart` while placing reactive UI & auth bindings in `app.dart`.
