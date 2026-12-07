# Privacy Policy for CleanTube — Subscription Manager for YouTube

Last updated: 2026-12-07

CleanTube is a local-first browser extension designed to help you organize your YouTube subscriptions, filter feeds, track watched videos, customize themes, and export captions or chapters. We do not operate any backend servers, user accounts, advertising networks, or analytics pipelines.

## What Data CleanTube Handles

CleanTube stores and processes only the data needed for the features you actively use:

- **Subscription & Organization Data:** Channel IDs, display names, handles, avatars, custom groups/folders, channel tags, channel notes, muted channel IDs, and per-group or per-channel playback speed preferences.
- **Watch Progress & Feed Preferences:** Video IDs and watch-completion percentages for videos you watch or mark as watched, plus your feed filter, sort, layout, anti-clutter, and theme preferences.
- **Channel Activity Status:** The timestamp of each subscribed channel's most recent public upload (used to indicate active, stale, or inactive channels and optional upload notifications).
- **Cloud Sync Credentials (only if you set up cloud sync):** For 1-click Google Drive sign-in on Chrome, OAuth tokens are managed and refreshed directly by Chrome (`chrome.identity`) and are not saved in CleanTube's storage. If you manually enter a token, GitHub Gist token, or WebDAV address, username, and password, those credentials — plus your optional encryption passphrase and a random device ID — are stored locally on your device.
- **Backup Exports:** JSON, OPML, CSV, transcript (`.txt`/`.srt`), and Markdown files you explicitly choose to download to your device.

## How Data Is Stored

- **Chrome Sync Storage (`chrome.storage.sync`):** By default, your groups, channel organization metadata, tags, and settings are stored in Chrome's built-in Sync storage so they stay available across your signed-in Chrome browsers. This includes channel notes and your Deck layout. When Sync is enabled, Google's Chrome Sync infrastructure stores and synchronizes this data under your Google account.
- **Local Browser Storage (`chrome.storage.local`):** Larger, machine-local datasets — watched video progress, channel activity status, notification seen-video markers, and temporary dislike count cache — stay on your device unless you turn on cloud sync (below), which can include watched progress. Cloud sync credentials and your encryption passphrase are also kept here, unencrypted. They are never included in backups or synced data; credentials are sent only to the provider they belong to. If your organization data grows beyond Chrome Sync's 100 KB quota (or if you choose "This device only" in Settings), CleanTube automatically switches to local-only storage.

## Network Requests & Third-Party Services

CleanTube does **not** send any data to CleanTube-operated servers or any analytics/tracking services.

1. **YouTube (`https://*.youtube.com/*`):** While you browse YouTube, CleanTube reads your subscription list, channel uploads, playlists, community posts, captions, and chapters directly from YouTube using your existing signed-in browser session, and reads public YouTube RSS feeds (`https://www.youtube.com/feeds/videos.xml`) for channel activity checks and optional upload notifications.
2. **Return YouTube Dislike (`https://returnyoutubedislikeapi.com/*`) — Strictly Opt-In:** This feature is **off by default**. If you explicitly enable "Show thumbs-down counts" in Settings and grant the optional host permission, CleanTube sends only the public YouTube video ID of the video you are currently watching to `https://returnyoutubedislikeapi.com/votes` to retrieve community-estimated dislike counts. No cookies, account identifiers, or personal browsing history are sent. See the [Return YouTube Dislike privacy policy](https://returnyoutubedislike.com/privacy) for details.
3. **Optional Cloud Sync — Off by Default:** CleanTube uploads nothing to a cloud provider unless you choose one in Settings, enter your own credentials, and grant that host's optional permission. We do not receive this data.
   - **What is uploaded:** your groups, channels, tags, notes, settings, Deck layout, the device ID and browser type, and your **watched video history**. Watched history is included by default; turn off "Include watched history in cloud sync" to leave it out.
   - **When:** when you press a sync button and, with auto-sync on (the default once a provider is set up), about every 15 minutes while a YouTube tab is open.
   - **Encryption:** every transfer to an internet host uses HTTPS. End-to-end encryption (AES-GCM-256) is optional and **off by default**. Without it, your provider can read the synced data.
   - **Google Drive (`https://www.googleapis.com/*` + optional `identity` permission):** one file in your Drive's hidden app-data folder (`drive.appdata` scope). CleanTube cannot see or access any other files in your Google Drive. CleanTube's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
   - **GitHub Gist (`https://api.github.com/*`):** one secret Gist in your account. Secret Gists are unlisted, not private: anyone with the link can read them. We recommend turning on encryption.
   - **WebDAV (`https://*/*`, requested only for the host you enter):** one file on the server you choose.
   - Each provider handles the data under its own privacy policy.
4. **Support Requests:** "Open pre-filled issue" opens a public GitHub issue form containing the text you typed and, if you leave it ticked, a diagnostic snapshot (CleanTube version, browser, platform, theme, and YouTube page-layout flags). Opening the form sends that text to GitHub in the page address; the issue becomes public only if you submit it.

## Data Sharing & Selling

- CleanTube does **not** sell or rent user data. It transfers data to a third party only for the features above that you turn on or use.
- CleanTube does **not** use user data for advertising, profiling, creditworthiness, or any purpose unrelated to the extension's core YouTube organization features.

## Data Retention & Your Controls

- All data remains under your control in your browser for as long as CleanTube is installed.
- You can export your data (JSON, OPML, CSV), clear your watched history, turn off cloud sync, revoke optional permissions, or permanently erase all stored CleanTube data at any time from **CleanTube Settings → Backup & restore → Reset all CleanTube data**.
- Resetting or uninstalling CleanTube does not delete a copy already synced to your cloud provider. Delete that file or Gist in your provider account, and revoke the token there.
- Uninstalling CleanTube automatically removes all locally stored extension data from your browser.

## Changes to This Policy

If CleanTube's data handling changes in a future release, this policy and the Chrome Web Store data disclosure will be updated before the new version is published.

## Contact

For privacy questions or support requests, email `cleantube.support@gmail.com` or open an issue at:
https://github.com/prashanth-cn/cleantube-releases/issues
