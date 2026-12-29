---
name: guide-batch
description: Add the next batch of popular anime, manga and light novels from AniList to the user's own guide site or list files. Use when asked to add a batch of titles to a guide.
---

# Guide batch

## Before starting
Ask, if not already known:
- How many titles of each type (default 25 anime, 25 manga including manhwa and manhua, 25 light novels).
- Where they go: a file (default `guides.json`) or the user's own site, using a script or process the user provides.

Get the user's clear approval before the first write to a live database.

## Steps
1. Get the most popular titles not already present from the AniList API. Respect its rate limit. If it refuses or blocks requests, stop and report it without working around it. Check AniList's API terms cover the user's use.
2. Add no more than the requested number per day. Never delete existing entries. Never print secrets from config files.
3. For a live site, check each new page returns 200, one at a time with about half a second between requests.
4. Report how many were added, the new totals, a few well-known names and any failures.
