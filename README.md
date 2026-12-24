# TranscriptFetch for Hermes Agent

<img src="assets/transcriptfetch-icon.svg" alt="TranscriptFetch" width="64">

Transcripts of YouTube, TikTok and Instagram videos and of audio or video files at a URL,
with timestamps, through [TranscriptFetch's hosted MCP server](https://transcriptfetch.com/docs/mcp).
Captions come first; when a video has none, the audio can be transcribed. It also searches
YouTube, TikTok and Instagram and lists a YouTube channel's or playlist's videos. The package
is one MCP connection and one skill. It has no Python code, no local server and no dependencies.

## Install

```bash
hermes plugins install transcriptfetch
```

Set your key in the active profile's `.env` (create one on the API Keys page after signing
up at https://transcriptfetch.com; new accounts get 50 free credits):

```bash
TRANSCRIPTFETCH_API_KEY=tf_live_...
```

Without the key Hermes does not start the `transcriptfetch` MCP server, so the plugin adds
no tools. Start a new session after you set the key.

## Tools

| Hermes tool | Use |
| --- | --- |
| `mcp__transcriptfetch__get_transcript` | Transcript of one video or media file URL. |
| `mcp__transcriptfetch__search_videos` | Search YouTube, TikTok or Instagram for videos. |
| `mcp__transcriptfetch__search_channels` | Find YouTube channels or playlists by name. |
| `mcp__transcriptfetch__list_channel_videos` | A channel's or profile's videos, optionally with the first transcripts. |
| `mcp__transcriptfetch__list_channel_playlists` | A YouTube channel's playlists or podcasts. |
| `mcp__transcriptfetch__list_playlist_videos` | The videos in a YouTube playlist. |
| `mcp__transcriptfetch__get_credits` | The account's credit balance (free). |
| `mcp__transcriptfetch__list_monitors`, `get_new_videos` | Read the account's monitors and the new videos they found. |
| `mcp__transcriptfetch__create_monitor`, `check_monitor_now`, `delete_monitor` | Change monitors on the account (they spend credits). |

The `transcriptfetch` skill tells the agent which tool to use, to read captions first and
to ask before anything that spends more than a few credits or changes the account.

## What a user should know

- Requests go to `https://transcriptfetch.com/mcp`: the video URLs, channel names, playlist
  ids and search terms the agent picks.
- Each request sends `Authorization: Bearer $TRANSCRIPTFETCH_API_KEY` and
  `User-Agent: transcriptfetch-hermes-plugin/1.0.0`. The key comes from the profile through
  Hermes; the plugin reads no files.
- Each transcript and each listing page spends 1 credit; failed requests are free, and so is
  `get_credits`. Transcribing audio (`ai_fallback: true`) costs 1 credit per started
  5 minutes of audio. A monitor spends 1 credit per check until it is deleted.
- Hermes asks before it runs any of these tools, and shows the credits a call costs, until you
  pick "Session" or "Always" for that tool. `plugin.json` sets this (`trust: untrusted`, `costs`).
- Three tools write to the account: `create_monitor`, `check_monitor_now` and
  `delete_monitor`. The skill tells the agent to use them only when the user asks.
- No shell commands, local files, background processes, telemetry or self-updater.

## Turn it off

```bash
hermes plugins disable transcriptfetch
```

or remove `TRANSCRIPTFETCH_API_KEY` from the profile.

## License

MIT. Contact: support@transcriptfetch.com.
