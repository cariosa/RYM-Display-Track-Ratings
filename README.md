# RYM Display Track Ratings

Shows average track ratings, the track page genre and rankings, and each track's own voted genres and descriptors directly on RYM release pages.

> **Disclaimer:** This is an unofficial, fan-made script. It is not affiliated with or endorsed by RateYourMusic/Sonemic. RYM's [Terms of Service](https://rateyourmusic.com/tos) prohibit automated tools that access or copy site content, and allow RYM to terminate accounts that use them. Use it at your own risk, fetch sparingly, and don't use it on an account you can't afford to lose.

<img width="704" height="1224" alt="Fetched Ratings and Data - RYM Display Track Ratings" src="https://github.com/user-attachments/assets/adbebf47-3282-4491-9ffe-95cb5b2cd4d3" />

## What you get

- Average rating and rating count next to each track, with the bold star when RYM shows one
- The track page genre and its chart rankings
- Each track's own voted genres, scenes, movements and descriptors, in a collapsible "Details" block. Hover over one to see its vote count. Items inherited from the album can be hidden.

## How to use it

A small toolbar appears above the tracklist:

- **Fetch Ratings** loads ratings, page genre and rankings.
- **Fetch track details** loads the per-track genres and descriptors.
- **Show** toggles the display, and the gear menu has Expand all, Page genre beside details, Hide inherited and Clear data for this release.
- The gear menu's **Single fetch button** replaces both fetch buttons with one **Fetch all** button that loads ratings, then track details.

Click a running fetch button again to stop it. Shift+click refetches everything, even data that is still fresh.

### Please go easy on it

Fetching sends a lot of requests, and RYM can rate-limit or block your IP. Data is stored on your device and fetch buttons skip anything newer than 7 days. The delay between requests and the cache age are both set from your userscript manager menu. If Cloudflare shows a challenge, the script stops. Solve it in the tab, wait a while, then continue.

Works on Firefox mobile too.

## Installation

1. Install a userscript manager like [Violentmonkey](https://violentmonkey.github.io/) in your browser.
2. Install this userscript from [Greasy Fork](https://greasyfork.org/en/scripts/527869-rym-display-track-ratings).

## Changelog

- **v2.1:** descriptor vote counts on hover; optional single **Fetch all** button.
- **v2.0:** rewritten and now stores data per song and per release. Anything saved by v1 is not carried over, so you'll need to fetch it again.
