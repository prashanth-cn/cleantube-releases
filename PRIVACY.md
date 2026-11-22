# Privacy Policy for CleanTube — Subscription Manager for YouTube

Last updated: 2026-11-22

CleanTube is a local-first browser extension designed to help you organize your YouTube subscriptions, filter feeds, track watched videos, customize themes, and export captions or chapters. We do not operate any backend servers, user accounts, advertising networks, or analytics pipelines.

## What Data CleanTube Handles

CleanTube stores and processes only the data needed for the features you actively use:

- **Subscription & Organization Data:** Channel IDs, display names, handles, avatars, custom groups/folders, channel tags, channel notes, muted channel IDs, and per-group or per-channel playback speed preferences.
- **Watch Progress & Feed Preferences:** Video IDs and watch-completion percentages for videos you watch or mark as watched, plus your feed filter, sort, layout, anti-clutter, and theme preferences.
- **Channel Activity Status:** The timestamp of each subscribed channel's most recent public upload (used to indicate active, stale, or inactive channels and optional upload notifications).
- **Backup Exports:** JSON, OPML, CSV, transcript (`.txt`/`.srt`), and Markdown files you explicitly choose to download to your device.

## How Data Is Stored

- **Chrome Sync Storage (`chrome.storage.sync`):** By default, your groups, channel organization metadata, tags, and settings are stored in Chrome's built-in Sync storage so they stay available across your signed-in Chrome browsers. When Sync is enabled, Google's Chrome Sync infrastructure stores and synchronizes this data under your Google account.
- **Local Browser Storage (`chrome.storage.local`):** Larger, machine-local datasets — watched video progress, channel activity status, multi-column Deck layouts, notification seen-video markers, and temporary dislike count cache — stay strictly on your device. If your organization data grows beyond Chrome Sync's 100 KB quota (or if you choose "This device only" in Settings), CleanTube automatically switches to local-only storage.

## Network Requests & Third-Party Services

CleanTube does **not** send any data to CleanTube-operated servers or any analytics/tracking services.

1. **YouTube (`https://*.youtube.com/*`):** While you browse YouTube, CleanTube reads your subscription list, channel uploads, playlists, community posts, captions, and chapters directly from YouTube using your existing signed-in browser session, and reads public YouTube RSS feeds (`https://www.youtube.com/feeds/videos.xml`) for channel activity checks and optional upload notifications.
2. **Return YouTube Dislike (`https://returnyoutubedislikeapi.com/*`) — Strictly Opt-In:** This feature is **off by default**. If you explicitly enable "Show thumbs-down counts" in Settings and grant the optional host permission, CleanTube sends only the public YouTube video ID of the video you are currently watching to `https://returnyoutubedislikeapi.com/votes` to retrieve community-estimated dislike counts. No cookies, account identifiers, or personal browsing history are sent. See the [Return YouTube Dislike privacy policy](https://returnyoutubedislike.com/privacy) for details.

## Data Sharing & Selling

- CleanTube does **not** sell, rent, or transfer user data to third parties.
- CleanTube does **not** use user data for advertising, profiling, creditworthiness, or any purpose unrelated to the extension's core YouTube organization features.

## Data Retention & Your Controls

- All data remains under your control in your browser for as long as CleanTube is installed.
- You can export your data (JSON, OPML, CSV), clear your watched history, revoke optional permissions (`notifications` or `returnyoutubedislikeapi.com`), or permanently erase all stored CleanTube data at any time from **CleanTube Settings → Backup & restore → Reset all CleanTube data**.
- Uninstalling CleanTube automatically removes all locally stored extension data from Chrome.

## Changes to This Policy

If CleanTube's data handling changes in a future release, this policy and the Chrome Web Store data disclosure will be updated before the new version is published.

## Contact

For privacy questions or support requests, open an issue at:
https://github.com/prashanth-cn/cleantube-releases/issues
