This guide details the **Data Services** and **Repositories** architecture in `example/lib/data`, outlining the exposed methods, inheritance models, token persistence mechanisms, and network features accessible in each layer.

---

## Architecture Overview

```mermaid
graph TD
    UI[UI Layer / State Management] --> Repositories[Repository Layer]
    Repositories --> Storage[Token Storage Service]
    Repositories --> Services[Services Layer - LikeBaseApiService]
    Services --> Engine[LIKE Engine - LikeClient / Dio Interceptors]
```

- **Services Layer (`lib/data/services`)**: Extends `LikeBaseApiService` from the `like` package. Executes raw HTTP requests (`get`, `post`, `put`, `patch`, `delete`), handles data mapping via `.mapSync(...)`, and configures scope-specific client headers or auth requirements.
- **Repositories Layer (`lib/data/repositories`)**: Coordinates API calls with local persistent storage (`TokenStorageService`). Manages domain business logic, session saving, token clearing, and provides clean contracts to Providers / ViewModels.

---

## 1. Services Layer (`lib/data/services`)

All services inherit from `LikeBaseApiService` which grants direct access to network methods (`get`, `post`, `put`, `patch`, `delete`) returning `ApiResult<T>`.

### Common Inherited `LikeBaseApiService` Features
- `get(url, {query, withAuth, disableCache})`
- `post(url, {body, query, withAuth})`
- `put(url, {body, query, withAuth, disableCache})`
- `patch(url, {body, query, withAuth, disableCache})`
- `delete(url, {body, query, withAuth, disableCache})`
- `jsonMap(value)`: Safe json casting utility.
- `.mapSync(fn)`: Synchronous transformation pipeline for `ApiResult`.

---

### `AuthApiService` ([auth_api_service.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/services/auth_api_service.dart))
Handles network requests for user authentication and session management.

| Method | HTTP Verb & Endpoint | Auth Required | Returns | Description |
| :--- | :--- | :--- | :--- | :--- |
| `register(...)` | `POST /auth/register` | `false` | `ApiResult<AuthSession>` | Registers a new user account. |
| `login(...)` | `POST /auth/login` | `false` | `ApiResult<AuthSession>` | Authenticates user credentials. |
| `refresh(refreshToken)` | `POST /auth/refresh` | `false` | `ApiResult<AuthSession>` | Obtains a new token pair using a refresh token. |
| `logout(refreshToken)` | `POST /auth/logout` | `true` | `ApiResult<String>` | Revokes active session tokens on backend. |
| `me()` | `GET /auth/me` | `true` | `ApiResult<ApiUser>` | Fetches the authenticated user profile. |

---

### `PostApiService` ([post_api_service.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/services/post_api_service.dart))
Handles CRUD operations and pagination queries for blog posts.

| Method | HTTP Verb & Endpoint | Query / Body Params | Returns | Description |
| :--- | :--- | :--- | :--- | :--- |
| `list(...)` | `GET /posts` | `page`, `limit`, `search`, `published`, `userId`, `sort`, `order` | `ApiResult<PaginatedPosts>` | Fetches paginated & filtered posts list. |
| `find(id)` | `GET /posts/:id` | Path parameter `id` | `ApiResult<ApiPost>` | Fetches a single post by ID. |
| `create(...)` | `POST /posts` | Body: `title`, `body`, `published`, `userId` | `ApiResult<ApiPost>` | Creates a new post. |
| `replace(...)` | `PUT /posts/:id` | Body: Full replacement object | `ApiResult<ApiPost>` | Replaces post details (PUT). |
| `update(id, values)` | `PATCH /posts/:id` | Body: Partial update map | `ApiResult<ApiPost>` | Updates specific fields of a post (PATCH). |
| `remove(id)` | `DELETE /posts/:id` | Path parameter `id` | `ApiResult<void>` | Deletes a post by ID. |

---

### `SystemApiService` ([system_api_service.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/services/system_api_service.dart))
Demonstrates **Scoped Client Configuration** using `LikeClient.scoped(...)` with custom headers (`X-Client-Key`).

```dart
// Custom Scoped Client Setup in SystemApiService constructor
SystemApiService()
    : super(
        client: LikeClient.scoped(
          LikeClientConfig(
            baseUrl: ApiUrls.baseUrl,
            defaultHeaders: const {'X-Client-Key': 'secondary_system_client'},
            authConfig: LikeAuthConfig(),
          ),
        ),
      );
```

| Method | HTTP Verb & Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `metadata()` | `GET /system/metadata` | `false` | Fetches server metadata & client keys. |
| `health()` | `GET /system/health` | `false` | Checks backend health status. |
| `reset()` | `POST /system/reset` | `true` | Resets backend mock data state. |
| `status(code)` | `GET /system/status/:code` | `true` | Simulates HTTP response status codes (e.g., 401, 500). |
| `delay(milliseconds)`| `GET /system/delay/:ms` | `true` | Simulates network latency/delays. |

---

## 2. Repositories Layer (`lib/data/repositories`)

Repositories combine data from services and local storage into clean APIs consumed by UI providers.

### `AuthRepository` ([auth_repository.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/repositories/auth_repository.dart))
Manages session lifecycle, saving tokens into `TokenStorageService` upon successful login/register/refresh.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `login(email, password)` | `Future<ApiResult<AuthSession>>` | Authenticates user and automatically saves session tokens locally. |
| `register(name, email, password)` | `Future<ApiResult<AuthSession>>` | Registers user and automatically saves session tokens locally. |
| `refresh()` | `Future<ApiResult<AuthSession>>` | Reads stored refresh token, fetches new token pair, and updates local storage. |
| `currentUser()` | `Future<ApiResult<ApiUser>>` | Delegates to `AuthApiService.me()`. |
| `logout()` | `Future<void>` | Calls remote logout endpoint (if token exists) and clears local storage. |
| `clearSession()` | `Future<void>` | Directly clears stored tokens locally. |
| `hasSession()` | `Future<bool>` | Checks if valid access & refresh tokens exist in local storage. |

---

### `PostRepository` ([post_repository.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/repositories/post_repository.dart))
Encapsulates post queries and mutations for presentation logic.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `list({page, search, published})` | `Future<ApiResult<PaginatedPosts>>` | Queries paginated posts list. |
| `find(id)` | `Future<ApiResult<ApiPost>>` | Fetches single post record. |
| `create({title, body, published, userId})` | `Future<ApiResult<ApiPost>>` | Creates post item. |
| `replace({id, title, body, published, userId})` | `Future<ApiResult<ApiPost>>` | Replaces post record. |
| `togglePublished(post)` | `Future<ApiResult<ApiPost>>` | Toggles post's `published` state using PATCH update. |
| `remove(id)` | `Future<ApiResult<void>>` | Deletes post record. |

---

### `SystemRepository` ([system_repository.dart](file:///home/ja5p3r/Projects/packages/like/example/lib/data/repositories/system_repository.dart))
Directly exposes health checks, diagnostic endpoints, and delay/status mocks to dev tools and UI dashboards.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `metadata()` | `Future<ApiResult<Map<String, dynamic>>>` | Returns server metadata. |
| `health()` | `Future<ApiResult<Map<String, dynamic>>>` | Returns backend health payload. |
| `reset()` | `Future<ApiResult<Map<String, dynamic>>>` | Triggers backend mock database reset. |
| `status(code)` | `Future<ApiResult<Map<String, dynamic>>>` | Tests specific HTTP status code responses. |
| `delay(milliseconds)` | `Future<ApiResult<Map<String, dynamic>>>` | Tests response handling with network latency. |
