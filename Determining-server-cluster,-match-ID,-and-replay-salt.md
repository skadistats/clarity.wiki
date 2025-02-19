## Understanding Match Metadata and Replay Files in Dota 2
Dota 2 match data is structured with specific metadata that can be retrieved from the Game Coordinator (GC). The relevant response message is CMsgClientToGCGetMatchMetaDataResponse, which provides essential match-related details.

When working with replay files, you can derive key identifiers from the replay URL. Consider the following example:

```bash
http://replay272.valve.net/1422450/30739042_2038137483.dem.bz2
```

Each segment of the URL has a specific meaning:

- 272 → Cluster ID (indicates the game server region)
- 30739042 → Match ID (unique identifier for the match)
- 2038137483 → Replay Salt (required for fetching and decrypting the replay)

These values can be used to programmatically retrieve and analyze match data from Valve’s servers.

For further automation, you can extract this metadata directly from the Game Coordinator responses or via the Steam API.

## References
- https://github.com/skadistats/clarity/issues/58#issuecomment-2590990504