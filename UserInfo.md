# UserInfo Subsystem

Location: `godot_epic_extension/src/UserInfo`

Summary:
Handles querying and caching user profile information (display name, nickname, locale, country, etc.) for EOS users. Other subsystems (Friends, Achievements) rely on this cache to present friendly names.

Supported functions

| Function (interface) | Supported | Notes |
| --- | ---: | --- |
| QueryUserInfo(local_user_id, target_user_id) | Yes | Initiates EOS user info query and caches result. |
| GetCachedUserInfo(local_user_id, target_user_id) | Yes | Returns cached dictionary or empty dict if not present. |
| GetUserDisplayName(local_user_id, target_user_id) | Yes | Convenience method that returns display name or nickname fallback. |
| IsUserInfoCached(local_user_id, target_user_id) | Yes | Returns true if cached. |
| ClearCache() | Yes | Clears internal cache. |

Notes, limitations & TODOs:
- The subsystem is used by FriendsSubsystem to provide friendly display names. When the cache is missing, callers must trigger `QueryUserInfo` explicitly.
- Consider adding batch query helpers or an API that waits for a set of user info queries to complete and returns a consolidated result.

Implementation files:
- `UserInfoSubsystem.h` / `UserInfoSubsystem.cpp`

## EOS SDK coverage

Mapping of EOS_UserInfo_* SDK functions to whether the extension currently calls them.

| EOS function | Implemented by extension | Notes |
| --- | ---: | --- |
| EOS_UserInfo_QueryUserInfo | Yes | Called in `QueryUserInfo()` to request a user's info. |
| EOS_UserInfo_CopyUserInfo | Yes | Used in `copy_user_info_to_dictionary()` to read cached user info. |
| EOS_UserInfo_Release | Yes | Called after copying `EOS_UserInfo` to release SDK memory. |
| EOS_Platform_GetUserInfoInterface | Yes | Platform is used to obtain the `UserInfo` interface. |

Notes:
- The UserInfo subsystem relies on EOS SDK copy/release semantics and does not maintain a separate cache beyond what the EOS SDK provides.
