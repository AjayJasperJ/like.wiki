This guide explains how developers can build clean, robust **Services** and **Repositories** using `package:like/like.dart` in any Flutter project.

---

## 1. Overview of Data Architecture

```mermaid
graph TD
    UI["UI / State Management (Provider, BLoC, Riverpod)"] --> Repositories[Repository Layer]
    Repositories --> Storage["Local Storage / Token Storage"]
    Repositories --> Services[Custom API Services]
    Services --> LikeBaseApiService[LikeBaseApiService]
    LikeBaseApiService --> Engine["LIKE Network Engine / Dio"]
```

- **Services Layer**: Extends `LikeBaseApiService`. Responsible for issuing HTTP requests (`get`, `post`, `put`, `patch`, `delete`, `multipart`), configuring request parameters (`withAuth`, `disableCache`, `offlineSync`), and parsing raw JSON responses into typed models.
- **Repositories Layer**: Orchestrates network services with local storage solutions. Manages business logic, session token persistence, and exposes clean data contracts to state management models.

---

## 2. Building the Service Layer (`LikeBaseApiService`)

To build an API service, extend `LikeBaseApiService`. This grants instant access to all core HTTP verbs, automatic error handling via `ApiResult`, and helper extension functions like `.mapSync(...)` and `jsonMap(...)`.

### Response Mapping Extensions (`mapSync` vs `mapAsync`)

`package:like` provides extension methods on `Future<ApiResult<Response>>` ([like_api_result.dart](file:///home/ja5p3r/Projects/packages/like/lib/src/models/like_api_result.dart#L186-L198)) to streamline JSON parsing and model conversion:

1. **`.mapSync(mapper)`**:
   - Executes JSON parsing and factory conversion **synchronously on the main UI isolate/thread**.
   - Ideal for small payloads, simple JSON objects, or primitive maps.
   - Example: `.mapSync((response) => User.fromJson(jsonMap(response.data)))`

2. **`.mapAsync(mapper)`**:
   - Offloads heavy JSON decoding and object construction to a **separate background isolate** via Flutter's `compute`.
   - Ideal for large payloads, deep nested JSON arrays, paginated feeds, or complex data mapping to prevent UI thread frame drops / jank.
   - Example: `.mapAsync((data) => PaginatedPosts.fromJson(jsonMap(data)))`

---

### Inherited HTTP Methods & Parameters

All inherited methods return a `Future<ApiResult<Response>>`:

| Method | Parameters & Options | Description |
| :--- | :--- | :--- |
| `get(...)` | `path`, `{query, headers, withAuth, disableCache, cancelToken, requestConfig}` | Performs GET request. |
| `post(...)` | `path`, `{body, query, headers, withAuth, offlineSync, cancelToken, requestConfig}` | Performs POST request with optional offline queueing (`offlineSync: true`). |
| `put(...)` | `path`, `{body, query, headers, withAuth, offlineSync, disableCache, cancelToken}` | Performs PUT request. |
| `patch(...)` | `path`, `{body, query, headers, withAuth, offlineSync, disableCache, cancelToken}` | Performs PATCH request for partial updates. |
| `delete(...)` | `path`, `{body, query, headers, withAuth, offlineSync, disableCache, cancelToken}` | Performs DELETE request. |
| `multipart(...)` | `path`, `{fields, filePaths, files, method, headers, withAuth, onSendProgress}` | Uploads multipart form data & files with progress callbacks. |

---

### Implementation Example: `UserApiService`

```dart
import 'package:like/like.dart';
import '../models/user_model.dart';

final class UserApiService extends LikeBaseApiService {
  // Use default global LikeClient engine
  UserApiService();

  // GET Request with Auth & Cache Bypass
  Future<ApiResult<UserModel>> getProfile() => get(
        '/user/profile',
        withAuth: true,
        disableCache: true,
      ).mapSync((response) => UserModel.fromJson(jsonMap(jsonMap(response)['data'])));

  // POST Request without Auth requirement
  Future<ApiResult<UserModel>> updateProfile(Map<String, dynamic> data) => patch(
        '/user/profile',
        body: data,
        withAuth: true,
      ).mapSync((response) => UserModel.fromJson(jsonMap(jsonMap(response)['data'])));
}
```

---

### Advanced: Custom Scoped Client (`LikeClient.scoped`)

If your app talks to a second backend service with different headers, base URLs, or authentication rules, pass a scoped client to `super`:

```dart
final class AnalyticsApiService extends LikeBaseApiService {
  AnalyticsApiService()
      : super(
          client: LikeClient.scoped(
            LikeClientConfig(
              baseUrl: 'https://analytics.example.com',
              defaultHeaders: {'X-Analytics-Key': 'key_abc123'},
              authConfig: LikeAuthConfig(),
            ),
          ),
        );

  Future<ApiResult<void>> sendEvent(String name) => post(
        '/events',
        body: {'event': name},
        withAuth: false,
      ).mapSync((_) => null);
}
```

---

## 3. Building the Repository Layer

Repositories act as a single source of truth for the UI layer. They combine network service calls from `LikeBaseApiService` with local storage or state managers.

### Implementation Example: `AuthRepository`

```dart
import 'package:like/like.dart';
import '../services/auth_api_service.dart';
import '../storage/secure_storage_service.dart';

final class AuthRepository {
  final AuthApiService _api;
  final SecureStorageService _storage;

  AuthRepository(this._api, this._storage);

  /// Authenticates user and automatically persists tokens locally upon success
  Future<ApiResult<AuthSession>> login(String email, String password) async {
    final result = await _api.login(email: email, password: password);
    if (result.isSuccess && result.data != null) {
      await _storage.saveAccessToken(result.data!.accessToken);
      await _storage.saveRefreshToken(result.data!.refreshToken);
    }
    return result;
  }

  /// Refreshes active session token
  Future<ApiResult<AuthSession>> refreshSession() async {
    final refreshToken = await _storage.readRefreshToken();
    if (refreshToken == null || refreshToken.isEmpty) {
      return LikeApiResult<AuthSession>.error(null);
    }
    
    final result = await _api.refreshToken(refreshToken);
    if (result.isSuccess && result.data != null) {
      await _storage.saveAccessToken(result.data!.accessToken);
    }
    return result;
  }

  /// Logout user remotely and purge local storage
  Future<void> logout() async {
    final refreshToken = await _storage.readRefreshToken();
    if (refreshToken != null) {
      await _api.logout(refreshToken);
    }
    await _storage.clearTokens();
  }
}
```

---

## 4. Key Access Methods & Capabilities Summary

1. **`LikeBaseApiService` Capabilities**:
   - Out-of-the-box HTTP verbs (`get`, `post`, `put`, `patch`, `delete`, `multipart`).
   - `.mapSync(T Function(dynamic response))` for seamless result mapping.
   - Per-request options: `withAuth: true`, `disableCache: true`, `offlineSync: true`.
2. **`LikeClient.scoped(...)`**:
   - Enables target-specific base URLs, default headers, and custom Dio configurations per service.
3. **`ApiResult<T>` Features**:
   - `result.isSuccess` vs `result.isError`
   - Safe data unwrapping: `result.data` and `result.error`.
