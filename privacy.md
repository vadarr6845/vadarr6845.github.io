# Privacy Policy: Shorts Uploader

Effective December 7, 2026 (updated from the December 6 version to cover read-only channel statistics and comments).

Shorts Uploader is a private tool run by Matthew Vaden. It uploads videos he made himself to YouTube channels he owns, and reads those channels' own statistics and public comments so he can see how his videos are doing. It is not offered to the public. Its only users are the owner and his own channels.

**This tool uses YouTube API Services.** By using it you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms). See also the [Google Privacy Policy](https://policies.google.com/privacy).

## What it accesses

When the channel owner signs in with Google, the tool asks for three permissions on that channel:

- **Upload videos** (`youtube.upload`): to upload the owner's own videos and set their titles, descriptions, tags and publish times.
- **Read the channel** (`youtube.readonly`): to list the channel's own videos and their public counts (views, likes, comments).
- **Read YouTube Analytics** (`yt-analytics.readonly`): to read the channel's own reports, such as minutes watched, average view percentage, shares and subscribers gained per video.

It also reads the **public comments on the owner's own videos** (comment text, the commenter's public display name, date and like count), using the YouTube Data API.

## How it uses that data

Only to show the owner how his videos perform and what viewers ask or correct, so future videos can be better and more accurate. The tool never posts, replies to, edits or deletes comments, and never changes a video after it is uploaded.

## What it stores, and for how long

- **Sign-in tokens** are stored only on the owner's private home server, until access is removed (see below).
- **Channel statistics and analytics** for the owner's own channels are stored on the same server as simple data files and refreshed each time the tool runs.
- **Public comments** are stored on the same server and deleted within 30 days of being collected unless they are collected again (refreshed) from YouTube.
- Nothing is stored anywhere else. The tool has no website accounts, uses no cookies or tracking, and collects no other personal information.

## Sharing

No data is sold or shared with anyone. It is sent only to Google/YouTube as part of the API calls above.

## Removing access and deleting data

The owner can remove the tool's access at any time from the Google security settings page: [https://security.google.com/settings/security/permissions](https://security.google.com/settings/security/permissions). Deleting the tokens from the server also ends access. When access is removed, all stored statistics, analytics and comments for that channel are deleted from the server within 30 days. To ask about or request deletion of any data, email the contact below.

## Contact

matthew.s.vaden@gmail.com
