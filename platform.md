# Platform Subsystem

Location: `godot_epic_extension/src/Platform`

Summary:
Responsible for EOS SDK initialization, platform creation, tick integration and shutdown. This is the foundational subsystem that other subsystems depend on.

Supported functions

| Function (interface) | Supported | Notes |
| --- | ---: | --- |
| InitializePlatform(options) | Yes | Initializes EOS SDK and creates an EOS platform handle. Keeps temporary CharString objects alive for pointer lifetime. Performs basic validation of required options. |
| GetPlatformHandle() | Yes | Returns EOS_HPlatform handle or nullptr. |
| IsOnline() | Yes | Returns true if platform initialized and online. |
| SetLogLevel(level) | Yes | Maps integer levels to EOS log levels and calls EOS_Logging_SetLogLevel. |

Notes, limitations & TODOs:
- `InitializePlatform()` will call `EOS_Initialize` and `EOS_Platform_Create` and will `EOS_Shutdown()` if platform creation fails — this behavior is implemented but ensure host app handles failures gracefully.
- The subsystem uses `WARN_PRINT` for successful initialization and `printerr` for errors; logging severity should be reviewed for consistency.

Implementation files:
- `PlatformSubsystem.h` / `PlatformSubsystem.cpp`

## EOS SDK coverage

Mapping of core EOS platform functions to whether the extension uses them.

| EOS function | Implemented by extension | Notes |
| --- | ---: | --- |
| EOS_Initialize | Yes | Called in `PlatformSubsystem::InitializePlatform()` to initialize the EOS SDK. |
| EOS_Shutdown | Yes | Called in `PlatformSubsystem::Shutdown()`. |
| EOS_Platform_Create | Yes | Used to create the platform instance with provided options. |
| EOS_Platform_Release | Yes | Called in `Shutdown()` to release the platform handle. |
| EOS_Platform_Tick | Yes | Called in `Tick()` to advance the EOS platform. |
| EOS_Platform_GetAuthInterface | Yes | Used by subsystems to access auth APIs. |
| EOS_Platform_GetConnectInterface | Yes | Used by Authentication subsystem. |
| EOS_Platform_GetAchievementsInterface | Yes | Used by Achievements subsystem. |
| EOS_Platform_GetLeaderboardsInterface | Yes | Used by Leaderboards subsystem. |
| EOS_Platform_GetFriendsInterface | Yes | Used by Friends subsystem. |
| EOS_Platform_GetUserInfoInterface | Yes | Used by UserInfo subsystem. |
| EOS_Platform_GetStatsInterface | Yes | Used by Achievements subsystem for stats. |
| EOS_Logging_SetLogLevel | Yes | Used by `SetLogLevel()` mapping. |

Notes:
- `PlatformSubsystem` centralizes EOS init, create, tick and shutdown; most other subsystems obtain EOS interfaces from the platform handle.
