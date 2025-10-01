# Friends Subsystem

Location: `godot_epic_extension/src/Friends`

Summary:
Provides querying of the user's friends list, retrieving cached friends list entries, and querying per-friend detailed user info via the `UserInfo` subsystem.

Supported functions

| Function (interface) | Supported | Notes |
| --- | ---: | --- |
| QueryFriends() | Yes | Initiates EOS friends list query; requires authenticated user. |
| GetFriendsList() | Yes (cached) | Returns cached list; warns if not yet cached. |
| GetFriendInfo(friend_id) | Yes | Returns friend info from `UserInfo` cache if available; otherwise indicates to call `QueryFriendInfo()` first. |
| QueryFriendInfo(friend_id) | Yes | Uses `UserInfo` subsystem to query and cache a friend's info. |
| QueryAllFriendsInfo() | Yes | Iterates cached friends and requests `UserInfo` queries for each cached friend; returns false if friends list not cached. |
| SetFriendsQueryCallback(callback) | Yes | Stores Callable invoked after query completes. |
| SetFriendInfoQueryCallback(callback) | Yes | Stores Callable invoked after friend info queries.

Notes, limitations & TODOs:
- `GetFriendsList()` requires that `QueryFriends()` has previously completed successfully; otherwise callers receive an empty list and a warning. Consider `QueryAllFriendsInfo()` automatically triggering `QueryFriends()` if not cached.
- Many logging paths use `printerr` for non-fatal states; consider demoting these to warnings/info.

Implementation files:
- `FriendsSubsystem.h` / `FriendsSubsystem.cpp`

## EOS SDK coverage

Mapping of EOS_Friends_* SDK functions to whether the extension currently calls them.

| EOS function | Implemented by extension | Notes |
| --- | ---: | --- |
| EOS_Friends_QueryFriends | Yes | Called in `QueryFriends()`. |
| EOS_Friends_SendInvite | No | Not exposed by current public API. |
| EOS_Friends_AcceptInvite | No | Not exposed. |
| EOS_Friends_RejectInvite | No | Not exposed. |
| EOS_Friends_GetFriendsCount | Yes | Used in `update_friends_list()` to get count. |
| EOS_Friends_GetFriendAtIndex | Yes | Used to iterate and fetch each EpicAccountId. |
| EOS_Friends_GetStatus | Yes | Used to determine friend relationship for each entry. |
| EOS_Friends_AddNotifyFriendsUpdate | No | Notification registration not present in current code. |
| EOS_Friends_RemoveNotifyFriendsUpdate | No | Not used. |

Notes:
- The Friends subsystem primarily reads the cached friends list and queries per-friend info via `UserInfoSubsystem`. Invite/send/accept flows are not currently implemented.
