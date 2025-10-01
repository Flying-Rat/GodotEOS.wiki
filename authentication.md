# Authentication Subsystem

Location: `godot_epic_extension/src/Authentication`

Summary:
The Authentication subsystem wraps EOS Auth/Connect and provides multiple login flows, logout handling, and exposes user identifiers and callbacks back to Godot.

Supported functions

| Function (interface) | Supported | Notes |
| --- | ---: | --- |
| Login(login_type, credentials) | Yes | Implements `epic_account`, `device_id`, `exchange_code`, `persistent_auth`, `account_portal`, `dev`/`developer` flows. Performs validation of credentials where applicable. |
| Logout() | Yes | Initiates EOS logout on both Connect and Auth interfaces. Uses callbacks to finalize logout and reset state. |
| IsLoggedIn() | Yes | Returns internal `is_logged_in` flag. |
| GetProductUserId() | Yes | Returns `local_user_id` (EOS_ProductUserId). May be nullptr if not logged in. |
| SetProductUserId(product_user_id) | Yes | Sets `local_user_id` directly. |
| GetEpicAccountId() | Yes | Returns `epic_account_id` handle (may be nullptr). |
| GetDisplayName() | Yes | Returns `display_name` cached after login or user info updates. |
| GetLoginStatus() | Yes | Returns EOS login status as int. |
| SetLoginCallback(callback) | Yes | Stores a `Callable` to be invoked on login completion. |
| GetLoginCallback() | Yes | Returns the stored login `Callable`. |
| SetLogoutCallback(callback) | Yes | Stores a `Callable` to be invoked when logout completes. |
| GetLogoutCallback() | Yes | Returns the stored logout `Callable`. |

Notes, limitations & TODOs:
- The implementation relies on the Platform subsystem being initialized and online; login/logout calls will fail early if the platform is not available.
- Logging uses `UtilityFunctions::printerr` for many paths; consider adjusting severity to avoid spamming logs.
- There is comprehensive support for login types; however, error reporting back to callers is primarily through print/err and Callable invocation - ensure UI wiring consumes those callables.

Implementation files:
- `AuthenticationSubsystem.h` / `AuthenticationSubsystem.cpp`

## EOS SDK coverage

Mapping of Auth/Connect SDK functions to whether the extension currently uses them.

| EOS function | Implemented by extension | Notes |
| --- | ---: | --- |
| EOS_Auth_Login | Yes | Used in `perform_epic_account_login()` to perform Epic account logins. |
| EOS_Auth_Logout | Yes | Used in `Logout()` and via `on_auth_logout_complete`. |
| EOS_Auth_LinkAccount | No | LinkAccount not currently invoked by public API. |
| EOS_Auth_CopyIdToken | No | Not used directly; ID token flow is available but not copied here. |
| EOS_Auth_QueryIdToken | No | Not used. |
| EOS_Auth_AddNotifyLoginStatusChanged | Yes | Registered in `setup_notifications()`. |
| EOS_Auth_RemoveNotifyLoginStatusChanged | Yes | Removed in `cleanup_notifications()`. |
| EOS_Connect_Login | Yes | Used for device/dev/exchange_code/persistent auth flows via `perform_device_id_login()` and others. |
| EOS_Connect_Logout | Yes | Used in `Logout()` to invalidate product user sessions. |
| EOS_Connect_CreateDeviceId | No | Not directly called in current flows (device login uses credentials). |
| EOS_Connect_AddNotifyLoginStatusChanged | Yes | Registered in `setup_notifications()`. |
| EOS_Connect_RemoveNotifyLoginStatusChanged | Yes | Removed in `cleanup_notifications()`. |

Notes:
- This table was produced by reading `AuthenticationSubsystem.cpp` and the relevant `eos_auth.h`/`eos_connect.h` headers. If you want more granular per-function notes (exact call sites and callback names), I can expand.

