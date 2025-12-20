# NekoLc Api

This is the API specification document for [NekoLc](https://github.com/moehoshio/NekoLauncher), defining the API protocols, formats, error handling, and more for NekoLc.  
Servers can be implemented in any language, but all supported APIs should comply with these specifications.

**API Specification Version**: 0.0.4

**Conventions**:  

General:  
[Definition](#definition) [Protocol](#protocol)  
Server:  
[Errors](#errors) [Meta](#meta)  
Client:  
[Preferences](#preferences) [ClientInfo](#clientinfo)  

[**Apis**](#apis) :

- [Testing](#testing)
- [Api](#api)
  - [Account](#account)
  - [Launcher](#launcher)
- [WebSocket](#websocket)
- [Static Deployment](#static-deployment)

## Definition

1. "coreVersion": This represents the version of NekoLc.
2. "resourceVersion": This represents the version of any resources managed, maintained, or upgraded by NekoLc.

## Protocol

1. In most cases, we use JSON for data interaction.
2. The client and server must include the header: "Content-Type: application/json".
3. All request bodies should use the `<Subject/Action>Request` format, and responses should use `<Subject/Action>Response`.
    - `<Subject/Action>Request`: The request body format, which is a JSON object containing the request parameters.
    - `<Subject/Action>Response`: The response body format, which is a JSON object containing the response data.
    Example:

    ```json
    {
      "loginRequest": {
         "username": "user",
         "password": "pass"
      },
      // Additional information, such as preferences
      "preferences": {
         "language": "en"
      }
    }
    ```

4. If authentication is required, include the header Authorization: Bearer {token} in the request.

5. HTTP status codes:  
    These represent the HTTP status codes that should be used in NekoLc, but not all APIs are required to use only these codes, nor are these the only possible codes that may be returned. For example, reverse proxy servers or CDNs may return other status codes. However, within NekoLc, these codes should be considered standard.

    - 200: Success, the request was processed successfully
    - 204: Request successful, no content to return
    - 206: Partial content returned successfully
    - 400: Client error, invalid request or format error, etc.
    - 401: Unauthorized, valid authentication credentials required
    - 404: Not found
    - 429: Too many requests, try again later
    - 500: Server error, internal error
    - 501: Method not supported, should be treated as a client error
    - 503: Service unavailable, the service is currently unavailable, such as during maintenance

## Errors

Standard error response format:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| errors | array | List of error objects | ... |
| error[].error | string | Error type | e.g ForClientError, ForServerError... |
| error[].errorType | string | Error operation | e.g "InvalidRequest", "NotFound", "InternalError"... |
| error[].errorMessage | string | A human-readable error message describing the issue | ... |
| other fields | ... | Other content ... if any | ... |

Example:

```json
{
    "errors": [
        {
            "error": "ForClientError",
            "errorType": "InvalidRequest",
            "errorMessage": "The request is invalid."
        }
        // ...
    ]
    // other content ... if any
}
```

All requests, if an error occurs, should return the above standard error format.

## Meta

API meta information should be included in every API response, with the following structure:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| meta | object | Meta information object | ... |
| meta.apiVersion | string | API version | "1.0.0" |
| meta.minApiVersion | string | Minimum required API version | "1.0.0" |
| meta.buildVersion | string | Build version | "20240601" |
| meta.timestamp | number | Server time (UTCZ Timestamp) | 1685625600 |
| meta.releaseDate | string | Release date (ISO 8601 format) | "YYYY-MM-DDTHH:MM:SSZ" |
| meta.isDeprecated | boolean | Whether this API version is deprecated | false |
| meta.deprecatedMessage | string | Deprecation info if deprecated | "This version is deprecated" |

Example:

```json
{
    "meta": {
        "apiVersion": "1.0.0",
        "minApiVersion": "1.0.0",
        "buildVersion": "20240601",
        "timestamp": 1685625600,
        "releaseDate": "2024-06-01T12:00:00Z",
        "isDeprecated": false,
        "deprecatedMessage": ""
    }
}
```

## preferences

The `preferences` field is used to pass user preferences, such as language settings. It should be included in the request body of APIs that support it.
Most APIs should support preferences. The structure is as follows:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| preferences | object | User preferences object | ... |
| preferences.language | string | Preferred language | "en" |

Example:

```json
{
    "preferences": {
        "language": "en"
    }
}
```

For example, if supported, error messages can also be returned according to the preferred language

## ClientInfo

The `clientInfo` is used to pass information about the client making the request. It should be included in the request body of APIs that support it.

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| clientInfo | object | Client information object | ... |
| clientInfo.app | object | Application information | ... |
| clientInfo.system | object | System information | ... |
| clientInfo.extra | object | Extra information, Any custom fields | ... |
| clientInfo.deviceId | string | Device ID, such as UUID or build ID | "device-uuid-123" |

***App***

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| app | object | Application information | ... |
| app.appName | string | Application name | "MyApp" |
| app.coreVersion | string | Core version | "1.0.0" |
| app.resourceVersion | string | Resource version | "2.0.0" |
| app.buildId | string | Build ID , e.g date + time | "20240709184724" |

***system***

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| system | object | System information | ... |
| system.os | string | Operating system | "windows" |
| system.arch | string | CPU architecture | "x64" |
| system.osVersion | string | The meaning of this key changes depending on the context. In a request, it represents the client's OS version (e.g., client version number). In a response, it represents the required version information (regular expression). | "10.0.19042" or "^10\\." |

Example:

```json
{
    "clientInfo": {
        "app": {
            "appName": "MyApp",
            "coreVersion": "1.0.0",
            "resourceVersion": "2.0.0",
            "buildId": "20240709N1"
        },
        "system": {
            "os": "windows",
            "arch": "x64",
            // "osVersion": "10.0.19042" // Client system version
            // or
            // "osVersion": "^10\\." // Required client system version regex    
        },
        "extra": {
            // Any additional information
        },
        "deviceId": "device-uuid-123"
    }
}
```

## Apis

### /testing/

- `/v0/testing/ping` : get  
  - Tests connectivity, generally should not have restrictions
    - Custom return content, typically HTTP code 200 indicates success
- `/v0/testing/echo` : post , only debug
  - Post any content, and the server will return the same content.
    - Optional: Require verification of whether the authentication token header is correct and whether the format (such as JSON) is valid.
    - Note: This API should only be used in debug mode and must not be available in production environments.

### /api/

#### Account

- `/v0/api/auth/login` : post , optional

  - Obtain accessToken and refreshToken for authentication

    post：

    - Authentication with account and password (requires account system)

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | loginResponse.username | string | Username | "user" |
    | loginResponse.password | string | Password | "pass" |
    | preferences | object | User [preferences](#preferences) | ... |

    or

    - Authentication using a unique identifier to generate a hash value

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | loginResponse.identifier | string | Unique identifier, e.g. device UUID, build ID, or a randomly generated string | "device-uuid", "build-id", "random-string" |
    | loginResponse.timestamp | number | UTCZ Timestamp | 1685625600 |
    | loginResponse.signature | string | Hash signature, generated as: base64Encode(SHA256(id:timestamp:secret)). Concatenate the id and timestamp with the secret using a colon (:) as the separator, hash the resulting string with SHA256, then encode the hash value in base64. | "..." |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "loginRequest": {
            "username": "user",
            "password": "pass"
        },
        "preferences": {
            // ...
        }
    }
    ```

    or

    ```json
    {
        "loginRequest": {
            "identifier": "device-uuid",
            "timestamp": 1685625600,
            "signature": "base64-encoded-signature"
        },
        "preferences": {
            // ...
        }
    }
    ```

    - For signature-based authentication, the server should enforce a validity period for the timestamp, typically limiting it to within 10 minutes. That is, if the timestamp differs from the server's current time by more than 10 minutes, the authentication should be considered invalid.
    - For debugging purposes, you may skip timestamp validity checks in debug mode.

    **Response**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | loginResponse.accessToken | string | Access token | "token-abc" |
    | loginResponse.refreshToken | string | Refresh token | "refresh-xyz" |
    | meta | object | Api [meta](#meta) information | ... |

    Example:

    ```json
    {
        "loginResponse": {
            "accessToken": "token-abc",
            "refreshToken": "refresh-xyz"
        },
        "meta": {
            "apiVersion": "1.0.0"
        }
    }
    ```

    - If the account system is not implemented, return HTTP 501
    - If the account system is implemented but authentication fails, return HTTP 401

    **Rate limiting (recommended)**

    - Apply rate limits to `/v0/api/auth/login` to mitigate brute-force attacks. Example policies (adjust per deployment)
    - On limit breach, return HTTP 429 with standard error format. Example:

    ```json
    {
        "errors": [
            {
                "error": "ForClientError",
                "errorType": "TooManyRequests",
                "errorMessage": "Too many login attempts. Please try again later."
            }
        ],
        "meta": {
            // apiVersion ...
        }
    }
    ```

    - **About refreshToken validity:**
    - When a new refreshToken is obtained, it is recommended to immediately invalidate the previous refreshToken to enhance security and prevent reuse of old tokens.
    - If multi-device login is required, consider allowing multiple refreshTokens to exist in parallel, but each refreshToken should have its own validity period. This can be a fixed time (e.g., 30 days), or based on the last usage timestamp (e.g., expires 15 days after last use).

- `/v0/api/auth/register` : get , optional

  - Provide a standalone account registration entry that does not require authentication

  - Server behavior:

  - Return HTTP 200 with the registration URL in the response body, or
  - Respond with HTTP 302 redirecting to the actual registration page (no body required)
  - If the account system is not implemented, return HTTP 501
  - If registration is temporarily closed, servers may return HTTP 403 or 404

    **Response (when returning 200)**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | registerResponse.registerUrl | string | Registration page URL | "<https://example.com/register>" |
    | meta | object | Api [meta](#meta) information | ... |

    Example:

    ```json
        {
                "registerResponse": {
                        "registerUrl": "https://example.com/register"
                },
                "meta": {
                        "apiVersion": "1.0.0"
                }
        }
    ```

- `/v0/api/auth/refresh` : post , optional

  - Obtain a new accessToken using refreshToken

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | refreshRequest.refreshToken | string | Refresh token | "refresh-xyz" |

    Example:

    ```json
    {
        "refreshRequest": {
            "refreshToken": "refresh-xyz"
        }
    }
    ```

    **Response**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | refreshResponse.accessToken | string | New access token | "token-abc" |
    | meta | object | Api [meta](#meta) information | ... |

    Example:

    ```json
    {
        "refreshResponse": {
            "accessToken": "token-abc"
        },
        "meta": {
            "apiVersion": "1.0.0"
        }
    }
    ```

  - If the account system is not implemented, return HTTP 501
  - If the refreshToken is invalid/expired, return HTTP 401

- `/v0/api/auth/validate` : post , optional

  - Validate the accessToken

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | validateRequest.accessToken | string | Access token | "token-abc" |

    Example:

    ```json
    {
        "validateRequest": {
            "accessToken": "token-abc"
        }
    }
    ```

    **Response**：204 (No Content) for valid, 401 for invalid/expired

- `/v0/api/auth/logout` : post, optional

  - Immediately invalidate accessToken and refreshToken

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | logoutRequest.accessToken | string | Access token | "token-abc" |
    | logoutRequest.refreshToken | string | Refresh token | "refresh-xyz" |

    Example:

    ```json
    {
        "logoutRequest": {
            "accessToken": "token-abc",
            "refreshToken": "refresh-xyz"
        }
    }
    ```

    **Response**：204 (No Content) for success, 500 for server error

#### Launcher

- `/v0/api/launcherConfig` : post

  - Obtain the configuration of the launcher
  - No authentication required if only `clientInfo` is needed

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | launcherConfigRequest | object | ... | ... |
    | launcherConfigRequest.clientInfo | object | [Client information](#clientinfo) | ... |
    | launcherConfigRequest.timestamp | number | UTCZ Timestamp | 1685625600 |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "launcherConfigRequest": {
            "clientInfo": {
                // ...
            },
            "timestamp": 1234567890
        },
        "preferences": {
            // ...
        }
    }
    ```

    **Response**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | launcherConfigResponse | object | | ... |
    | launcherConfigResponse.host | array | Host list | ["host1"] |
    | launcherConfigResponse.webSocket | object | WebSocket config | ... |
    | launcherConfigResponse.retryIntervalSec | number | Retry interval | 5 |
    | launcherConfigResponse.maxRetryCount | number | Max retry count | 3 |
    | launcherConfigResponse.security | object | Security config | ... |
    | launcherConfigResponse.featuresFlags | object | Feature flags | ... |
    | meta | object | Api [meta](#meta) information | ... |

    ***WebSocket***:

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | webSocket | object | WebSocket config | ... |
    | webSocket.enable | boolean | Enable WebSocket | true |
    | webSocket.socketHost | string | WebSocket host | "wss://..." |
    | webSocket.heartbeatIntervalSec | number | Heartbeat interval | 30 |

    ***Security***:

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | security | object | Security config | ... |
    | security.enableAuthentication | boolean | Enable authentication | true |
    | security.tokenExpirationSec | number | Token expiration (seconds) | 3600 |
    | security.refreshTokenExpirationDays | number | Refresh token expiration (days) | 30 |
    | security.loginUrl | string | Login URL , can be empty to use default| "/login" |
    | security.logoutUrl | string | Logout URL , can be empty to use default| "/logout" |
    | security.refreshUrl | string | Refresh URL, can be empty to use default | "/refresh" |
    | security.registerUrl | string | Registration URL, can be empty to use default; omit if registration is not supported | "/register" |

    Example:

    ```json
    {
        "launcherConfigResponse": {
            "host": ["host1"],
            "webSocket": {
                "enable": true,
                "socketHost": "wss://...",
                "heartbeatIntervalSec": 30
            },
            "retryIntervalSec": 5,
            "maxRetryCount": 3,
            "security": {
                "enableAuthentication": true,
                "tokenExpirationSec": 3600,
                "refreshTokenExpirationDays": 30,
                "loginUrl": "/login",
                "logoutUrl": "/logout",
                "refreshUrl": "/refresh",
                "registerUrl": "/register"
            },
            "featuresFlags": {
                "ui": {
                    "enableDevHint": true
                },
                "enableFeatureA": true,
                "enableFeatureB": false
            }
        },
        "meta": {
            "apiVersion": "1.0.0"
            // ...
        }
    }
    ```

    - If `security.enableAuthentication` is `true`, clients should be able to discover a registration URL without requiring prior authentication. Common approaches:
    - Allow `/v0/api/launcherConfig` to be called without a token when the server only needs clientInfo.
    - The `featuresFlags` field can be extended as needed. These fields can be used to control the enabling or disabling of client features.

- `/v0/api/maintenance` : post

  - Check if the `service` is in maintenance mode

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | maintenanceRequest | object | Maintenance check parameters | ... |
    | maintenanceRequest.clientInfo | object | [Client information](#clientinfo) | ... |
    | maintenanceRequest.timestamp | number | UTCZ Timestamp | 1685625600 |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "maintenanceRequest": {
            "clientInfo": {
                // ...
            },
            "timestamp": 1685625600
        },
        "preferences": {
            // ...
        }
    }
    ```

    **Response**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | maintenanceResponse.status | string | Maintenance status | "scheduled", "progress", "completed"(Only static deployment) |
    | maintenanceResponse.message | string | Maintenance message | "Planned maintenance" |
    | maintenanceResponse.startTime | string | Start time (ISO 8601 format) | "2024-06-01T12:00:00Z" |
    | maintenanceResponse.exEndTime | string | Expected end time (ISO 8601 format) | "2024-06-01T14:00:00Z" |
    | maintenanceResponse.posterUrl | string | Poster URL | "https://..." |
    | maintenanceResponse.link | string | Announcement link | "https://..." |
    | meta | object | Api [meta](#meta) information | ... |

    Example:

    ```json
    {
        "maintenanceResponse": {
            "status": "scheduled",
            "message": "Planned maintenance",
            "startTime": "2024-06-01T12:00:00Z",
            "exEndTime": "2024-06-01T14:00:00Z",
            "posterUrl": "https://...",
            "link": "https://..."
        },
        "meta": {
            "apiVersion": "1.0.0"
            // ...
        }
    }
    ```

  - status: "scheduled", "progress"
    - "scheduled": Maintenance is planned but not yet started.
    - "progress": Maintenance is currently underway.
  - If the service is not in maintenance mode, return code 204 (No Content)

- `/v0/api/checkUpdates` : post

  - Check for updates

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | updateRequest | object | Update check parameters | ... |
    | updateRequest.clientInfo | object | [Client information](#clientinfo) | ... |
    | updateRequest.timestamp | number | UTCZ Timestamp | 1685625600 |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "updateRequest": {
            "clientInfo": {
                // ...
            },
            "timestamp": 1685625600
        },
        "preferences": {
            // ...
        }
    }
    ```

    **Response**：

  - If there are no updates, return code 204.
  - If the server is in maintenance mode, return code 503 (Service Unavailable) with maintenance information. (This applies to cases where the maintenance API and update API are not strongly consistent, and the update API is under maintenance. Specifically, if the maintenance status is checked before checking for updates, there is no need to handle separate maintenance status for the update API.)
  - If the request is invalid, return code 400 (Bad Request) with error information.
  - If there is an update, return code 200 and include update information.

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | updateResponse | object | Update information | ... |
    | updateResponse.title | string | Update title | "New version" |
    | updateResponse.description | string | Update description | "Bug fixes" |
    | updateResponse.posterUrl | string | Poster URL | "https://..." |
    | updateResponse.publishTime | string | Publish time (ISO 8601 format) | "2024-06-01T12:00:00Z" |
    | updateResponse.resourceVersion | string | If this update does not involve a resource version, this key can be absent or an empty string | "2.0.1" |
    | updateResponse.isMandatory | boolean | Is mandatory update | true |
    | updateResponse.files | array | Update files | [...] |
    | meta | object | Api [meta](#meta) information | ... |

    ***File Metadata***

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | files | array | Update files | [...] |
    | files[].url | string | File download URL | "https://..." |
    | files[].fileName | string | File name | "main.exe" |
    | files[].checksum | string | File checksum | "abcdef..." |
    | files[].downloadMeta | object | Download metadata | ... |
    | files[].downloadMeta.hashAlgorithm | string | Hash algorithm | md5 , sha1 ,sha256 ,sha512 |
    | files[].downloadMeta.suggestMultiThread | boolean | Suggest multi-thread download | false |
    | files[].downloadMeta.isCoreFile | boolean | Is core file | true |
    | files[].downloadMeta.isAbsoluteUrl | boolean | If not absolute url , an use current host. | true |

    Example:

    ```json
    {
        "updateResponse": {
            "title": "New version",
            "description": "Bug fixes",
            "posterUrl": "https://...",
            "publishTime": "2024-06-01T12:00:00Z",
            "resourceVersion": "2.0.1",
            "isMandatory": true,
            "files": [
                {
                    "url": "https://...",
                    "fileName": "main.exe",
                    "checksum": "abcdef...",
                    "downloadMeta": {
                        "hashAlgorithm": "sha256",
                        "suggestMultiThread": false,
                        "isCoreFile": true,
                        "isAbsoluteUrl": true
                    }
                }
            ]
        },
        "meta": {
            "apiVersion": "1.0.0"
            // ...
        }
    }
    ```

  - If the main program (i.e., Nekolc core, including libraries) needs to be updated, The main program, and main libraries should be included in the URL. The update program is then run, and main program exits.
  - The update program will update the main program and files by replacing them with the already downloaded versions, and then it will launch the main program.
  - If only resources need to be updated, the update is completed as soon as the download finishes.

- `/v0/api/news` : post , optional

  - Fetch recent news/announcements for display in the client.

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | newsRequest | object | News query parameters | ... |
    | newsRequest.clientInfo | object | [Client information](#clientinfo) | ... |
    | newsRequest.timestamp | number | UTCZ Timestamp | 1685625600 |
    | newsRequest.limit | number | Optional, max items to return (e.g., default 10, max 50) | 10 |
    | newsRequest.categories | array | Optional, filter by categories | ["general", "maintenance"] |
    | newsRequest.lastId | string | Optional, for pagination/offset; return items after this id | "news-001" |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "newsRequest": {
            "clientInfo": {
                // ...
            },
            "timestamp": 1685625600,
            "limit": 5,
            "categories": ["general"],
            "lastId": "news-001"
        },
        "preferences": {
            // ...
        }
    }
    ```

    **Response**：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | newsResponse | object | News payload | ... |
    | newsResponse.items | array | News items | [...] |
    | newsResponse.items[].id | string | News id | "news-002" |
    | newsResponse.items[].title | string | Title | "Server maintenance" |
    | newsResponse.items[].summary | string | Short summary | "Planned downtime" |
    | newsResponse.items[].content | string | Optional, rich text/markdown content | "..." |
    | newsResponse.items[].posterUrl | string | Optional, poster/cover image URL | "https://.../poster.png" |
    | newsResponse.items[].link | string | Optional, external link | "https://..." |
    | newsResponse.items[].publishTime | string | Publish time (ISO 8601) | "2024-06-01T12:00:00Z" |
    | newsResponse.items[].category | string | Category | "maintenance" |
    | newsResponse.items[].tags | array | Optional tags | ["windows", "update"] |
    | newsResponse.items[].priority | number | Optional, higher value means higher priority | 10 |
    | newsResponse.hasMore | boolean | Whether more items are available for pagination | false |
    | meta | object | Api [meta](#meta) information | ... |

    Example:

    ```json
    {
        "newsResponse": {
            "items": [
                {
                    "id": "news-002",
                    "title": "Server maintenance",
                    "summary": "Planned downtime",
                    "content": "...",
                    "posterUrl": "https://.../poster.png",
                    "link": "https://...",
                    "publishTime": "2024-06-01T12:00:00Z",
                    "category": "maintenance",
                    "tags": ["windows", "update"],
                    "priority": 10
                }
            ],
            "hasMore": false
        },
        "meta": {
            "apiVersion": "1.0.0"
            // ...
        }
    }
    ```

  - Status codes:
    - 200: News returned
    - 204: No news available
    - 400: Invalid request (e.g., invalid pagination token)
    - 503: Service unavailable or under maintenance (may include maintenance information)
  - Notes:
    - If maintenance is already reported via `/v0/api/maintenance`, this API may also return 503 with the same payload for consistency.
    - Content fields are assumed to be plaintext or markdown; clients decide how to render them.
    - If authentication is enabled, standard Authorization header applies.

- `/v0/api/feedbackLog` : post

  - Submit feedback logs

    post：

    | Field | Type | Description | value/example |
    | --- | --- | --- | --- |
    | feedbackLogRequest | object | Feedback log information | ... |
    | feedbackLogRequest.clientInfo | object | [Client information](#clientinfo) | ... |
    | feedbackLogRequest.timestamp | number | UTCZ Timestamp | 1685625600 |
    | feedbackLog.content | string | Feedback content | "Log content..." |
    | preferences | object | User [preferences](#preferences) | ... |

    Example:

    ```json
    {
        "feedbackLogRequest": {
            "clientInfo": {
                // ...
            },
            "timestamp": 1685625600,
            "content": "Log content..."
        },
        "preferences": {
            // ...
        }
    }
    ```

  - Return 204 for success, 400 for client error, 500 for server error.
  - For example, if either the core or resource version is a non-existent version, return a client error.

## WebSocket

In the API, the use of WebSocket is optional.  
Whether it is enabled, the connection host, and other configurations are returned by the configuration API `/v0/api/launcherConfig`.  
The server can send update and maintenance notifications, and the client can report feedback information.  
This ensures real-time communication, preventing situations where a new version is released right after an update check.  

We only define the protocol and format for the WebSocket API, and the server can implement it as needed.  

Server-side WebSocket API should follow the following protocol:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| action | string | Action type ("ping", "pong", "notify") | "notify" |
| messageId | string | Optional, message history compensation | "msg-123" |
| notifyChanged | object | Notification change object | ... |
| notifyChanged.type | string | Notification type ("update", "maintenance") | "update" |
| notifyChanged.clientInfo | object | Applicable [Client information](#clientinfo) | ... |
| notifyChanged.message | string | Notification message | "Update available" |
| errors | array | Standard error response format, if any | ... |
| meta | object | Api [meta](#meta) information | ... |

Example:

```json
{
    "action": "notify",
    "messageId": "msg-123",
    "notifyChanged": {
        "type": "update",
        "message": "Update available",
        "clientInfo": {
            // ...
        }
    },
    "meta": {
        // ...
    }
}
```

- if the action is "notify", the server can send a notification message to the client.

Client-side WebSocket API should follow the following protocol:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| action | string | Action type ("ping", "pong", "query") | "ping" |
| accessToken | string | Optional, if authentication is enabled | "token-abc" |
| lastMessageId | string | Optional, message history compensation | "msg-122" |
| clientInfo | object | [Client information](#clientinfo) | ... |
| timestamp | number | UTCZ Timestamp | 1685625600 |
| preferences | object | User [preferences](#preferences) | ... |

Example:

```json
{
    "action": "ping",
    "accessToken": "token-abc",
    "lastMessageId": "msg-122",
    "clientInfo": {    
        // ...
    },
    "timestamp": 1685625600,
    "preferences": {
        // ...
    }
}
```

- If the action is "query", the client can send a request to query the latest notification or status.

Whether on the client or server side, if a ping request is received, a message with the action "pong" should be sent in response.

## Static Deployment

Some features support static deployment on the server side, but there are certain limitations:

- No authentication is possible.
- Incremental updates are not supported (each update requires a full download).
- No multilingual message support (including update notifications, maintenance information, etc.)
- No feedback mechanism.
- No differentiated adjustments; it is not possible to dynamically adjust based on client status, region, version, etc.
- For example, it is not possible to maintain only specific versions or specific clients.

For static deployment, we only define the API protocol format.

Remote configuration URL: GET  

**Response**:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| launcherConfigResponse | object | Launcher configuration object | ... |
| launcherConfigResponse.checkUpdateUrls | array | Update URLs by os:arch:version key | ... |
| launcherConfigResponse.checkUpdateUrls[].system | string | Operating system | "windows" |
| launcherConfigResponse.checkUpdateUrls[].system.arch | string | Architecture | "x64" |
| launcherConfigResponse.checkUpdateUrls[].system.osVersion | string | OS Version regex | "^10\\." |
| launcherConfigResponse.checkUpdateUrls[].url | string | Update URL | "https://.../windows-x64.json" |
| maintenanceResponse | object | Maintenance information | ... |
| maintenanceResponse.status | string | Maintenance status ("scheduled", "progress", "completed") | "scheduled" |

Example:

```json
{
    "launcherConfigResponse": {
        "checkUpdateUrls": [
            {
                "system": { // same as clientInfo.system
                    "os": "windows",
                    "arch": "x64",
                    "osVersion": "^10\\."
                },
                "url": "https://example.com/update/windows-x64.json"
            },
            {
                // ...
            }
        ]
        // ...other launcherConfig fields...
    },
    "maintenanceResponse": {
        "status": "completed",
        // ...other maintenance fields...
    }
}
```

- If you only want to statically deploy the configuration to a CDN or hosting service, while leaving other logic to the backend, you can include only the `launcherConfigResponse` field.

Check update URL: GET  

**Response**:

| Field | Type | Description | value/example |
| --- | --- | --- | --- |
| coreVersion | string | Core version | "1.0.0" |
| resourceVersion | string | Resource version | "2.0.0" |
| updateInformation | object | Update information (same as update check) | ... |

Example:

```json
{
    "coreVersion": "1.0.0",
    "resourceVersion": "2.0.0",
    "updateInformation": {
        // ...same as update check format...
    }
}
```
