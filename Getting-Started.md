First and foremost, `ytdl-sub` is a command-line tool. There is some prerequisites and a small learning curve before you can use it to its full potential.

## Prerequisites
- Have a hosted media player/server
- Understand how media players/servers scrape local files
  - `.nfo` files for Kodi/Jellyfin videos
  - audio file metadata (id3v2.4, ogg, flac, etc)
- Can use `nano` or `vim` to edit config files via command-line
- Can run a Docker image (preferably using docker-compose)

## Installation
Installing `ytdl-sub` via docker-compose is the recommended way because:
- You can easily create a cron job to automatically download new videos from YouTube channels, playlist, SoundCloud artists, etc
- Handles installing all dependencies (Python 3.10+, ffmpeg, etc)



