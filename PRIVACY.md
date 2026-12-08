# Privacy Policy for BentoTube

Effective date: December 7, 2026

BentoTube ("the Extension") is a browser extension for organizing YouTube subscriptions, filtering feeds, tracking watched videos, applying themes, and exporting captions or chapters. BentoTube does not operate a backend server, collect analytics, serve advertisements, or require a BentoTube user account.

## 1. Data the Extension Handles

BentoTube processes only the data required for the features you enable:

- **Subscription and organization data:** Channel IDs, names, handles, avatar URLs, custom groups, tags, channel notes, muted channel IDs, and per-group or per-channel playback preferences.
- **Watched state and settings:** Video IDs and watch completion percentages, along with your feed filter, sort, layout, focus, and theme settings.
- **Channel activity status:** The timestamp of each subscribed channel's latest public upload, read from YouTube's public RSS feeds, to display active, stale, or inactive indicators and optional upload notifications.
- **Cloud sync credentials (optional):** Only used if you configure cross-browser sync. When using Google Drive sign-in on Chrome, OAuth tokens are issued and refreshed by Chrome's `chrome.identity` API and are not written to BentoTube storage. If you manually enter a token, GitHub Gist token, or WebDAV URL, username, and password, those credentials, your optional encryption passphrase, and a random device identifier are stored locally in your browser.
- **Exported files:** JSON, OPML, CSV, `.txt`, `.srt`, and Markdown files generated locally on demand when you download or copy them.

## 2. How Data Is Stored

- **Browser Sync Storage (`chrome.storage.sync`):** By default, your groups, channel organization data, tags, notes, Deck layout, and settings are stored in Chrome Sync so they stay available across browsers signed into the same profile. If your data exceeds Chrome Sync's 100 KB quota, or if you select "This device only" in Settings, BentoTube stores everything locally instead.
- **Local Browser Storage (`chrome.storage.local`):** Larger, device-local records (watched progress, channel activity status, notification markers, and temporary dislike count cache) remain on your device unless you enable cloud sync with watched history included. Manually entered cloud sync credentials and encryption passphrases are stored locally on your device, are excluded from backups and synced snapshots, and are sent only to the storage provider you configured.

## 3. Network Requests and Third-Party Services

BentoTube does not transmit data to developer-owned servers or analytics services. Network requests are limited to the following:

1. **YouTube (`https://*.youtube.com/*`):** BentoTube reads your subscriptions, feeds, playlists, community posts, captions, and chapters directly from YouTube using your existing browser session, and fetches public RSS feeds (`https://www.youtube.com/feeds/videos.xml`) for channel activity checks and optional upload notifications.
2. **Return YouTube Dislike (`https://returnyoutubedislikeapi.com/*`), opt-in only:** Disabled by default. If you enable "Show thumbs-down counts" in Settings and grant the optional host permission, BentoTube sends only the public YouTube video ID of the video you are viewing to `https://returnyoutubedislikeapi.com/votes`. No cookies, account details, or browsing history are sent. See the [Return YouTube Dislike privacy policy](https://returnyoutubedislike.com/privacy).
3. **Cloud Sync, opt-in only:** Disabled by default. BentoTube uploads data to a cloud provider only after you select a provider in Settings, authenticate or enter credentials, and grant the required optional permissions.
   - **Data uploaded:** Your groups, channels, tags, notes, settings, Deck layout, random device ID, browser engine type, and watched video history. Watched history is included by default and can be excluded in Settings.
   - **Sync timing:** On manual sync and, when auto-sync is enabled, approximately every 15 minutes in the background.
   - **Transport and encryption:** All transfers use HTTPS. Client-side AES-GCM-256 end-to-end encryption is available in Settings (off by default). If left off, the storage provider can read the stored JSON file under its own privacy policy.
   - **Google Drive (`https://www.googleapis.com/*` and optional `identity` permission):** Reads and writes a single JSON file in your Drive's hidden `appDataFolder` using the `https://www.googleapis.com/auth/drive.appdata` scope. BentoTube cannot view or access any other files in your Google Drive. BentoTube's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
   - **GitHub Gist (`https://api.github.com/*`):** Reads and writes a single secret Gist in your GitHub account. Secret Gists are unlisted rather than private; enabling encryption is recommended.
   - **WebDAV (`https://*/*`, requested only for the specific origin you enter):** Reads and writes a single file at the URL you configure.
4. **Support and Diagnostics:** Clicking "Open pre-filled issue" opens a GitHub issue form pre-populated with your message and, if checked, non-personal diagnostic metadata (extension version, browser, platform, active theme, and YouTube layout flags). Nothing is submitted unless you post the issue on GitHub.

## 4. Data Sharing and Use Restrictions

- BentoTube does not sell, rent, or trade user data.
- BentoTube does not transfer user data to third parties except as strictly required for the optional services you explicitly enable above.
- BentoTube does not use user data for advertising, user profiling, creditworthiness, or any purpose outside its YouTube organization features.

## 5. Retention and User Controls

- Your data remains in your browser for as long as BentoTube is installed.
- At any time, you can export your data (JSON, OPML, CSV), clear watched history, disconnect or disable cloud sync, revoke optional permissions in browser settings, or erase all stored BentoTube data from **Settings > Backup & restore > Reset all BentoTube data**.
- Uninstalling BentoTube deletes all locally stored extension data from your browser.
- Resetting or uninstalling BentoTube does not remove files already synced to your own Google Drive, GitHub Gist, or WebDAV server. Remove those files or revoke access directly in your provider account if desired.

## 6. Changes to This Policy

If BentoTube's data handling changes in a future version, this policy and the Chrome Web Store privacy disclosures will be updated before release.

## 7. Contact

For privacy inquiries or support, email [bentotube.support@gmail.com](mailto:bentotube.support@gmail.com) or open an issue at [github.com/prashanth-cn/bentotube-releases/issues](https://github.com/prashanth-cn/bentotube-releases/issues).
