# Otaku Content Kit

Three skills for anime, manga and novel sites and creators:

- **theory-check**: finds and fact-checks new fan theories
- **list-check**: builds recommendation lists from YouTube creators' picks
- **guide-batch**: adds popular titles to your guides

The first two need your own YouTube Data API key in `YOUTUBE_API_KEY`.

## Install

    /plugin marketplace add umerbro25-oss/otaku-content-kit
    /plugin install otaku-content-kit@otaku-content-kit

## What it connects to

- theory-check and list-check call the YouTube Data API at youtube.googleapis.com with your own key. theory-check also runs web searches to verify claims.
- guide-batch calls the AniList API, and writes only to the file or site you choose.

The plugin contains instructions only. It runs no code of its own at install and sends nothing to its author.
