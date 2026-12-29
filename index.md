---
title: ClipStash Privacy Policy
permalink: /
---

_Effective 26 December 2026_

ClipStash is a Chrome extension for saving YouTube Shorts and Instagram Reels to a personal "swipe file". This policy explains what the extension stores and where.

## The short version

- Everything you save stays **in your own browser**, on your own computer.
- The extension has **no servers**. It does not send your data anywhere: no analytics, no tracking, no ads, no account.
- Nobody else, including the developer, can see what you save.

## What the extension stores

The extension only reads a page when you click **Save**, **Copy** or **Refresh stats** on a YouTube Short or an Instagram Reel (or press their keyboard shortcuts). **Copy** stores nothing: it shows the details so you can put them on your clipboard. **Save** and **Refresh stats** store:

- details shown on that page: the video's link, the channel or account name, the title or caption, the description, hashtags, the video's public keyword tags, the view and like counts, and the upload date;
- the time you saved it, and the time of each later refresh;
- anything you add yourself: hook notes, folders, format tags, and views or dates you type in;
- small settings, such as when you dismissed a notice or last downloaded a backup.

**Video bookmarks.** On a YouTube video page, when you click **🔖 Mark** (or press its shortcut), the extension reads where the video is playing and stores that time with the video's link, title and channel, plus any note you type. When you click **Import chapters**, it reads the chapter list the creator put in the video's description. Nothing else on the page is read.

All of this is kept in Chrome's local extension storage (`chrome.storage.local`) on your device.

The extension does **not** collect your name, email, YouTube or Instagram account, passwords, browsing history, or any page you did not choose to save. It never reads YouTube or Instagram in the background and never visits pages on its own.

## Sharing

None. The extension doesn't transmit, sell or share your data. Data leaves the extension only when **you** act: **Export CSV** and **Download backup** save a file to your computer, and **Copy** puts text on your clipboard. What happens to that file or text afterwards is up to you. **Restore from a backup** reads only the file you pick.

A few links open only when you click them: the YouTube Shorts page on the welcome screen, an email to the developer for Pro early access, and the Chrome Web Store review page. Clicking them doesn't send any of your saved data.

**Thumbnails.** The dashboard's Board and Bookmarks views, and pages you create with **Share**, show each YouTube video's public thumbnail image, loaded from YouTube's image server (`i.ytimg.com`) by the video's ID, like any web page showing a YouTube thumbnail. Your browser asks for the image without a referrer. No saved data, notes or account details are sent with it. Instagram Reels show a placeholder instead.

## Permissions and why they're needed

| Permission | Why |
|---|---|
| `storage`, `unlimitedStorage` | To keep your swipe file on your device without a size cap. |
| Access to `www.youtube.com` and `www.instagram.com` | To show the Save button on Shorts and Reels, and to read the video's details from the page when you click it. |

## Keeping or deleting your data

- Delete any saved video from the dashboard, or with **Remove from swipe file** in the Save popover.
- Uninstalling the extension deletes everything it stored.
- Export a copy at any time with **Export CSV**, or keep a full copy with **Backup → Download backup** (restore it in any browser with **Restore from a backup**). Backups include your video bookmarks.
- **Share** saves a page of the videos you choose as a file on your computer. It is shared only if you send it to someone.

## Developer-side quality checks

To catch YouTube or Instagram layout changes early, the developer runs an automated daily check on their own build servers that opens a few public videos. It never involves your browser or your data.

## Children

The extension is not directed at children under 13 and collects no personal information from anyone.

## Changes

If this policy changes, the new version will be posted at this address with a new effective date. Any future feature that sends data off your device would be optional, off by default, and described here before it ships.

## Contact

Questions: **clipstash.app@gmail.com**

_Not affiliated with, endorsed by or sponsored by YouTube, Google, Instagram or Meta._
