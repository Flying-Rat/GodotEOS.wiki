# Leaderboards Subsystem

Location: `godot_epic_extension/src/Leaderboards`

Summary:
Handles leaderboard definitions, querying ranks, and querying user scores for specific users.

Supported functions

| Function (interface) | Supported | Notes |
| --- | ---: | --- |
| QueryLeaderboardDefinitions() | Yes | Retrieves leaderboard metadata from EOS. Requires logged-in user. |
| QueryLeaderboardRanks(leaderboard_id, limit) | Yes | Queries ranks for a leaderboard. Preserves leaderboard_id in context to avoid dangling pointers. |
| QueryLeaderboardUserScores(leaderboard_id, user_ids) | Yes | Queries scores for given users. Stores stat_name in context to ensure lifetime. Validates product user IDs. |
| GetLeaderboardDefinitions() | Yes | Returns cached definitions. |
| GetLeaderboardRanks() | Yes | Returns cached ranks. |
| GetLeaderboardUserScores() | Yes | Returns last fetched dictionary of user scores. |
| SetLeaderboardDefinitionsCallback(callback) | Yes | Callable invoked on query completion. |
| SetLeaderboardRanksCallback(callback) | Yes | Callable invoked on rank query completion. |
| SetLeaderboardUserScoresCallback(callback) | Yes | Callable invoked on user scores completion. |

Notes, limitations & TODOs:
- Leaderboard operations require a logged-in user and valid leaderboard definitions to be present for user score queries.
- The code validates user IDs using AccountHelpers. If a caller provides invalid strings, the call will fail early with a warning.
- Consider exposing more detailed error info to Godot scripts instead of relying on console prints.

Implementation files:
- `LeaderboardsSubsystem.h` / `LeaderboardsSubsystem.cpp`

## EOS SDK coverage

Mapping of EOS_Leaderboards_* SDK functions to whether the extension currently calls them.

| EOS function | Implemented by extension | Notes |
| --- | ---: | --- |
| EOS_Leaderboards_QueryLeaderboardDefinitions | Yes | Called in `QueryLeaderboardDefinitions()`. |
| EOS_Leaderboards_GetLeaderboardDefinitionCount | Yes | Used in callback to iterate definitions. |
| EOS_Leaderboards_CopyLeaderboardDefinitionByIndex | Yes | Used to copy individual definitions in the query completion. |
| EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId | No | Not used; copy-by-index is used instead. |
| EOS_Leaderboards_QueryLeaderboardRanks | Yes | Called in `QueryLeaderboardRanks()`. |
| EOS_Leaderboards_GetLeaderboardRecordCount | Yes | Used in ranks callback to iterate records. |
| EOS_Leaderboards_CopyLeaderboardRecordByIndex | Yes | Used to copy each leaderboard record. |
| EOS_Leaderboards_QueryLeaderboardUserScores | Yes | Called in `QueryLeaderboardUserScores()`. |
| EOS_Leaderboards_GetLeaderboardUserScoreCount | Yes | Used in user-scores callback to iterate. |
| EOS_Leaderboards_CopyLeaderboardUserScoreByIndex | Yes | Used to copy user score entries. |
| EOS_Leaderboards_CopyLeaderboardUserScoreByUserId | No | Not used; copy-by-index is used. |

Notes:
- Implementation prefers copy-by-index patterns after querying counts; copy-by-id helpers are not used in most code paths.
